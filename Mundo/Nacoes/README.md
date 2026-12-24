# As nações — março de 3026

Cada nação tem a própria pasta [JOGADOR, 23/12/2026]. Dentro dela, sempre os mesmos nomes de subpasta:

| Subpasta | O que guarda |
|---|---|
| `Doutrina` | Como a nação organiza a tropa, manda e luta |
| `Regras` | Manobras, modelos de armas, mísseis, miômero, peças e o que mais só vale para aquela nação |
| `BattleMechs` | Fichas completas de BattleMechs. A lista de todos os modelos é [geral](../Lista_de_BattleMechs_3026.md) |
| `Veiculos` | O catálogo de fichas curtas da nação e as fichas completas |
| `Armas` | Fichas completas de armas de infantaria e de lançadores |
| `Naves` | Fichas completas de naves |
| `Empresas` | Base industrial, armamentistas, cadeia de recursos e fichas de empresas |

As imagens ficam em `imagens`, ao lado da ficha que as usa. Subpasta sem ficha não existe ainda.

| Nação | Doutrina | Regras | BattleMechs | Veículos | Armas | Naves | Empresas |
|---|---|---|---|---|---|---|---|
| [Federação dos Sóis](Federated_Suns/README.md) | 4 | 1 | 2 | 16 | 13 | 5 | 10 |
| [Comunidade de Lyran](Lyran_Commonwealth/README.md) | 1 | 1 | — | 3 | — | — | 3 |
| [Combine Draconis](Draconis_Combine/README.md) | 1 | 1 | — | 1 | — | — | 3 |
| [Confederação Capelana](Capellan_Confederation/README.md) | 1 | 1 | — | 3 | — | — | 3 |
| [Liga dos Mundos Livres](Free_Worlds_League/README.md) | 1 | 1 | — | 3 | — | — | 3 |
| [Charterhouse](Charterhouse/README.md) | — | — | — | — | 2 | — | 1 |
| [Magistrado de Canopus](Magistracy_of_Canopus/README.md) | — | — | — | 1 | — | — | — |
| [Independentes, de Casa nenhuma](Independentes/README.md) | — | — | — | 1 | — | 1 | — |

O número é o de documentos.

## Onde entra uma ficha nova

1. **Só uma nação fabrica ou usa:** na pasta da nação.
2. **Serve a várias Casas,** como o Courier e a ESC-22: na pasta [`Independentes`](Independentes/README.md).
3. **Foi criada por uma e copiada pelas outras,** como o Starscream: na pasta de quem criou.
4. **Regra que vale para todos:** nos documentos gerais, em `Mundo/`. Regra de uma nação: na pasta `Regras` dela.
5. **Doutrina:** na pasta `Doutrina` da nação. Fala de funções, não de modelos de veículo.

As cinco Casas têm as três pastas: `Veiculos`, `Doutrina` e `Regras`. As regras já decididas de cada uma saíram dos documentos gerais, que guardam o índice. A doutrina só está completa na Federação dos Sóis; nas outras quatro, o documento está aberto, com a lista do que falta decidir.
