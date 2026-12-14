# Angola Succession · Registo de previsões

Previsões sobre a sucessão presidencial em Angola, registadas **antes** de os acontecimentos se darem.

- [`registry.csv`](registry.csv): uma linha por previsão, com data de registo, pergunta, critério de resolução, condição, prazo e probabilidade.
- [`MANIFESTO_PUBLICO.txt`](MANIFESTO_PUBLICO.txt): SHA-256 dos ficheiros que produziram as previsões.
- [`02_e_depois_disto/data/`](02_e_depois_disto/data/): dados da segunda publicação, *E depois disto…*:
  - `parallel_cases.csv`: os casos de sucessão comparáveis, codificados;
  - `parallel_codebook.csv`: o significado e a regra de codificação de cada variável;
  - `parallel_cases_scored.csv`: os casos com as pontuações calculadas;
  - `backtest_results.csv`: o backtest das previsões nos casos passados;
  - `lideranca.csv`: se o antecessor deixou a liderança do partido até 12 e até 36 meses depois, com o critério usado;
  - `fontes.csv`: as fontes consultadas para cada caso (URL e data de consulta).

  O SHA-256 de cada um destes ficheiros coincide com o registado em `MANIFESTO_PUBLICO.txt` (`sha256sum -c` a partir da pasta certa, ou compare à mão).

## Regras

1. Uma previsão registada nunca é alterada nem apagada. Uma revisão é uma linha nova, com novo id, que indica a anterior em `revisao_de`.
2. Quando o prazo chega, preenche-se `resultado` (1 = aconteceu, 0 = não aconteceu), a data e a fonte. A pontuação é o Brier: (probabilidade − resultado)².
3. Os erros também são publicados.

O histórico de commits deste repositório serve de registo da data em que cada previsão se tornou pública.

## Licença

CC BY 4.0. Cite como: *Angola Succession Dataset — Registo de previsões*, Eliseu Domingos.
