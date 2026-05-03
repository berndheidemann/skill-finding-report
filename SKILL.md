---
name: finding-report
description: Use when capturing a finding about a Lernsituation (LS) — student-reported bugs, pilot observations, self-walkthrough notes, or insights about the lernsituation-skill itself. Trigger phrases include "report finding", "neuer Finding", "Finding erfassen", "Schüler hat gemeldet X in LS", "X funktioniert nicht in LS", or informal LS-bug descriptions where the user wants the observation captured persistently.
---

# Finding-Report

Erfasse Findings strukturiert ins zentrale Repo `~/ls-findings/` (GitHub: `berndheidemann/claude-skill-findings`). Schreibt nach `findings/<datum>-<slug>.md`, schließt mit commit + push.

## When to Use

- User beschreibt einen LS-Bug aus Schüler-Pilot oder Klassennutzung
- User meldet eine eigene Walkthrough-Beobachtung
- User will ein Skill-Pattern festhalten, das aus einer LS gelernt wurde
- Trigger-Wörter: "Finding", "Schüler hat gemeldet", "X war unklar in LS", "erfasse das"

**Nicht** verwenden für:
- Live-Bugfixes in einer LS (das macht der `lernsituation`-Skill direkt)
- Allgemeine Notizen ohne LS-Bezug (gehört nicht ins Findings-Repo)

## Bootstrap-Check (vor erstem Lauf pro Maschine)

```bash
[[ -d ~/ls-findings/.git ]] && which finding >/dev/null && echo OK || echo MISSING
```

Bei `MISSING` — Setup-Befehle aus `~/ls-findings/README.md` §Setup oder `~/.claude/skills/lernsituation/MAINTENANCE.md` §Findings-Repo-Pflege ausführen.

## Workflow

```dot
digraph workflow {
    "User-Anfrage" [shape=doublecircle];
    "Alle Pflichtfelder klar aus Kontext?" [shape=diamond];
    "Klärungsfragen stellen" [shape=box];
    "Body inhaltlich aussagekräftig?" [shape=diamond];
    "Mit User: erst klären, dann committen" [shape=box];
    "Datei schreiben (Write)" [shape=box];
    "git add + commit + push" [shape=box];
    "Ergebnis bestätigen" [shape=doublecircle];

    "User-Anfrage" -> "Alle Pflichtfelder klar aus Kontext?";
    "Alle Pflichtfelder klar aus Kontext?" -> "Klärungsfragen stellen" [label="nein"];
    "Klärungsfragen stellen" -> "Body inhaltlich aussagekräftig?";
    "Alle Pflichtfelder klar aus Kontext?" -> "Body inhaltlich aussagekräftig?" [label="ja"];
    "Body inhaltlich aussagekräftig?" -> "Mit User: erst klären, dann committen" [label="nein"];
    "Mit User: erst klären, dann committen" -> "Datei schreiben (Write)";
    "Body inhaltlich aussagekräftig?" -> "Datei schreiben (Write)" [label="ja"];
    "Datei schreiben (Write)" -> "git add + commit + push";
    "git add + commit + push" -> "Ergebnis bestätigen";
}
```

### Schritt 1: Pflichtfelder aus Kontext ableiten

| Feld | Quelle |
|---|---|
| `ls_id` | Aus User-Aussage erkennen, gegen `~/ls-findings/ls-registry.yaml` prüfen. Wenn LS dort nicht eingetragen → User fragen, ob Eintrag jetzt anzulegen ist (separater Commit, Format siehe unten) |
| `source` | `self` (kein Schüler involviert), `pilot` (geplant: Lehrer setzt 1–3 Schüler vorab gezielt an die LS, um Findings zu sammeln), `class` (alles andere mit Schülern: regulärer Unterricht, ad-hoc-Meldung, Klassennutzung). Faustregel: *"War der Schüler-Einsatz vorab als Test geplant?"* — ja → `pilot`, nein → `class` |
| `type` | `cold-start` / `misconception` / `sprache` / `widget` / `flow` / `other` — aus Symptom-Beschreibung ableitbar |
| `slug` | kebab-case, Schema `<ls-id>-<konkreter-fokus>`. *Konkreter Fokus* = engste sinnvolle Bezeichnung der Wurzel: bei `misconception` der Name der Misconception (`variable-behaelter`), bei `cold-start`/`flow` die Stelle (`kap3-cold-start`), bei `widget` Widget+Symptom (`row-matcher-feedback-fehlt`), bei `sprache` der betroffene Begriff. Doppelung mit `type` nur, wenn sie die Greppbarkeit verbessert. Beispiele: `pandas2-kap3-cold-start`, `java1-variable-behaelter`, `sql-joins-row-matcher-feedback-fehlt` |
| `should_have_been_caught_by` | Welche interne Audit-Stage hätte das Finding vor Build-Ende fangen sollen? Enum: `mid-gate-kramer` / `mid-gate-tim` / `mid-gate-mia` / `end-coherence` / `audit-content` / `audit-mechanics` / `qa-technical` / `subagent-self-qa` / `main-trust-but-verify` / `none` (strukturell nicht fangbar) / `unsure`. Zweck: forward-only Judge-Kalibrierung — über N Findings ergibt sich pro Stage echte TPR-Statistik. Pflicht. |

Wenn alle 5 klar → ohne Rückfrage weiter. Wenn Mehrdeutigkeit → **eine** kompakte Klärungsnachricht, nicht 5 Einzelfragen.

**Heuristik für `should_have_been_caught_by`:**
- Misconception nicht konfrontiert / Distraktor generisch → `audit-content`
- Retry/Shuffle/Eingabe-Toleranz/A11y-Mikrofriktion → `audit-mechanics`
- Begriff in einem Kapitel anders als im anderen → `end-coherence`
- Cold-Start im Explore (Lernender weiß nicht, wo anfangen) → `mid-gate-mia` (sieht's als erste)
- Layout/Visual-Bug, Console-Error, kaputter Build → `qa-technical`
- Lernziel-Lücke / Constructive-Alignment-Bruch → `mid-gate-kramer`
- Logik-Bug im Widget, der schon beim ersten Klick passiert → `subagent-self-qa` oder `main-trust-but-verify`
- Edge-Case, der nur in echtem Klassen-Setting auftaucht (z.B. spezifisches Vorwissen-Muster) → `none`

### Schritt 1b: Registry-Eintrag (falls neue LS)

Wenn `ls_id` in `~/ls-findings/ls-registry.yaml` fehlt, separater Commit **vor** dem Finding mit dieser Eintragsstruktur:

```yaml
  - id: <slug>                # kebab-case, gleicher Wert wie ls_id im Finding
    title: "<Volltitel der LS, mit LF-Bezug in Klammern>"
    started: <YYYY-MM-DD>     # Datum des LS-Builds, nicht heute
```

Beispiel: `id: pandas-2`, `title: "Datenanalyse mit pandas (LF5)"`, `started: 2026-04-15`.

### Schritt 2: Body-Substanz prüfen

Konkreter Aussagekraft-Test (wenn 0 oder 1 Punkt zutrifft → Body ist dünn):
- Ein wörtliches Schüler-Zitat oder eine Lehrer-Beobachtung mit Datum
- Ein konkret identifizierter Schritt/Aufgabe/Phase im Material (nicht nur "Kapitel X")
- Eine konkrete Erwartung-vs-Realität-Beschreibung
- Eine erste Hypothese, woran es liegt

Bei dünnem Body → User fragen, ob (a) erst nachfassen und dann committen, oder (b) als Stub mit `TBD`-Markierungen committen. Default: **(a) erst nachfassen** — Tier 3 verträgt keine Stub-Findings, weil sie nie generalisiert werden können.

### Schritt 3: Auto-Felder ermitteln

```bash
date +%F                                                          # → date
date +%H%M%S                                                      # → für build_id
hostname -s                                                       # → host
git -C ~/.claude/skills/lernsituation rev-parse --short HEAD      # → skill_version
```

`skill_version` referenziert **immer** den `lernsituation`-Skill — auch bei Findings über andere Skills oder über `finding-report` selbst. Begründung: das Findings-Repo ist primär die Wirkungs-Datenbank für den lernsituation-Skill; die Versionierung soll mit dessen Evolution korrelieren, nicht mit zufälligen Versions-Sprüngen anderer Skills.

`build_id` Format (wie Helper): `<YYYYMMDD>-<slug-ohne-bindestriche>-<HHMMSS>`. Beispiel: `20260502-pandas2kap3coldstart-142311`.

### Schritt 4: Datei schreiben

Nutze `Write` direkt nach `~/ls-findings/findings/<date>-<slug>.md`. **Nicht** den `finding`-Helper aufrufen — der öffnet `nano` und blockiert Agent-Sessions.

Template-Struktur (folge `~/ls-findings/template-finding.md`):

```markdown
---
build_id: <auto>
date: <auto>
ls_id: <Schritt 1>
host: <auto>
skill_version: <auto>
source: <Schritt 1>
type: <Schritt 1>
should_have_been_caught_by: <Schritt 1>
related_constraints: []
generalized_into:
---

## Was passiert ist

<2-4 Sätze, konkret>

## Warum

<1-3 Sätze, Hypothese oder Diagnose>

## Fix

<was wurde / sollte gemacht werden>

## Skill-Implikation
<!--
Optional. Wenn aus diesem Finding ein Skill-Update wird:
1. Pfad in references/ oder Constraint-Marker hier eintragen
2. Frontmatter-Feld `generalized_into` setzen (gleicher Pfad)
-->
```

`related_constraints`: leeres Array `[]`, außer der Finding bezieht sich klar auf einen `lernsituation-F-NNN`-Marker (siehe `~/.claude/skills/lernsituation/F-ID-Index.md`, falls existiert).

### Schritt 5: Commit + Push

```bash
cd ~/ls-findings
git pull --rebase --autostash --quiet 2>/dev/null || true
git add findings/<datei>
git -c commit.gpgsign=false commit -m "finding: <slug>" --quiet
git push --quiet 2>/dev/null || echo "WARN: push failed; commit ist lokal."
```

Push-Fehler nicht als Fehler werten — Repo-Resilienz-Regel: lokaler Commit reicht, push retry-bar via `cd ~/ls-findings && git push`.

### Schritt 6: Ergebnis bestätigen

Kurze Antwort an User: Pfad der Datei + ob push durchging. Ein Satz reicht.

## Common Mistakes

| Fehler | Fix |
|---|---|
| `finding`-Helper direkt aufrufen | Öffnet nano → blockiert Agent. Stattdessen `Write` direkt nutzen. (Wenn doch nötig: `EDITOR=true finding <slug> --ls X --source Y --type Z` umgeht den Editor.) |
| `ls_id` aus Bauchgefühl, ohne registry-Check | Drift-Risiko — gegen `~/ls-findings/ls-registry.yaml` prüfen, bei neuer LS Eintrag vorschlagen |
| Stub-Finding mit "TBD" überall committen | Tier-3-Müll. Erst beim User nachfassen, dann committen |
| `build_id`-Format frei erfunden | Konvention: `<YYYYMMDD>-<slug-ohne-bindestriche>-<HHMMSS>`. Bei Abweichung sind Joins zwischen Findings und Telemetrie kaputt |
| Klärungsfragen einzeln stellen | Eine kompakte Nachricht mit allen Lücken, nicht 5 Turns |
| `git push` als Fehler werten | Push ist Best-Effort, lokaler Commit zählt. Resilienz-Regel aus Repo-README |

## Reference

- Repo-Schema: `~/ls-findings/README.md`
- Bootstrap auf neuer Maschine: `~/ls-findings/README.md` §Setup
- Skill-Integration und Abhängigkeiten: `~/.claude/skills/lernsituation/MAINTENANCE.md` §Findings-Repo-Pflege
- Helper-Skripte: `~/ls-findings/bin/finding`, `~/ls-findings/bin/findings-summary`
