# Architecture of The intrusion radar

[Português](arquitetura.md) | **English**

## The path

```mermaid
flowchart LR
  A[CISA KEV list] --> D[Preparation in Python]
  B[EPSS] --> D
  C[CERT.br, Cetic.br, IBGE, Central Bank] --> D
  D --> E[JSON files]
  E --> F[Page in the browser]
  G[Systems marked by the person] --> F
  F --> H[Queue of fixes]
```

## The files

| File | Role |
|---|---|
| `falhas.js` | deadline, queue and chance of a new flaw |
| `app.js` | tabs and charts |
| `conteudo.js` | lessons, glossary and sources |
| `comum/calculos.js` | statistics and forecasting |
| `comum/mapa.js` | map of Brazil |
| `comum/graficos.js` | charts |
| `comum/territorio.js` | region, state, city and neighborhood tabs |
| `en/` | the same page in English, generated from the files above |
| `dados/*.py` | data preparation |

## Risks considered

| Risk | What was done |
|---|---|
| Someone trying to run outside code on the page | The CSP only accepts files from this folder |
| Malicious text inside the downloaded data | Text is escaped before it reaches the screen |
| The company's list of systems leaking | It stays only in the tab's memory and is never sent |
| Old data looking new | The date of the list is at the top of the page |

## Layers

1. **Transport:** HTTPS with TLS, provided by GitHub Pages when published.
2. **Browser:** a content policy that only accepts this folder.
3. **Page:** escaped text, no external library.
4. **Data:** only aggregated public numbers; no victim names.
5. **Quality:** automated tests with `npm test`.

## Rebuilding the data

The programs in `dados/` read the raw files from the sources, which are large and not in the repository. Download them from the links in the Sources tab. The expected folders are listed at the start of each program.
