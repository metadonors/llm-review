# llm-review

Revisore automatico delle PR dei repo Metadonors e Riseact. Su ogni PR, e su
ogni push diretto sui branch indicati, gpt-oss-120b su Scaleway AI fa due
revisioni, una su bug e qualità e una sulla sicurezza, e lascia un commento.
Prima di segnalare apre i file e cerca nel repository, in sola lettura: solo file
tracciati da git, mai quelli che possono contenere segreti. Legge anche il
`CLAUDE.md` o l'`AGENTS.md`.

Se sulla PR c'è almeno un rilievo di gravità alta o critica, il check diventa
rosso. Il merge resta possibile: chi lo fa lo stesso scrive nella PR il perché.

## Attivarlo in un repo

1. Il secret `SCALEWAY_LLM_GPT_OSS` nel repo, con la chiave dell'applicazione
   Scaleway `github-llm-review` (progetto AI). Lo imposta un amministratore.
2. Il file `.github/workflows/llm-review.yml`, in ogni branch che riceve PR:

```yaml
name: llm-review

on:
  pull_request:
    types: [opened, synchronize, reopened, ready_for_review]
  push:
    branches: [master]

permissions: {}

concurrency:
  group: llm-review-${{ github.event.pull_request.number || github.sha }}
  cancel-in-progress: true

jobs:
  llm-review:
    uses: metadonors/llm-review/.github/workflows/llm-review.yml@main
    permissions:
      contents: write
      pull-requests: write
    secrets:
      SCALEWAY_LLM_GPT_OSS: ${{ secrets.SCALEWAY_LLM_GPT_OSS }}
```

In `push` vanno i branch su cui si fa push diretto. Una modifica allo script
vale subito per tutti i repo che lo richiamano.

## Sviluppo

Solo libreria standard.

```sh
python3 -m unittest discover -s .
```

Repo pubblico: niente chiavi, nomi di clienti o dati nei file e nei test.
