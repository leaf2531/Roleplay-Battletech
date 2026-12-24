# Regras de combate naval

> Regras do roleplay para navios e submarinos no oceano. Marcas: **[CÂNONE]** conferido no Sarna.net ou já registrado como cânone no repositório; **[RETCON]** regra da casa aprovada pelo jogador; **[JOGADOR]** decisão do jogador; **[INVENÇÃO]** criação do roleplay; **[ESTIMATIVA]** número proposto pelo narrador; **[NÃO VERIFICADO]** regra canônica usada sem conferência na sessão.
>
> Os navios e as classes estão em `Forcas_Navais.md`. As armas de solo e de aeronave estão em `Armas_de_Veiculos_e_Aeronaves.md`; os mísseis superfície-ar e os equipamentos, em `Regras_de_Combate.md`; a economia dos navios, em `Economia_das_Frotas_3026.md`. As armas de nave espacial só funcionam no vácuo (`Regras_de_Combate_Espacial.md`, seção 2) e não existem no mar. Os navios grandes usam as armas atmosféricas de nave (`Armas_Atmosfericas_de_Nave.md`), junto com os canhões navais; as armas do cânone ficaram para os BattleMechs, e as armas de solo dos navios pequenos são as da família de veículo de `Armas_de_Veiculos_e_Aeronaves.md` [RETCON de 19/12/2026].

---

## 0. Princípio

O navio de 3026 luta com as armas dos veículos de solo, com canhões navais de grosso calibre, com torpedos, minas e mísseis antinavio. Afunda quando a água entra mais depressa do que a tripulação consegue tirá-la. Como em todo o roleplay, a narrativa se molda ao resultado das contas [JOGADOR].

---

## 1. Escalas [JOGADOR quanto às duas escalas; ESTIMATIVA quanto aos detalhes]

| Escala | Hexágono | Turno | Quando |
|---|---|---|---|
| **Naval** | 1 km | 1 minuto | Mar aberto: duelos entre navios, comboios, caça a submarinos, campos minados; também a defesa aérea de área, com aeronaves em altitude e baterias superfície-ar de longo alcance (`Regras_de_Combate.md`, seção 2.14) |
| **De solo** | 30 m | 10 segundos [NÃO VERIFICADO quanto ao turno canônico] | A até 1 km da costa ou de unidades em terra; porto, abordagem e desembarque |

- **Troca de escala:** quando um navio entra a 1 hexágono naval da costa ou de unidades em terra, a ação passa para a escala de solo. Um turno naval vale seis turnos de solo.
- **Movimento na escala naval:** a cada turno, o navio avança a velocidade em km/h dividida por 60, guardando a fração. A 45 km/h, avança três hexágonos a cada quatro turnos. Mudar de rumo em mais de 60° num turno custa metade do avanço daquele turno.
- **Navio na escala de solo:** ocupa uma fila de hexágonos igual ao comprimento dividido por 30 m (um destróier de 150 m ocupa cinco). Ataques contra ele levam −2 para acertar: é um alvo enorme.

### 1.1 Armas de solo na escala naval [RETCON]

As armas de solo, as /AIR e as metralhadoras alcançam no máximo 720 m: na escala naval, só atiram em alvos no mesmo hexágono, na faixa curta. Quem alcança mais longe são os canhões navais, os torpedos navais, os mísseis antinavio e as baterias superfície-ar de longo alcance.

| Faixa naval | Distância |
|---|---|
| Curta | Mesmo hexágono até 3 hexágonos (até 3 km) |
| Média | Conforme a arma (tabela da seção 3) |
| Longa | Conforme a arma |
| Extrema | Só canhões navais pesados e mísseis antinavio |

---

## 2. Como se acerta [RETCON; estrutura do BattleTech]

- **Número-alvo:** perícia de artilharia da tripulação, mais a faixa (curta 0, média +2, longa +4, extrema +6), mais os modificadores. Acerta quem tirar o número-alvo ou mais em 2D6.
- **Perícia típica:** tripulação regular 4; veterana 3; de elite 2; verde 5 [INVENÇÃO, como no combate espacial].

| Situação | Modificador |
|---|---|
| Alvo navio de 5.000 t ou mais | −1 |
| Alvo parado ou fundeado | −1 |
| Quem dispara tem radar de tiro ligado | 0; sem radar e sem visada óptica, não dispara além da faixa curta |
| Noite, sem radar | +2 |
| Mar grosso (ondas de 4 m ou mais) | +1; tempestade, +2 |
| Quem dispara mudou de rumo em mais de 60° no turno | +1 |
| Inclinação do próprio navio (seção 7) | +1 a cada 2 compartimentos de diferença entre os bordos |
| Alvo coberto por cortina de fumaça | +2 |

---

## 3. Canhões navais [JOGADOR quanto às classes; ESTIMATIVA quanto aos números]

Os canhões de 76 a 406 mm das `Forcas_Navais.md` entram em três classes. Cada calibre pesa um tubo; uma torre dupla pesa o dobro, e uma tripla, o triplo, mais 10% de mecanismo da torre.

| Classe | Calibre | Dano (alto explosivo) | Faixas navais (km) | Alcance na escala de solo (hex) | Peso por tubo | Disparos por tonelada | Preço por tubo |
|---|---|---|---|---|---|---|---|
| **Leve** | 76 a 127 mm | 8 | Curta 0–2; média 3–5; longa 6–9 | 12 / 24 / 36 (360 / 720 / 1.080 m) | 10 t | 10 | 150.000 |
| **Média** | 152 a 203 mm | 15 | 0–3; 4–8; 9–15 | 15 / 30 / 45 | 30 t | 4 | 600.000 |
| **Pesada** | 280 a 406 mm | 30 | 0–4; 5–12; 13–25; extrema 26–35 | 18 / 36 / 54 | 90 t | 1,5 | 2.500.000 |

- **Cadência:** um disparo por tubo por turno de solo. Na escala naval, o turno de 1 minuto resolve como **uma salva por torre**: rola-se o acerto uma vez por torre, e cada tubo acerta ou erra com a mesma rolagem; uma salva gasta seis disparos por tubo.
- **Perfis por calibre**, como nos autocanhões (`Regras_de_Combate.md`, seção 2.5): o terço de baixo da faixa de calibre é rápido (cerca de 20% menos dano, 20% mais alcance, mais disparos por tonelada); o do meio é padrão; o de cima é pesado (20% mais dano, 20% menos alcance, menos disparos por tonelada).
- **Fogo indireto:** a classe média e a pesada disparam como artilharia contra a costa, com um observador (aeronave, tropa, drone ou radar de contrabateria):

| Classe | No hexágono do alvo | Hexágonos vizinhos | A dois hexágonos |
|---|---|---|---|
| Leve | Só fogo direto | — | — |
| Média | 15 | 5 | — |
| Pesada | 30 | 15 | 5 |

[Na escala de solo. Para comparar: o Long Tom faz 25, 15 e 5, CÂNONE, `Regras_de_Combate.md`, registro.]

- **Calor:** os canhões navais não geram calor nas regras, como as armas balísticas dos veículos.

### 3.1 Munições dos canhões navais [ESTIMATIVA]

| Munição | Efeito | Preço por tonelada |
|---|---|---|
| **Alto explosivo** | Dano cheio; meio dano contra blindagem de cinturão (seção 8.1) | Leve 6.000; média 9.000; pesada 15.000 |
| **Perfurante** | Dano cheio contra blindagem de cinturão; contra o resto, 80% do dano; +2 na rolagem de crítico; um acerto perfurante que atravessa a blindagem abaixo da linha d'água abre um rombo (seção 7) | O dobro do alto explosivo |
| **Antiaérea de proximidade** | Só leve e média; contra aeronaves, helicópteros, VTOLs e mísseis em voo: −2 para acertar, metade do dano | 1,5 vez o alto explosivo |
| **Iluminação** | Média e pesada; anula a penalidade de noite numa área de 3 km por 3 turnos navais | Igual ao alto explosivo |
| **Fumaça** | Leve e média; cortina de 1 km por 5 turnos navais: +2 para acertar através dela | Igual ao alto explosivo |

---

## 4. Torpedos e mísseis antinavio

### 4.1 Torpedos de lançador [CÂNONE]

O LRT e o SRT são lançadores de LRM e de SRM modificados para disparar dentro d'água, nos mesmos tamanhos e com os mesmos alcances; só os lançadores de torpedo disparam torpedos [CÂNONE]. Disponíveis na Esfera Interna desde 2380 [CÂNONE]. Na escala naval, atuam só no mesmo hexágono; são a arma dos navios pequenos, dos submarinos de bolso e das unidades de solo anfíbias.

### 4.2 Torpedos navais pesados e leves [RETCON]

Armas de longo curso, de um torpedo por tubo, que viajam vários turnos até o alvo, como os mísseis de nave do combate espacial.

| Torpedo | Lançador | Velocidade | Alcance | Dano | Guiagem | Peso | Preço |
|---|---|---|---|---|---|---|---|
| **Pesado, 533 mm** | Tubo de navio ou submarino, 6 t | 1 hex por turno naval (cerca de 60 km/h) | 20 km | 30 num só local, abaixo da linha d'água: abre 2 rombos | Conforme a munição | 1,5 t por torpedo | 90.000 |
| **Leve, 324 mm** | Tubo triplo de navio, 2 t; ou ponto de carga de aeronave | 1 hex por turno | 8 km | 15, abaixo da linha d'água: 1 rombo | Acústica ativa | 0,3 t; 1 ponto de carga | 30.000 |

- **Guiagem pela munição** [JOGADOR, como na regra aérea]: **fio** (o submarino guia até o impacto e não manobra mais que 30° por turno enquanto isso; imune a iscas); **acústica passiva** (segue o ruído do alvo: −1 contra navio acima de 30 km/h, +2 contra alvo silencioso); **acústica ativa** (dispara e esquece; denuncia-se ao alvo, que pode soltar iscas: +2). Preço: fio ×1; passiva ×1,2; ativa ×1,4.
- **Iscas acústicas:** navio ou submarino solta uma por turno contra um torpedo acústico que chega: +2 para acertar. 0,5 t por 6 iscas; 4.000 C-bills cada.

### 4.3 Mísseis antinavio [RETCON]

| Míssil | Lançador | Velocidade | Alcance | Dano | Guiagem | Peso | Preço |
|---|---|---|---|---|---|---|---|
| **Antinavio de superfície** | Caixa de 2, 4 t, em navio ou bateria costeira | 15 hex por turno (cerca de 900 km/h, rasante) | 60 km | 25 num só local, acima da linha d'água | Radar ativo terminal | 1 t por míssil | 70.000 |
| **Antinavio de aeronave** | Ponto de carga: 2 pontos | 15 hex por turno | 40 km | 20 num só local | Radar ativo terminal | 1 t | 60.000 |

Desde 19/12/2026, o antinavio de aeronave é a classe média do Antiship Missile, uma arma anti-'Mech de `Armas_de_Veiculos_e_Aeronaves.md` (seção 6.7), com dano cheio também contra DropShips [JOGADOR].

- O míssil rasante só é visto pelo radar do alvo nos últimos 15 km; a defesa tem um turno naval para reagir: AC/2 antiaéreos, munição antiaérea de proximidade, mísseis superfície-ar e iscas de radar (palha metálica lançada do navio: +2 contra mísseis de radar; 0,5 t por 6 cargas; 3.000 C-bills cada).
- **Ordem na chegada:** primeiro a defesa antiaérea do navio, depois as iscas, depois a rolagem para acertar, como no combate espacial.

---

## 5. Minas [JOGADOR quanto a existirem; ESTIMATIVA quanto aos números]

| Mina | Onde | Detona | Dano | Peso | Preço |
|---|---|---|---|---|---|
| **De contato** | Ancorada a até 5 m da superfície | Ao toque do casco | 25, abaixo da linha d'água: 1 rombo | 0,5 t | 4.000 |
| **De influência** | Ancorada ou de fundo, até 60 m | Pelo campo magnético e pelo ruído do navio | 35: 2 rombos | 1 t | 12.000 |
| **De fundo, contra submarinos** | Até 300 m | Pelo ruído; só contra submarinos em profundidade | 30 no submarino: 2 rombos | 1 t | 15.000 |

**Campo minado:** ocupa um hexágono naval, com densidade de 1 a 3 (1: cerca de 30 minas; 2: 60; 3: 100).
- Cada turno em que um navio entra ou se move dentro do hexágono, rola 2D6: com 11 ou mais na densidade 1, 9 ou mais na densidade 2, 7 ou mais na densidade 3, uma mina detona contra ele.
- Navio a até 10 km/h rola com +1 no número necessário (minas de influência sentem menos).
- **Lançamento:** um navio lança-minas lança um hexágono de densidade 1 em 30 minutos; aeronaves lançam minas como bombas, 1 por ponto de carga.
- **Varredura:** um caça-minas limpa um nível de densidade de um hexágono em 2 horas, com 2D6 de 10 ou mais para não detonar uma mina contra si a cada hora.

**Minas terrestres** (para o kit de desminagem dos veículos, `Regras_de_Combate.md`, seção 2.15): mina antitanque, 10 de dano na unidade que entra no hexágono, com 7 ou mais em 2D6; antipessoal, 5 contra infantaria, com 7 ou mais [RETCON; a regra canônica de campo minado fica NÃO VERIFICADO].

---

## 6. Submarinos e sonar [JOGADOR quanto a entrarem; ESTIMATIVA quanto aos números]

### 6.1 Profundidades

| Profundidade | O que o submarino faz | O que o vê |
|---|---|---|
| **Superfície** | Navega como navio | Tudo: radar, olho, sensores orbitais |
| **Periscópio**, até 15 m | Olha e dispara torpedos e mísseis antinavio de tubo | Radar a curta distância, aeronaves, sonar |
| **Rasa**, até 100 m | Dispara torpedos guiados por sonar | Sonar; aeronaves com bóias sonoras |
| **Profunda**, até 300 m | Dispara torpedos; não dispara mísseis | Sonar; escapa dos sensores orbitais |

- Abaixo de 50 m, o submarino escapa dos sensores orbitais [INVENÇÃO, sobre o CÂNONE dos postos submarinos da Federação, `Forcas_Navais.md`, seção 1].
- Mudar de uma profundidade para a vizinha leva um turno naval.

### 6.2 Detecção

| Sensor | Detecta |
|---|---|
| **Sonar passivo** | Navio de superfície acima de 30 km/h a 20 hexágonos; abaixo disso, a 8; submarino acima de 20 km/h a 6; submarino silencioso, abaixo de 10 km/h, a 2. Não denuncia quem escuta |
| **Sonar ativo** | Qualquer coisa a até 10 hexágonos; denuncia o navio que pinga a até 20 |
| **Bóias sonoras** | Lançadas de aeronave ou helicóptero; sonar passivo de 4 hexágonos em volta de cada bóia, por 2 horas; 0,1 t por bóia; 2.000 C-bills |
| **Radar de navio** | Navio de superfície a 40 km; periscópio a 5 km; míssil rasante a 15 km. É percebido a 80 km |
| **Radar de helicóptero,** a 1.500 m | Navio a 100 km; míssil rasante a 40 km. É percebido a 200 km |
| **Avião de alerta antecipado,** a 8.000 m | Navio a 200 km; míssil rasante a 60 km. É percebido a 400 km |
| **Sensor orbital** | Tudo na superfície do mar; nada abaixo de 50 m |

### 6.3 Armas contra submarinos

| Arma | Efeito | Peso | Preço |
|---|---|---|---|
| **Torpedo naval** | Ver 4.2 | | |
| **Carga de profundidade** | Do navio, sobre o submarino no mesmo hexágono naval: 20 de dano com 8 ou mais em 2D6, ajustada à profundidade que o sonar indicar; sem sonar ativo, 10 ou mais | 0,25 t; rampa de lançamento de 1 t com 8 cargas | 2.000 |
| **Morteiro antissubmarino** | Salva de 12 cargas pequenas, até 1 hexágono à frente: 15 de dano com 7 ou mais; só com contato de sonar | Lançador de 3 t; 0,5 t por salva | 6.000 por salva |
| **Torpedo leve de aeronave** | Ver 4.2 | | |

Um submarino atingido abaixo da profundidade de periscópio sofre também os rombos da seção 7, e cada rombo, abaixo de 100 m, alaga dois compartimentos em vez de um.

---

## 7. Alagamento e afundamento [JOGADOR quanto a entrarem; ESTIMATIVA quanto aos números]

| Tipo de navio | Compartimentos estanques |
|---|---|
| Patrulheiro e lancha | 4 |
| Corveta | 6 |
| Fragata | 8 |
| Destróier | 10 |
| Submarino | 8 |
| Cruzador | 14 |
| Encouraçado e porta-aviões | 18 |

- **Rombo:** abre-se quando um torpedo, uma mina, um acerto perfurante abaixo da linha d'água ou uma bomba que cai a um hexágono de solo do casco (dano de quase acerto) atravessa a blindagem de uma seção. Cada rombo alaga **um compartimento por turno naval** enquanto não for controlado.
- **Controle de avarias:** no fim de cada turno naval, a tripulação rola 2D6 por rombo aberto; com 8 ou mais (6 ou mais para tripulação veterana ou de elite), o rombo é contido. Rombos de 2 contam como dois rombos.
- **Velocidade:** cai 10% por compartimento alagado.
- **Inclinação:** compartimentos alagados de um bordo a mais que do outro: a cada 2 de diferença, +1 para os canhões do próprio navio acertarem.
- **Afundamento:** com metade dos compartimentos alagados, o navio afunda em 1D6 × 5 minutos, tempo para abandonar o navio; com dois terços, em 1D6 minutos. Bombear um compartimento alagado leva 1 hora com o navio parado.
- **Dano acima da linha d'água** não alaga.

---

## 8. Blindagem, estrutura e dano

### 8.1 Blindagem

| Blindagem | Pontos por tonelada | Efeito | Preço por tonelada |
|---|---|---|---|
| **Padrão** | 16 | Toda arma fere normalmente | 10.000 |
| **De cinturão** | 12 | Só em cruzadores, encouraçados e porta-aviões, nos flancos e na linha d'água: alto explosivo, metralhadoras e mísseis de lançador fazem metade do dano; perfurante, torpedo, mina e míssil antinavio fazem o dano cheio | 18.000 |

[ESTIMATIVA]

### 8.2 Seções, estrutura e faixas típicas

- **Seções:** proa, bordo esquerdo, bordo direito, popa e superestrutura. Acertos de cima (bombas, artilharia, aeronaves em mergulho) caem na superestrutura; torpedos e minas, no bordo do lado em que vieram, abaixo da linha d'água.
- **Estrutura:** o dano que passa da blindagem de uma seção vai para a estrutura do navio. Estrutura a zero: o navio para, sem máquinas nem armas, e afunda em 1D6 × 10 minutos se tiver rombos abertos.

| Tipo | Blindagem total | Estrutura |
|---|---|---|
| Patrulheiro e lancha | 40 a 120 | 30 |
| Corveta | 150 a 250 | 80 |
| Fragata | 250 a 400 | 120 |
| Destróier | 400 a 600 | 180 |
| Submarino | 150 a 400 | 100 |
| Cruzador | 800 a 1.400 | 300 |
| Porta-aviões | 1.200 a 2.000 | 450 |
| Encouraçado | 1.800 a 3.000 | 500 |

[ESTIMATIVA. Cada ficha de navio dá os números do modelo.]

### 8.3 Rendição e presa [JOGADOR, 23/12/2026; ESTIMATIVA quanto às válvulas]

- **No mar, quem recua pode ser atacado até se render.** Rende-se quem arria a bandeira, para as máquinas e aponta os canhões para longe. Náufragos, botes e navios-hospital marcados estão protegidos.
- **Presa:** só o navio parado, sem incêndio e com menos de um terço dos compartimentos alagados.
- **Válvulas de fundo:** se a tripulação não for detida em 5 minutos, afunda o próprio navio com 8 ou mais em 2D6: 2 rombos.

### 8.4 Acertos críticos

Rola-se crítico quando um acerto faz, sozinho, 10% ou mais da blindagem original da seção; quando a seção já perdeu toda a blindagem; e em todo acerto perfurante, com +2.

| 2D6 | Crítico |
|---|---|
| 2 a 5 | Nenhum |
| 6 | A arma de maior calibre da seção para |
| 7 | Incêndio: 5 de dano na estrutura por turno naval até ser apagado (2D6 de 7 ou mais por turno) |
| 8 | Radar ou sonar: −1 para acertar; no segundo, só visada óptica |
| 9 | Rombo, mesmo acima da linha d'água: o casco racha |
| 10 | Máquinas: velocidade cai 25% |
| 11 | Ponte: −2 em todos os testes por 2 turnos navais; no segundo, o comando passa ao posto secundário |
| 12 | Paiol: 2D6 de 10 ou mais, explode (o navio afunda em 1D6 minutos); com menos, incêndio grave e a torre da seção fica sem munição |

---

## 9. Navio contra terra [JOGADOR quanto a entrar]

- **Bombardeio costeiro:** canhões médios e pesados em fogo indireto (seção 3), com observador; os mísseis antinavio não atacam alvos em terra.
- **Foguetes:** o Congreve Mk 240 da Marinha da Federação, com 24 foguetes de 240 mm, bombardeia a costa a até 80 km: 40 no hexágono e 20 nos vizinhos por par (`Nacoes/Federated_Suns/Armas/Congreve_e_Hale.md`, seção 4.3) [JOGADOR, 23/12/2026].
- **Fogo direto contra a costa:** na escala de solo, com os alcances da tabela da seção 3.
- **Unidades em terra contra navios:** 'Mechs, tanques e infantaria atiram com os alcances de solo; o navio leva −2 por ser alvo enorme. Artilharia de solo contra navio em movimento: +2. Acertos de armas de solo caem acima da linha d'água, salvo torpedos e munição perfurante de canhão de 150 mm ou mais.
- **'Mechs na água:** um 'Mech em água rasa atira normalmente contra o navio; em água funda, só com armas que estejam fora d'água [regra canônica de profundidade NÃO VERIFICADO].
- **Bateria costeira:** canhões navais e lançadores antinavio em casamata. Blindagem de casamata: o primeiro acerto de cada turno contra ela faz metade do dano.
- **Desembarque:** lanchas e navios de desembarque das `Forcas_Navais.md` põem a tropa na praia na escala de solo; o navio de apoio cobre com fogo direto.

---

## 10. Defesa aérea do navio

- **AC/2 antiaéreos:** com munição flak de autocanhão, contra aeronaves, helicópteros, VTOLs e mísseis (`Regras_de_Combate.md`, seção 2.5).
- **Munição antiaérea de proximidade** dos canhões navais leves e médios (seção 3.1).
- **Mísseis superfície-ar navais:** as três famílias da seção 2.14 de `Regras_de_Combate.md` existem em versão naval, com o mesmo peso e o mesmo preço.
- **Contra mísseis antinavio:** um AC/2 antiaéreo derruba um míssil rasante com 8 ou mais em 2D6; um míssil superfície-ar de curto alcance, com 7 ou mais; as iscas de radar dão +2 para o míssil acertar.

Quem perde o espaço e o céu perde o mar [INVENÇÃO, `Forcas_Navais.md`, seção 1].

---

## 11. Registro

### CÂNONE verificado (19/12/2026)

- Torpedos: lançadores de LRM e SRM modificados para disparar dentro d'água; o LRT tem os mesmos tamanhos do LRM; só lançadores de torpedo disparam torpedos; LRT-5 de 2 t, 24 por tonelada, alcances 7/14/21, mínimo 6, disponível na Esfera Interna desde 2380; SRT-6 de 3 t, 15 por tonelada, alcances 3/6/9 — https://www.sarna.net/wiki/Torpedo , https://www.sarna.net/wiki/Long_Range_Torpedo , https://cfw.sarna.net/wiki/LRT-5 e https://www.sarna.net/wiki/SRT-6
- Long Tom: 25, 15 e 5 de dano em área — registro de `Regras_de_Combate.md` (18/12/2026).
- Postos submarinos da Federação e Argo destruídos debaixo d'água por aeronaves — `Forcas_Navais.md`, registro.

### RETCON (decisões do jogador, 19/12/2026)

Duas escalas, a naval de 1 km e 1 minuto e a de solo; classes próprias de canhão naval; alagamento e afundamento; torpedos e minas; submarinos e sonar; navio contra terra.

### ESTIMATIVA

Todos os números de canhões, munições, torpedos navais, mísseis antinavio, minas, sonar, compartimentos, blindagens, estruturas, críticos e preços.

### INVENÇÃO

Os sensores orbitais cegos abaixo de 50 m; os nomes genéricos das armas.

### NÃO VERIFICADO

Turno canônico de 10 segundos; regra canônica de campo minado; regra canônica de 'Mechs em água funda.
