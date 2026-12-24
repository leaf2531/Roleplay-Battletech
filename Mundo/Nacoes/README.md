# As nações — março de 3026

Cada nação tem a própria pasta [JOGADOR, 23/12/2026]. Dentro dela, sempre os mesmos nomes de subpasta:

| Subpasta | O que guarda |
|---|---|
| `Regras` | Doutrina, modelos de armas, peças e o que mais só vale para aquela nação |
| `Veiculos` | O catálogo de fichas curtas da nação e as fichas completas |
| `Armas` | Fichas completas de armas de infantaria e de lançadores |
| `Naves` | Fichas completas de naves |
| `Empresas` | Base industrial, armamentistas, cadeia de recursos e fichas de empresas |

As imagens ficam em `imagens`, ao lado da ficha que as usa. Subpasta sem ficha não existe ainda.

| Nação | Regras | Veículos | Armas | Naves | Empresas |
|---|---|---|---|---|---|
| [Federação dos Sóis](Federated_Suns/README.md) | 2 | 10 | 11 | 2 | 10 |
| [Comunidade de Lyran](Lyran_Commonwealth/README.md) | — | 3 | — | — | 3 |
| [Combine Draconis](Draconis_Combine/README.md) | — | 1 | — | — | 3 |
| [Confederação Capelana](Capellan_Confederation/README.md) | — | 3 | — | — | 3 |
| [Liga dos Mundos Livres](Free_Worlds_League/README.md) | — | 3 | — | — | 3 |
| [Charterhouse](Charterhouse/README.md) | — | — | 2 | — | 1 |
| [Magistrado de Canopus](Magistracy_of_Canopus/README.md) | — | 1 | — | — | — |

O número é o de documentos.

## Onde entra uma ficha nova

1. **Só uma nação fabrica ou usa:** na pasta da nação.
2. **Serve a várias Casas,** como o Courier e a ESC-22: em [`Mundo/Veiculos`](../Veiculos/Courier_COU-001.md) ou [`Mundo/Naves`](../Naves/ESC-22.md).
3. **Foi criada por uma e copiada pelas outras,** como o Starscream: na pasta de quem criou.
4. **Regra que vale para todos:** nos documentos gerais, em `Mundo/`. Regra de uma nação: na pasta `Regras` dela.

As regras próprias já estão separadas na Federação dos Sóis. As das outras quatro Casas continuam nos documentos gerais, nas seções que o índice de cada uma aponta.
