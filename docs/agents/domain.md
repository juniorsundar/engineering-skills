# Domain Docs

## Before exploring

Read repo-root `GLOSSARY.md` and relevant ADRs in `docs/adr/`.

If `GLOSSARY-MAP.md` exists, follow it to the glossaries relevant to the
topic. Also check relevant context-scoped ADRs in
`src/<context>/docs/adr/`.

If these documents do not exist, proceed silently. Domain modeling
creates them lazily when terms or decisions are resolved; do not
scaffold empty documents.

## Vocabulary

Use the terms defined in the relevant glossary. If a needed concept is
missing, reconsider the terminology or flag the gap for domain modeling.

## ADR conflicts

Explicitly flag proposals that contradict an existing ADR, naming the
ADR and explaining why the decision may need reopening.
