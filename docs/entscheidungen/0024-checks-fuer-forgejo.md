---
title: "0024: Die Checks auch für Forgejo Actions"
description: Warum es die vier Checks als zweiten Satz Workflows unter .forgejo/workflows gibt, für einen Runner ohne Docker, mit Node 24 über actions/setup-node, PostgreSQL über initdb und pg_ctl und Forgejos upload-artifact.
status: gilt
date: 2026-12-17
issues: []
code:
  - .forgejo/workflows/basis.yml
  - .forgejo/workflows/doku.yml
  - .forgejo/workflows/backend.yml
  - .forgejo/workflows/frontend.yml
---

# 0024: Die Checks auch für Forgejo Actions

## Anlass

Die Checks sollen auch unter Forgejo Actions laufen, auf einem Runner, der
Jobs direkt ausführt, ohne Docker. Die Workflows unter `.github/workflows/`
gehen dort nicht: Sie brauchen `ubuntu-latest`, `services:`, `gh` und
`actions/upload-artifact` in v4.

## Entscheidung

Unter `.forgejo/workflows/` liegt ein zweiter Satz der vier Workflows mit
denselben Namen, Schritten, Befehlen und Schwellen. Die Workflows für
GitHub bleiben unverändert. Was der zweite Satz anders macht, steht in
[CI und Ablauf einer PR](../entwicklung/ci.md), „Forgejo“:

- Node 24 kommt über `actions/setup-node`, wie auf GitHub.
- Die PostgreSQL der Tests legt der Lauf mit `initdb` an und startet und
  stoppt sie mit `pg_ctl`.
- Die Berichte von Lighthouse lädt `forgejo/upload-artifact` hoch.
- „Basis aktuell“ zählt mit `git`.

[0012](0012-actions-und-images-fest.md) gilt auch dort: jede Action mit
vollem Commit-SHA, `actions/checkout` ohne gespeichertes Token.

## Verworfene Alternativen

- **Ein Satz Workflows für beide.** `runs-on`, `services:`, `gh` und die
  Action für Artefakte gehen je nur auf einer Seite. Jeder dieser Schritte
  bräuchte eine Bedingung je Plattform. Zwei Dateien liest man leichter.
- **Node 24 von Hand laden**, mit `curl` und Prüfsumme. Fassung und
  Prüfsumme stünden dann im Workflow und wären selbst zu pflegen.
  `actions/setup-node` ist schon da, und Renovate erneuert seinen SHA.
- **Node 24 fest auf dem Runner.** Die Fassung hinge dann am Runner statt
  am Repository.
- **Eine PostgreSQL, die auf dem Runner dauernd läuft.** Ihr Stand bliebe
  von Lauf zu Lauf. Ein Cluster je Lauf ist immer leer.
- **Auf das Artefakt verzichten.** Ist Lighthouse rot, zeigen erst die
  Berichte, woran es liegt.

## Folgen

- Jeder Check hat zwei Fassungen. Wer eine ändert, ändert beide; nichts
  prüft, dass sie gleich bleiben.
- GitHub führt `.forgejo/workflows/` nicht aus. Ein Fehler dort fällt erst
  auf Forgejo auf. Stand 2026-12-17 sind die vier dort nie gelaufen.
- Jeder Lauf lädt Node 24 neu.
- Der Runner räumt Prozesse im Hintergrund nicht weg. Die Workflows
  beenden Server und PostgreSQL selbst, siehe
  [CI und Ablauf einer PR](../entwicklung/ci.md), „Prozesse im Hintergrund“.
