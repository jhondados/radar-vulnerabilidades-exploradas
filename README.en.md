# The intrusion radar

[Português](README.md) | **English**

The flaws already being used in attacks, and what to fix first.

**[Open the page](https://jhondados.github.io/radar-vulnerabilidades-exploradas/en/)**

![Opening screen of The intrusion radar](en/capa.png)

## The story

A small company receives a list with hundreds of flaws to fix and has one person to handle it. Where to start? The severity score helps little: almost everything is "critical". This project asks another question: **what is already being used in real attacks?**

You mark the systems the company uses. The radar shows their exploited flaws, says how many days there are to fix them and builds the queue.

## What is inside

| Part | What it shows |
|---|---|
| Radar, flaws and ports | The official list of exploited flaws, the likelihood of attack and the connections CERT.br observes |
| Companies | How Brazilian companies protect themselves, by size, sector and region |
| Brazil, regions, states, cities and neighborhoods | Maps with filters and profiles |
| Crossings and forecasts | What moves together, and what to expect |
| Learn, inside and glossary | Seven lessons, architecture and the code |

## How the queue is built

The deadline follows the table in directive BOD 26-04, from CISA, the United States cybersecurity agency. It combines four questions: can the machine be reached from the internet? Is the flaw already exploited? Can the attack be automated? Is the control total? The result goes from three days to the next update. The directive applies to US federal agencies; here it serves as a reference.

## What the data showed

- 398 flaws entered the list in 2026.
- The typical deadline to fix fell from 21 to 3 days.
- 24% of the flaws already exploited had less than a 10% predicted chance of attack in EPSS. One score alone is not enough.
- The forecast of new flaws was tested on 2,325 past bets: an error of 0.078, against 0.098 for always betting on the average (Brier score, the lower the better).

## Run it on your computer

The page reads data files, so it needs a local server. With Python installed:

```
git clone https://github.com/jhondados/radar-vulnerabilidades-exploradas.git
cd radar-vulnerabilidades-exploradas
python -m http.server 8000
```

Then open `http://localhost:8000/en/` in the browser. There is nothing to install: no external library is used.

To run the tests, with Node.js 20 or newer:

```
npm test
```

## Where the data about Brazil comes from

| Data | Source | Period |
|---|---|---|
| Population | IBGE, estimates | 2026 |
| Home internet, age, literacy, neighborhoods | IBGE, Census | 2022 |
| GDP per person | IBGE | 2023 |
| Companies and jobs | IBGE, Central Register of Companies | latest year published |
| Internet by state | IBGE, PNAD Contínua | 2016 to 2025, without 2020 |
| Municipal HDI | UNDP, Ipea and FJP | 2010, the latest by city |
| Pix by city | Central Bank of Brazil | 2026 |
| Scams by state | Brazilian Forum on Public Safety | 2024 and 2025 |
| Scams by city, hour and age | Rio Grande do Sul public safety department (SSP) | January 2024 to November 2026 |
| Scams by city | Rio de Janeiro Public Safety Institute (ISP) | 2014 to November 2026 |

That is 5,571 municipalities and 17,576 neighborhoods. The links are in the Sources tab. The MIT license covers the code; the data follows the rules of each source.

## What the crossings show, and what they do not

Twenty figures about the cities were compared with scams reported to the police, in three separate tests: Rio Grande do Sul in 2024, Rio Grande do Sul in 2026 and Rio de Janeiro in 2026. Seventeen repeated in all three. The strongest is digital exposure, an index that joins internet, Pix use and companies: 0.65, 0.60 and 0.81.

- Moving together is not causing.
- A police report is not the same as a scam: some people never report.
- Only two states publish by city in a comparable way, so this does not hold for the whole country.
- The forecasts were tested on the past, and the error of each one appears beside it.

Besides the data about Brazil: [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) of Dec 30, 2026, [EPSS](https://www.first.org/epss/), statistics from [CERT.br](https://stats.cert.br/) and [TIC Empresas 2025](https://cetic.br/pt/pesquisa/empresas/) (in Portuguese).

## Limits

The page is a snapshot of the date shown at the top. It does not scan any network and does not replace a professional assessment.

## Page security

- A content policy (CSP) only lets code from this folder run.
- No request goes to another site: no tracker, external font or external library.
- Nothing is written to the device.

The full design is in [docs/arquitetura.en.md](docs/arquitetura.en.md). File names and code comments are in Portuguese.

## License

Code under the [MIT license](LICENSE). The fonts use the [SIL Open Font License](comum/fontes/OFL.txt). Made by [Jhon Martinez](https://www.jhonmartinez.com).
