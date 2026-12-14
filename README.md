# Angola Succession · Registo de previsões

Previsões sobre a sucessão presidencial em Angola, registadas **antes** de os acontecimentos se darem.

- [`registry.csv`](registry.csv): uma linha por previsão, com data de registo, pergunta, critério de resolução, condição, prazo e probabilidade.
- [`MANIFESTO_PUBLICO.txt`](MANIFESTO_PUBLICO.txt): SHA-256 dos ficheiros (de acesso restrito) que produziram as previsões.

## Regras

1. Uma previsão registada nunca é alterada nem apagada. Uma revisão é uma linha nova, com novo id, que indica a anterior em `revisao_de`.
2. Quando o prazo chega, preenche-se `resultado` (1 = aconteceu, 0 = não aconteceu), a data e a fonte. A pontuação é o Brier: (probabilidade − resultado)².
3. Os erros também são publicados.

O histórico de commits deste repositório serve de registo da data em que cada previsão se tornou pública.

## Licença

CC BY 4.0. Cite como: *Angola Succession Dataset — Registo de previsões*, Eliseu Domingos.
