# Arquitetura de O radar das invasões

**Português** | [English](arquitetura.en.md)

## O caminho

```mermaid
flowchart LR
  A[Lista CISA KEV] --> D[Preparo em Python]
  B[EPSS] --> D
  C[CERT.br, Cetic.br, IBGE, Banco Central] --> D
  D --> E[Arquivos JSON]
  E --> F[Página no navegador]
  G[Sistemas marcados pela pessoa] --> F
  F --> H[Fila de correção]
```

## Os arquivos

| Arquivo | Papel |
|---|---|
| `falhas.js` | prazo, fila e chance de nova falha |
| `app.js` | abas e gráficos |
| `conteudo.js` | aulas, glossário e fontes |
| `comum/calculos.js` | estatística e previsão |
| `comum/mapa.js` | mapa do Brasil |
| `comum/graficos.js` | gráficos |
| `comum/territorio.js` | abas de região, estado, cidade e bairro |
| `en/` | a mesma página em inglês, gerada a partir dos arquivos acima |
| `dados/*.py` | preparo dos dados |

## Riscos pensados

| Risco | O que foi feito |
|---|---|
| Alguém tentar rodar código de fora na página | A CSP só aceita arquivos da pasta |
| Texto malicioso dentro dos dados baixados | O texto entra escapado na tela |
| A lista de sistemas da empresa vazar | Ela fica só na memória da aba e nunca é enviada |
| Dado velho parecer novo | A data da lista fica no topo da página |

## Camadas

1. **Transporte:** HTTPS com TLS, dado pelo GitHub Pages quando publicado.
2. **Navegador:** política de conteúdo que só aceita a própria pasta.
3. **Página:** textos escapados, sem biblioteca externa.
4. **Dados:** só números agregados e públicos; nenhum nome de vítima.
5. **Qualidade:** testes automáticos com `npm test`.

## Refazer os dados

Os programas em `dados/` leem os arquivos brutos das fontes, que são grandes e não estão no repositório. Baixe-os pelos links da aba Fontes. As pastas esperadas aparecem no começo de cada programa.
