# O radar das invasões

**Português** | [English](README.en.md)

As falhas que já estão sendo usadas em ataques, e o que corrigir primeiro.

**[Abrir a página](https://jhondados.github.io/radar-vulnerabilidades-exploradas/)**

![Tela inicial de O radar das invasões](capa.png)

## A história

Uma empresa pequena recebe uma lista com centenas de falhas para corrigir e tem uma pessoa para cuidar disso. Por onde começar? A nota de gravidade ajuda pouco: quase tudo é "grave". Este projeto usa outra pergunta: **o que já está sendo usado em ataques de verdade?**

Você marca os sistemas que a empresa usa. O radar mostra as falhas exploradas deles, diz quantos dias há para corrigir e monta a fila.

## O que tem dentro

| Parte | O que mostra |
|---|---|
| Radar, falhas e portas | A lista oficial de falhas exploradas, a chance de ataque e as conexões que o CERT.br observa |
| Empresas | Como as empresas brasileiras se protegem, por tamanho, setor e região |
| Brasil, regiões, estados, cidades e bairros | Mapas com filtros e fichas |
| Cruzamentos e previsões | O que anda junto, e o que esperar |
| Aprender, por dentro e glossário | Sete aulas, arquitetura e o código |

## Como a fila é feita

O prazo segue a tabela da norma BOD 26-04, da CISA, agência de segurança cibernética dos Estados Unidos. Ela combina quatro perguntas: a máquina é alcançável pela internet? A falha já é explorada? O ataque pode ser automático? O controle é total? O resultado vai de três dias até a próxima atualização. A norma vale para órgãos federais americanos; aqui ela serve de referência.

## O que os dados mostraram

- 398 falhas entraram na lista em 2026.
- O prazo típico de correção caiu de 21 para 3 dias.
- 24% das falhas já exploradas tinham menos de 10% de chance prevista de ataque pelo EPSS. Uma nota sozinha não basta.
- A previsão de novas falhas foi testada em 2.325 apostas no passado: erro de 0,078, contra 0,098 de quem aposta sempre na média (nota de Brier, quanto menor, melhor).

## Ver funcionando no seu computador

A página lê arquivos de dados, então precisa de um servidor local. Com Python instalado:

```
git clone https://github.com/jhondados/radar-vulnerabilidades-exploradas.git
cd radar-vulnerabilidades-exploradas
python -m http.server 8000
```

Depois abra `http://localhost:8000` no navegador. Não há nada para instalar: nenhuma biblioteca externa é usada.

Para rodar os testes, com Node.js 20 ou mais novo:

```
npm test
```

## De onde vêm os dados do Brasil

| Dado | Fonte | Período |
|---|---|---|
| População | IBGE, estimativas | 2026 |
| Internet em casa, idade, alfabetização, bairros | IBGE, Censo | 2022 |
| PIB por pessoa | IBGE | 2023 |
| Empresas e emprego | IBGE, Cadastro Central de Empresas | último ano publicado |
| Internet por estado | IBGE, PNAD Contínua | 2016 a 2025, sem 2020 |
| IDH municipal | PNUD, Ipea e FJP | 2010, o último por cidade |
| Pix por cidade | Banco Central | 2026 |
| Golpes por estado | Fórum Brasileiro de Segurança Pública | 2024 e 2025 |
| Golpes por cidade, hora e idade | SSP do Rio Grande do Sul | janeiro de 2024 a novembro de 2026 |
| Golpes por cidade | ISP do Rio de Janeiro | 2014 a novembro de 2026 |

São 5.571 municípios e 17.576 bairros. Os links estão na aba Fontes. A licença MIT vale para o código; os dados seguem as regras de cada fonte.

## O que os cruzamentos mostram, e o que não mostram

Vinte dados das cidades foram comparados com o golpe registrado na polícia, em três provas separadas: Rio Grande do Sul em 2024, Rio Grande do Sul em 2026 e Rio de Janeiro em 2026. Dezessete se repetiram nas três. O mais forte é a exposição digital, um índice que junta internet, uso do Pix e empresas: 0,65, 0,60 e 0,81.

- Andar junto não é causar.
- Registro na polícia não é o mesmo que golpe: há quem não registre.
- Só dois estados publicam por cidade de um jeito comparável, então isso não vale para o país inteiro.
- As previsões foram testadas no passado, e o erro de cada uma aparece ao lado dela.

Além dos dados do Brasil: [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) de 30/12/2026, [EPSS](https://www.first.org/epss/), estatísticas do [CERT.br](https://stats.cert.br/) e [TIC Empresas 2025](https://cetic.br/pt/pesquisa/empresas/).

## Limites

A página é uma fotografia da data mostrada no topo. Ela não examina nenhuma rede e não substitui a avaliação de um profissional.

## Segurança da página

- Uma política de conteúdo (CSP) só deixa rodar código desta pasta.
- Nenhum pedido sai para outro site: sem rastreador, fonte externa ou biblioteca externa.
- Nada é gravado no aparelho.

O desenho completo está em [docs/arquitetura.md](docs/arquitetura.md).

## Licença

Código sob [licença MIT](LICENSE). As fontes de letra usam a [SIL Open Font License](comum/fontes/OFL.txt). Feito por [Jhon Martinez](https://www.jhonmartinez.com).
