# Armas de veículos e aeronaves — Esfera Interna, 3026

> Este documento traz as famílias de armas dos blindados, dos helicópteros, dos VTOLs, dos caças atmosféricos, dos bombardeiros e dos caças aeroespaciais. Junto com elas estão as munições, a proteção, os sensores, a guerra eletrônica, os drones, a engenharia e a doutrina terrestre. As armas são inspiradas nas armas reais do século XXI.
>
> Marcas:
> - **[CÂNONE]**: conferido no Sarna.net ou já registrado no repositório.
> - **[RETCON]**: regra da casa aprovada pelo jogador.
> - **[JOGADOR]**: decisão do jogador.
> - **[INVENÇÃO]**: criação do roleplay.
> - **[ESTIMATIVA]**: número do narrador.
> - **[NÃO VERIFICADO]**: não conferido.
>
> Relacionados:
> - `Regras_de_Combate.md`: armas de 'Mech, mísseis superfície-ar (2.14), equipamentos de solo (2.15) e o Guardian (2.16).
> - `Armas_Atmosfericas_de_Nave.md`.
> - `Regras_de_Combate_Espacial.md`.
> - `Regras_de_Combate_Naval.md`: minas e mísseis antinavio.
> - `Combustivel_e_Propulsao_3026.md`: combustível dos blindados, seção 10.
> - `Veiculos_de_Combate.md`: o catálogo, a converter.
> - `Estrutura_Militar_das_Grandes_Casas.md`.

---

## 0. As decisões [JOGADOR, 19/12/2026]

**Por que os veículos têm armas próprias**
- **As armas do cânone ficam só com os BattleMechs.** São muito superiores às dos veículos [JOGADOR].
- **Os veículos são feitos em massa.** São fáceis de repor, e modelos novos aparecem o tempo todo. As configurações servem a quatro papéis:
  - apoiar a infantaria;
  - combater outros blindados;
  - dar apoio antiaéreo;
  - dar apoio anti-'Mech.
- **O motivo no mundo** [INVENÇÃO]:
  - As fábricas de armas de 'Mech produzem pouco e vendem tudo aos 'Mechs.
  - Os veículos usam armas de linha de montagem, que qualquer mundo industrial fabrica.
  - Essa tecnologia, do século XXI, nunca se perdeu (`Regras_de_Combate.md`, seção 2.4).

**Os dois graus de arma**
- **Padrão:** a arma de produção em massa.
  - Inferior às armas de 'Mech.
  - Contra outros blindados, rende o mesmo que a arma de 'Mech da mesma massa.
  - Contra blindagem de grau de 'Mech, faz só um quarto do dano.
  - Tem alcance realista.
- **Anti-'Mech:**
  - Faz o mesmo dano da arma de 'Mech equivalente, contra qualquer alvo, com alcance parecido.
  - Pesa cerca de 50% mais que ela.
  - A munição anti-'Mech só serve nas armas anti-'Mech.

**O que fica fora**
- **Energia:** nada de armas de energia nos veículos. Lasers e PPCs pedem quantidades cavalares de energia e ficam com os 'Mechs e as naves.
  - A maioria dos tanques tem motor a combustão.
  - Exceções caras, como o Dreadnought, têm motor de fusão.
  - Só esses podem levar a única arma de energia da família: o canhão de partículas anti-'Mech, o Arc Cannon (seção 3).
- **Munição vagante:** fica fora da artilharia de veículo. Os lançadores múltiplos de foguetes, que também ficavam, entraram em 23/12/2026 [JOGADOR]: seção 4.5.
- **Drones armados:** proibidos (seção 11).

**Escopo**
- **Caças aeroespaciais:** usam a família de aeronave, que funciona no vácuo e na atmosfera (seção 6).
- **Nomes:** quatro camadas.
  - Família em inglês: Tank Gun.
  - Designação militar ao estilo real, por Casa: M-120, KwK 120, Type 14...
  - Modelo de fabricante: Ashcombe, Brandt...
  - Nome popular, quando houver.
- **Preço:** barato, e fabricado em qualquer mundo industrial.
- **Conversão do catálogo:** peso por peso, numa etapa seguinte (seção 15).

---

## 1. Regras gerais [RETCON; ESTIMATIVA quanto aos números, salvo onde marcado]

### 1.1 Padrão e anti-'Mech

**Arma padrão**
- Contra blindados de grau de veículo, infantaria, estruturas e aeronaves convencionais, faz o dano da tabela.
- Contra alvos de blindagem de grau de 'Mech (1.2):
  - soma o dano de todos os projéteis que acertaram no ataque;
  - divide por 4 e arredonda para baixo;
  - aplica o resultado em grupos de 5, como uma salva.
- Se der zero, o ataque só marca a pintura.

**Arma anti-'Mech**
- Faz o dano da tabela contra qualquer alvo.
- Quando dispara munição padrão (alto explosivo, munição perfurante), vale como arma padrão naquele disparo: um quarto contra grau de 'Mech.
- O dano cheio contra 'Mechs vem da munição anti-'Mech (seção 7.2).

**Massa e preço**
- A arma anti-'Mech pesa 1,5 vez a arma de 'Mech de mesmo dano e custa o preço dela.
- A arma padrão custa 40% do preço da arma de 'Mech de massa parecida.
- A munição padrão custa 60% da munição da arma de 'Mech equivalente.

### 1.2 Quem tem blindagem de grau de 'Mech [JOGADOR]

| Alvo | Grau |
|---|---|
| BattleMechs | 'Mech |
| Caças aeroespaciais | 'Mech |
| Naves, de DropShip para cima, e naves auxiliares | 'Mech |
| Veículos de fusão de ponta com blindagem de 'Mech (a ficha diz; por exemplo, o Dreadnought) | 'Mech |
| Os demais blindados, de aço, compósita ou modular (seção 8.1) | Veículo |
| Aeronaves convencionais, helicópteros, VTOLs | Veículo |
| Navios, casamatas, fortificações, prédios | Veículo; as estruturas seguem as regras de estrutura |
| Infantaria | Regras de infantaria |

A ideia lembra o BAR do cânone, que gradua a blindagem dos veículos de apoio pela capacidade de barrar o dano; a blindagem de 'Mech tem BAR 10 [CÂNONE]. A divisão entre blindagem de 'Mech e de veículo é RETCON: no cânone, 'Mechs e veículos de combate usam a mesma blindagem padrão [CÂNONE].

### 1.3 Alcance realista e linha de visada

**Os alcances**
- As armas padrão têm alcance realista, em metros, com a conversão para hexágonos de 30 m.
- As faixas valem como sempre: curta +0, média +2, longa +4.
- As armas anti-'Mech de cano têm os alcances das armas de 'Mech.
- Mísseis e bombas anti-'Mech têm o alcance do voo, porque o míssil voa o mesmo; o peso a mais está na ogiva [INVENÇÃO quanto a essa leitura].

**O que limita o tiro é a linha de visada.** O narrador fixa a visada de cada mapa pelo terreno:

| Terreno | Visada típica de dia | À noite, sem mira térmica |
|---|---|---|
| Deserto, planície, mar | 4 a 8 km | 100 m |
| Ondulado, campo aberto com sebes | 1,5 a 3 km | 100 m |
| Colinas, vales | 800 m a 2 km | 80 m |
| Floresta | 100 a 300 m | 30 m |
| Cidade | 50 a 400 m, pela rua | 30 m |
| Fumaça, névoa densa | As regras de visibilidade da seção 2.15 de `Regras_de_Combate.md` | — |

- Na escala de solo (30 m e 10 s), um mapa comum mede de 500 m a 1,5 km. Alvos mais longe que o mapa usam a escala naval, de 1 km e 1 minuto (`Regras_de_Combate_Naval.md`, seção 1), até entrarem no mapa de solo.
- **Tempo de voo:** projéteis de canhão chegam no mesmo turno até 4 km. Mísseis guiados, conforme a família.

### 1.4 Peso, torre, calor e tripulação

- **Peso:** o da tabela inclui o reparo, o mecanismo de pontaria e o telêmetro. A torre segue as fichas do catálogo. Munição à parte, por tonelada.
- **Calor:** as armas balísticas, os mísseis e os foguetes não geram calor a controlar. O Arc Cannon traz o próprio resfriamento no peso.
- **Tripulação:**
  - Cada arma pesada pede um atirador.
  - O carregador vem da seção 8.6.
  - As estações remotas e as armas secundárias são operadas pelo comandante ou pelo atirador.

### 1.5 Nomes: designação, fabricante e nome popular [JOGADOR quanto ao critério; INVENÇÃO quanto aos nomes]

Cada arma tem a família em inglês e a designação da Casa que a adotou. Quando o fabricante faz questão, há também o nome dele e um apelido. A designação segue o estilo militar real que a cultura de cada Casa lembra.

| Casa | Canhões e metralhadoras | Mísseis | Artilharia e antiaérea | Exemplo |
|---|---|---|---|---|
| **Federação dos Sóis** | M- e o número (M-118 para um canhão de 115 mm) | Prefixos de função: FGM (anticarro), AIM (ar-ar), AGM (ar-terra) | M- e o número | Tank Gun M-118 |
| **Comunidade de Lyran** | KwK (canhão de carro), PaK (anticarro), MK (canhão automático), MG (metralhadora), e o calibre | LFK (Lenkflugkörper) e o número | PzH (obus), Mrs (morteiro), FlaK, e o calibre | Tank Gun KwK 120/55 |
| **Combine Draconis** | Type e os dois últimos algarismos do ano de adoção (Type 14 = 3014) | Type e o ano, com o sufixo da função | Type e o ano | Tank Gun Type 14 |
| **Confederação Capelana** | Códigos de função à maneira chinesa: ZPT (canhão de carro), QJZ (metralhadora pesada) | HJ (anticarro), PL (ar-ar), KD (ar-terra) | PLZ (obus), PGZ (antiaérea) | Tank Gun ZPT-125 |
| **Liga dos Mundos Livres** | Mod. com calibre e comprimento do cano em calibres (Mod. 120/52) | Nomes gregos | Mod. e o calibre | Tank Gun Mod. 120/52 |

**Fabricantes inventados**, um ou dois por Casa, com nomes que seguem a cultura de cada uma:

| Casa | Fabricantes |
|---|---|
| Federação dos Sóis | Ashcombe Ordnance (canhões e artilharia); Delacroix Armaments (mísseis e armas de aeronave) |
| Comunidade de Lyran | Brandt Waffenwerke (canhões, antiaérea); Kessler Rüstung (armas anti-'Mech, artilharia) |
| Combine Draconis | Kanemitsu Kōgyō (canhões e mísseis); Tōdō Heiki (armas anti-'Mech) |
| Confederação Capelana | Fang Heavy Industries, Fang Zhonggong (canhões, artilharia, antiaérea); Wei Arsenal (mísseis) |
| Liga dos Mundos Livres | Ferrante Armi (canhões); Argyros Systems (mísseis e eletrônica) |

Os modelos de cada Casa estão na seção 14.

**Designação de modelo** [JOGADOR, 19/12/2026]: um modelo de arma pode levar um código com significado, à maneira militar real. O código junta a família, o calibre e a classe, a série, o traço ou a geração. Os primeiros, do Dreadnought DRN-1S:

| Designação | O que diz |
|---|---|
| G 155-H | Giantslayer, 155 mm, classe pesada |
| RG-40S | Rapid Gun, 40 mm, Standard (o modelo de série) |
| LMM-HMK2 | Lineguide Missile médio, Hyper (hipervelocidade), Mark 2 |

- O código é o do modelo de arma do veículo original.
- Uma Casa pode montar outro modelo e criar uma variante.
- Os códigos de família em uso estão na ficha do Dreadnought, seção 17; a do Centrella acrescenta SG (Storm Gun), e a do Sixiang SXG-5L, LG (Light Gun).

---

## 2. Fogo direto

### 2.1 Tank Gun — canhão de tanque, padrão

Inspirado no L7 de 105 mm, no Rheinmetall de 120 mm L/44 e L/55, no 2A46 de 125 mm e no Rheinmetall de 130 mm. Alma lisa, munição de cartucho, carregador humano ou automático (seção 8.6).

| Classe | Calibre | Dano | Alcance (m) | Alcance (hex) | Disparos por tonelada | Peso | Preço | Munição por tonelada |
|---|---|---|---|---|---|---|---|---|
| Leve | 90 a 105 mm | 5 | 1.000 / 2.000 / 3.000 | 33 / 67 / 100 | 20 | 8 t | 50.000 | 2.700 |
| Média | 115 a 125 mm | 10 | 1.200 / 2.500 / 4.000 | 40 / 83 / 133 | 10 | 12 t | 80.000 | 3.600 |
| Pesada | 130 a 140 mm | 20 | 1.500 / 3.000 / 5.000 | 50 / 100 / 167 | 5 | 14 t | 120.000 | 6.000 |

- Referência de massa e dano: AC/5, AC/10 e AC/20 [CÂNONE quanto às armas de referência; RETCON quanto ao paralelo].
- Contra grau de 'Mech: 1, 2 e 5.
- Munições: alto explosivo, munição perfurante, carga oca, explosivo programável (seção 7.1).
- Um calibre fora da faixa é possível quando o desenho entrega os números da classe: o *Baihu* TG 75-LA do Sixiang SXG-5L, de 75 mm, com projétil de hipervelocidade e carregador automático, é uma Tank Gun leve [INVENÇÃO].

### 2.2 Giantslayer Gun — canhão de tanque anti-'Mech

O canhão de alta pressão, de cano longo e reparo reforçado, que as tripulações chamam de matador de gigantes. É a arma que derruba 'Mechs. Dispara munição anti-'Mech (seção 7.2) e também alto explosivo e flecha padrão, que valem como padrão.

| Classe | Calibre | Dano | Alcance (hex) | Alcance (m) | Disparos por tonelada | Peso | Preço | Munição anti-'Mech por tonelada |
|---|---|---|---|---|---|---|---|---|
| Leve | 90 a 105 mm | 5 | 6 / 12 / 18 | 180 / 360 / 540 | 20 | 12 t | 125.000 | 9.000 |
| Média | 115 a 125 mm | 10 | 5 / 10 / 15 | 150 / 300 / 450 | 10 | 18 t | 200.000 | 12.000 |
| Pesada | 130 a 155 mm | 20 | 3 / 6 / 9 | 90 / 180 / 270 | 5 | 21 t | 300.000 | 20.000 |

- Referência: AC/5, AC/10 e AC/20, com 1,5 vez a massa e o mesmo preço [CÂNONE quanto à referência].
- **Perfis:** o rápido e o pesado da seção 2.5 de `Regras_de_Combate.md` valem também aqui, com os mesmos passos de dano, alcance e munição.
- O preço da munição da tabela é o do penetrador pesado. O tandem e a cabeça esmagável custam 1,5 vez a munição do autocanhão de referência (seção 7.2).
- **A escolha da tripulação:** o canhão padrão vê e mata o blindado a 4 km. O anti-'Mech pesa mais, alcança menos e é o único que fere o 'Mech de verdade.

### 2.3 Light Gun, Rapid Gun e Storm Gun — canhões automáticos, padrão

Inspirado no Bushmaster de 25 e 30 mm, no 2A42, no Bofors de 40 mm e no 57 mm russo. Arma de blindados de combate de infantaria, de veículos leves e de antiaérea.

| Classe | Calibre | Tiro a tiro | Rajada | Alcance (m) | Alcance (hex) | Disparos por tonelada | Peso | Preço | Munição por tonelada |
|---|---|---|---|---|---|---|---|---|---|
| Light Gun (leve) | 25 a 30 mm | 2 | 5 projéteis de 1 | 700 / 1.500 / 2.500 | 23 / 50 / 83 | 45 | 6 t | 30.000 | 600 |
| Rapid Gun (média) | 35 a 40 mm | 3 | 4 projéteis de 2 | 1.000 / 2.000 / 3.500 | 33 / 67 / 117 | 30 | 7 t | 40.000 | 1.500 |
| Storm Gun (pesada) | 50 a 57 mm | 5 | 3 projéteis de 3 | 1.200 / 2.500 / 4.000 | 40 / 83 / 133 | 20 | 8 t | 50.000 | 2.700 |

**Nomes** [JOGADOR, 19/12/2026]: cada classe tem o seu nome. Light Gun é só a leve; a média é a Rapid Gun, e a pesada, a Storm Gun. Um calibre fora da faixa é possível quando o desenho entrega os números da classe: a Spatha da Lilith, de 35 mm com cano curto e carga baixa, é uma Light Gun.

**Dois modos** [JOGADOR]:
- **Tiro a tiro:** um disparo, dano fixo, −1 para acertar.
- **Rajada:**
  - Gasta tantos disparos quantos projéteis tem.
  - Sem modificador.
  - Uma rolagem para acertar; se acertar, a tabela de salvas da coluna do número de projéteis diz quantos atingem.

Referência: AC/2 e AC/5 [CÂNONE quanto à referência]. Contra aeronaves, valem as regras da antiaérea (5.1). Munições: alto explosivo, munição perfurante, explosivo programável.

### 2.4 Lineguide Missile — míssil anticarro guiado, padrão

Inspirado no Milan, no Konkurs, no TOW e no Kornet. Dois modos de guiagem, que cada modelo define [JOGADOR]:

| Guiagem | Como funciona | Vulnerável a |
|---|---|---|
| **Fio** | O lançador acompanha o míssil por infravermelho e corrige pelo fio | Proteção ativa de interferência (8.4): +2 para acertar |
| **Feixe laser** | O míssil cavalga o feixe do lançador | Receptor de alerta de laser e fumaça (seção 2.15 de `Regras_de_Combate.md`); imune ao interferidor infravermelho |

| Classe | Inspiração | Dano | Alcance (m) | Alcance (hex) | Mínimo | Lançador | Mísseis por tonelada | Preço |
|---|---|---|---|---|---|---|---|---|
| Leve | Milan, Konkurs | 8 | 700 / 1.400 / 2.000 | 23 / 47 / 67 | 75 m (3 hex) | 0,5 t, 1 pronto | 33 | Lançador 15.000; míssil 3.000 |
| Média | TOW-2, Kornet | 12 | 1.300 / 2.700 / 4.000 | 43 / 90 / 133 | 100 m (3 hex) | 1,5 t, 2 prontos | 25 | 40.000; 6.000 |
| Pesada | Kornet-EM, Khrizantema | 18 | 2.000 / 4.000 / 6.000 | 67 / 133 / 200 | 150 m (5 hex) | 3 t, 4 prontos | 15 | 90.000; 12.000 |

**Regras**
1. **Guiado até o impacto:** modificadores de faixa +0, +1 e +2, no lugar de +0, +2 e +4.
2. **Atirador preso:**
   - O lançador mantém a linha de visada até o impacto e não corre no turno do disparo nem no seguinte, se o voo levar dois turnos.
   - Se a visada cair, o míssil erra: fumaça, a morte do atirador ou a perda do veículo.
3. **Voo:**
   - Até 2 km, chega no mesmo turno.
   - De 2 a 4 km, no turno seguinte.
   - Acima de 4 km, dois turnos depois.
4. **Recarga:**
   - A leve recarrega à mão, sob blindagem, em 1 turno.
   - A média e a pesada recarregam todos os tubos em 2 turnos, com o veículo parado.
5. **Carga oca simples:** a blindagem reativa reduz o dano à metade (8.2). A carga em tandem é anti-'Mech e não existe nesta família [JOGADOR].
6. Contra grau de 'Mech: 2, 3 e 4.

### 2.5 Rocket Tube — lançador de foguetes anticarro, padrão

Inspirado no RPG-7, no RPG-29 e no Panzerfaust 3. É o tubo de bazuca montado no veículo, recarregado por dentro.

| Classe | Calibre | Dano | Alcance (m) | Alcance (hex) | Peso | Foguetes por tonelada | Preço |
|---|---|---|---|---|---|---|---|
| Leve | 85 mm | 6 | 100 / 200 / 350 | 3 / 7 / 12 | 0,25 t | 60 | 3.000; foguete 300 |
| Média | 105 mm | 9 | 150 / 300 / 500 | 5 / 10 / 17 | 0,5 t | 30 | 6.000; foguete 800 |
| Pesada | 120 a 130 mm | 12 | 200 / 400 / 700 | 7 / 13 / 23 | 1 t | 15 | 12.000; foguete 1.500 |

- Não guiado: +1 para acertar.
- Um disparo por turno; recarga dentro do disparo.
- A reativa reduz o dano à metade. A proteção ativa de interceção pode derrubar o foguete (8.3).
- Contra grau de 'Mech: 1, 2 e 3.

### 2.6 ISM Gun (Infantry Support Machine Gun) — metralhadoras e estações remotas, padrão

Inspirada na MG3 e na PKT de 7,62 mm, na M2 e na Kord de 12,7 mm e na KPVT de 14,5 mm.

| Classe | Calibre | Dano | Contra infantaria a descoberto | Alcance (m) | Alcance (hex) | Rajadas por tonelada | Peso | Preço |
|---|---|---|---|---|---|---|---|---|
| ISM Gun 7,62 (leve) | 7,62 mm | 1 | 1D6 | 300 / 600 / 1.000 | 10 / 20 / 33 | 400 | 0,25 t | 1.000 |
| ISM Gun 12,7 (média) | 12,7 mm | 2 | 2D6 | 500 / 1.000 / 1.800 | 17 / 33 / 60 | 200 | 0,5 t | 2.000 |
| ISM Gun 14,5 (pesada) | 14,5 mm | 3 | 3D6 | 600 / 1.200 / 2.000 | 20 / 40 / 67 | 100 | 1 t | 3.000 |

- Nome do jogador, 19/12/2026: ISM Gun, com o calibre no nome.
- A munição custa 600 por tonelada.
- Referência: a metralhadora de 'Mech, com 0,5 t, dano 2 e 2D6 contra infantaria, para a classe média [CÂNONE quanto à referência].
- **Estação remota:**
  - +0,25 t e 25.000.
  - O atirador fica sob blindagem: armas de infantaria não o atingem.
  - Leva a mira térmica estabilizada (seção 9) para aquela arma.

### 2.7 Grenade Gun — lança-granadas automático, padrão

Inspirado no AGS-30, no Mk 19 e no Mk 47 Striker. Arma de área contra infantaria, também em tiro curvo.

| Classe | Calibre | Contra infantaria no hexágono | Contra blindados | Alcance (m) | Alcance (hex) | Salvas por tonelada | Peso | Preço |
|---|---|---|---|---|---|---|---|---|
| Leve | 30 mm | 2D6 | 2 | 500 / 1.100 / 1.700 | 17 / 37 / 57 | 30 | 0,5 t | 10.000 |
| Média | 40 mm | 3D6 | 3 | 600 / 1.400 / 2.200 | 20 / 47 / 73 | 20 | 1 t | 18.000 |
| Pesada | 40 mm programável | 3D6, ignorando a cobertura (trincheira, janela, muro) | 3 | 600 / 1.400 / 2.200 | 20 / 47 / 73 | 20 | 1,5 t | 30.000 |

- A salva ataca o hexágono, com uma rolagem para acertar, e atinge toda a infantaria nele.
- Dispara em tiro curvo por cima de cobertura, com observador, +1.
- A pesada também ataca helicópteros e drones, com −1.
- Mínimo de 50 m.
- Munição: 1.200 por tonelada; a programável, 2.400.
- Na Federação, a média é a M-40, da Ashcombe Ordnance; a ISM Gun de 12,7 mm é a M-102 Hammerhand, da Federated Industries [INVENÇÃO quanto à M-40].

### 2.8 Assault Gun — canhão de baixa pressão, padrão

Inspirado no 2A28 Grom de 73 mm, no 2A70 de 100 mm e no canhão-morteiro 2A80 de 120 mm. Explosivo pesado a média distância, para apoiar a infantaria e derrubar prédios.

| Classe | Calibre | Dano | Alcance direto (m) | Alcance (hex) | Disparos por tonelada | Peso | Preço | Munição por tonelada |
|---|---|---|---|---|---|---|---|---|
| Leve | 73 mm | 6 | 300 / 800 / 1.300 | 10 / 27 / 43 | 20 | 3 t | 20.000 | 1.500 |
| Média | 100 mm | 9 | 1.000 / 2.500 / 4.000 | 33 / 83 / 133 | 12 | 5 t | 35.000 | 2.000 |
| Pesada | 120 mm, canhão-morteiro | 12 | 700 / 1.500 / 2.500 | 23 / 50 / 83 | 8 | 7 t | 60.000 | 3.000 |

- O alto explosivo faz 1,5 vez o dano contra estruturas.
- Munições: alto explosivo, carga oca, explosivo programável; sem munição perfurante.
- **A pesada dispara também como morteiro de 120 mm:** até 8,8 km, ou 13 km com propulsão adicional; 10 no hexágono e 4 nos vizinhos.
- Contra grau de 'Mech: 1, 2 e 3.

### 2.9 Recoilless Rifle — canhão sem recuo pesado, padrão

Inspirado no SPG-9 de 73 mm, no Carl Gustaf de 84 mm e no M40 de 106 mm. Leve e barato, para jipes, caminhões e blindados leves.

| Classe | Calibre | Dano | Alcance (m) | Alcance (hex) | Disparos por tonelada | Peso | Preço |
|---|---|---|---|---|---|---|---|
| Leve | 73 mm | 6 | 300 / 800 / 1.300 | 10 / 27 / 43 | 20 | 0,5 t | 4.000 |
| Média | 84 a 90 mm | 8 | 300 / 700 / 1.200 | 10 / 23 / 40 | 18 | 0,75 t | 6.000 |
| Pesada | 106 mm | 10 | 400 / 1.100 / 2.000 | 13 / 37 / 67 | 12 | 1,2 t | 9.000 |

- **Sopro traseiro:**
  - Montagem aberta: o atirador fica exposto às armas de infantaria enquanto dispara e recarrega.
  - A nuvem do disparo denuncia a posição: quem disparou deixa de ser alvo não localizado.
- Recarga: 1 turno.
- Munições: alto explosivo e carga oca. A munição custa 1.500 por tonelada.

### 2.10 Flame Projector e Thermobaric Launcher — lança-chamas e termobárico, padrão

**Flame Projector**, o lança-chamas de veículo:

| Classe | Dano | Contra infantaria no hexágono | Alcance (m) | Alcance (hex) | Jatos por tonelada | Peso | Preço |
|---|---|---|---|---|---|---|---|
| Leve | 2 | 3D6 | 30 / 60 / 90 | 1 / 2 / 3 | 20 | 0,5 t | 7.500 |
| Média | 3 | 4D6 | 40 / 80 / 120 | 1 / 3 / 4 | 15 | 1 t | 12.000 |
| Pesada | 4 | 5D6 | 50 / 100 / 150 | 2 / 3 / 5 | 10 | 2 t | 20.000 |

- O fogo fica no hexágono por 2 turnos (a leve) ou 3 (a média e a pesada), com 3 de dano por turno em quem estiver nele, dobrado contra infantaria. Queima vegetação e prédios leves.
- Contra 'Mechs, um quarto do dano e +2 de calor; +3 com a pesada.
- Combustível: 800 por tonelada.

**Thermobaric Launcher**, o lançador termobárico de curto alcance, inspirado no RPO-A Shmel montado em grupo:

| Classe | Contra infantaria no hexágono | Contra blindados | Contra estruturas | Alcance (m) | Alcance (hex) | Lançador | Recarga | Preço |
|---|---|---|---|---|---|---|---|---|
| Leve | 4D6 | 6 | 12 | 200 / 600 / 1.000 | 7 / 20 / 33 | 0,5 t, 4 tubos | 4 foguetes = 0,25 t | 15.000; foguete 1.000 |
| Média | 5D6 | 8 | 18 | 300 / 1.000 / 1.700 | 10 / 33 / 57 | 1,5 t, 8 tubos | 8 = 0,5 t | 35.000; 1.500 |
| Pesada | 6D6 | 12 | 30 | 1.000 / 2.000 / 3.000 | 33 / 67 / 100 | 3 t, 2 foguetes de 220 mm | 2 = 0,5 t | 60.000; 6.000 |

- A onda de pressão ignora a cobertura de prédio fechado, casamata e caverna contra a infantaria lá dentro.
- Não guiado: +1.
- Contra grau de 'Mech: um quarto.

### 2.11 Vehicle Gauss — canhão Gauss vehicular, anti-'Mech, lostech [JOGADOR]

O Rifle Gauss é arma do cânone e fica com os 'Mechs. O Gauss vehicular é uma adaptação dele para veículos, montada com peças recuperadas da Liga Estelar, e por isso é lostech. O Gauss foi introduzido em 2590 pela Hegemonia Terrana e saiu de uso na Esfera Interna nas guerras de sucessão [CÂNONE]. Nenhuma fábrica de 3026 o produz; cada canhão é montado à mão por uma oficina que tenha as bobinas.

| Classe | Dano | Alcance (hex) | Alcance (m) | Mínimo | Disparos por tonelada | Peso | Preço | Munição por tonelada |
|---|---|---|---|---|---|---|---|---|
| Pesada | 15 | 7 / 15 / 22 | 210 / 450 / 660 | 2 hex | 8 | 22,5 t | 300.000, quando há quem venda | 20.000 |

- **Referência:** o Rifle Gauss de 'Mech, com 15 de dano, alcance mínimo de 2, alcances de 7, 15 e 22, 8 disparos por tonelada, 300.000 C-bills e munição a 20.000 [CÂNONE]. Pesa 1,5 vez os 15 t do Gauss de 'Mech [RETCON].
- **Dano:** cheio contra qualquer alvo; a munição é o projétil ferroso do Gauss, sem tipos.
- **Explosão:** o canhão destruído explode, como o Gauss do cânone, com 20 de dano no local [CÂNONE quanto a explodir; ESTIMATIVA quanto ao número].
- **Disponibilidade:** peças, bobinas e munição são raras em toda a Esfera Interna.
- **Primeiro modelo:** o VG 90-H do Dreadnought Mark III, com projétil de 90 mm e classe pesada [INVENÇÃO quanto ao calibre].

### 2.12 Close Mortar — morteiros curtos de flanco, padrão [JOGADOR quanto à arma; ESTIMATIVA quanto aos números]

Tubos curtos presos ao lado do casco, contra infantaria em rua estreita. O modelo da Federação é o *Hedgehog*, no Montgomery.

| Banco | Contra infantaria | Contra blindados | Onde | Descargas | Peso | Preço |
|---|---|---|---|---|---|---|
| 10 tubos de 60 mm | 3D6, ignorando esquina, muro baixo, vala e saco de areia; não ignora teto | 1 | Os dois hexágonos encostados naquele flanco, de 15 a 60 m | 1 por banco | 0,2 t, carregado | 5.000; recarga, 3.000 e 10 minutos, por fora |

- Contra infantaria que ataca de perto, dispara antes dela.
- Infantaria amiga nos dois hexágonos leva o dano se não tirar 7 ou mais em 2D6.

---

## 3. Arc Cannon — canhão de partículas anti-'Mech, só em veículos de fusão [JOGADOR]

O único canhão de energia dos veículos. Tem o princípio do PPC, mas outro nome, outro desenho e um cano de descarga que solta um arco azul visível a quilômetros. Só um motor de fusão alimenta o canhão; um tanque a combustão não tem energia para ele.

| Classe | Dano | Alcance (hex) | Alcance (m) | Mínimo | Peso | Preço |
|---|---|---|---|---|---|---|
| Leve | 5 | 6 / 12 / 18 | 180 / 360 / 540 | 3 hex | 4,5 t | 150.000 |
| Média | 10 | 6 / 12 / 18 | 180 / 360 / 540 | 3 hex | 10,5 t | 200.000 |
| Pesada | 15 | 6 / 12 / 18 | 180 / 360 / 540 | 3 hex | 15 t | 250.000 |

- **Referência:**
  - A classe média segue o PPC: 10 de dano, 7 t, 200.000, alcances 6/12/18, mínimo 3 [CÂNONE].
  - A leve e a pesada seguem os números do PPC leve e do pesado, que no cânone só aparecem depois de 3026, como referência de dano e de alcance [RETCON].
- Anti-'Mech: dano cheio contra qualquer alvo. O peso inclui o resfriamento.
- Os caças aeroespaciais também são de fusão. Eles ficam fora do Arc Cannon até o jogador decidir.

---

## 4. Fogo indireto

### 4.1 Field Howitzer — obus autopropulsado, padrão

Inspirado no 2S1 e no LG1 de 105 mm, no PzH 2000, no Archer, no Caesar e no M109 de 155 mm, e no M110 e no 2S7 de 203 mm.

| Classe | Calibre | No hexágono / vizinhos | Alcance | Com propulsão adicional | Disparos por tonelada | Peso da peça | Preço | Munição por tonelada |
|---|---|---|---|---|---|---|---|---|
| Leve | 105 mm | 10 / 5 | 11 km | 15 km | 30 | 6 t | 40.000 | 1.800 |
| Média | 152 a 155 mm | 15 / 8 | 30 km | 40 km | 20 | 12 t | 90.000 | 3.000 |
| Pesada | 203 mm | 20 / 10 | 30 km | 45 km | 10 | 20 t | 120.000 | 3.600 |

- Referência de massa e dano: Thumper e Sniper [CÂNONE quanto à referência].
- Contra grau de 'Mech: um quarto [JOGADOR].
- As peças do cânone (Thumper, Sniper, Long Tom) ficam com os 'Mechs.
- A artilharia de veículo usa estas três classes. O calibre de cada obus do repositório define a classe, como na seção 2.6 de `Regras_de_Combate.md`: de 105 a 130 mm, leve; de 150 a 175 mm, média; de 200 a 210 mm, pesada.
- Cadência:
  - A leve dispara 2 vezes por turno.
  - A média e a pesada disparam 1 vez.
  - O carregador semiautomático da seção 2.15 dá a rajada de três.
- Os equipamentos de artilharia da seção 2.15 continuam: computador balístico, pás, rádio de bateria e radar de contrabateria.
- Um modelo pode entregar os números de outra classe quando o desenho justifica: o *Jericho* FH 155-H do Hellbringer HBG-80, de 155 mm, com câmara longa e carga modular pesada, é uma Field Howitzer pesada [INVENÇÃO].

### 4.2 Field Mortar — morteiro pesado em veículo, padrão

Inspirado no L16 e no 2B14 de 81 mm, no AMOS, no NEMO, no Cardom e no 2S12 de 120 mm, e no M-160 de 160 mm.

| Classe | Calibre | No hexágono / vizinhos | Alcance | Mínimo | Cadência | Disparos por tonelada | Peso | Preço | Munição por tonelada |
|---|---|---|---|---|---|---|---|---|---|
| Leve | 81 mm | 6 / 2 | 5,6 km | 80 m | 3 por turno | 60 | 1 t | 10.000 | 900 |
| Médio | 120 mm | 10 / 4 | 8 km (13 com propulsão adicional) | 200 m | 2 por turno; 4 com o morteiro duplo de carga automática | 30 | 3 t; o duplo, 5 t | 30.000; o duplo, 70.000 | 1.500 |
| Pesado | 160 mm | 15 / 6 | 9,6 km | 750 m | 1 por turno | 15 | 6 t | 60.000 | 2.400 |

Contra grau de 'Mech, um quarto. Dispara de dentro do veículo, por escotilha no teto, sem expor a guarnição.

### 4.3 Munições de artilharia e de morteiro

| Munição | Efeito | Preço |
|---|---|---|
| **Alto explosivo** | O dano da tabela | Base |
| **Propulsão adicional** | O alcance da coluna "com propulsão adicional"; dano −20%, arredondado para baixo | ×1,5 |
| **Guiada a laser** (inspirada no Krasnopol e no Copperhead) | Exige um designador laser sobre o alvo: observador, drone ou aeronave (seção 11). Ataca a unidade, não o hexágono, com rolagem de fogo direto e −1; sem desvio. Dano só no alvo | ×6 |
| **Guiada inercial** | Ataca o hexágono com −1; se errar, desvia 1 hexágono, no lugar do desvio comum. Onde houver constelação de navegação, −2 e sem desvio | ×4 |
| **Submunição** | Dano à metade no hexágono e nos seis vizinhos; dobrado contra infantaria a descoberto; contra blindados, ataca o teto: +1 na rolagem de crítico. Deixa no hexágono do alvo um campo de densidade 1 de submunições não detonadas, que vale como minas antipessoal (12.1) | ×2 |
| **Fragmentação** (a do cânone, seção 2.6 de `Regras_de_Combate.md`) | O dano dos vizinhos no hexágono do alvo e em cada um dos seis vizinhos; contra infantaria a descoberto, dobrado [INVENÇÃO quanto ao efeito] | Base |
| **Flechette** (a do cânone) | Contra infantaria a descoberto, dano dobrado no hexágono e nos vizinhos; contra blindados e estruturas, um quarto [INVENÇÃO quanto ao efeito] | Base |
| **Fumaça** (a do cânone) | O hexágono do alvo e os seis vizinhos ficam com fumaça por 6 turnos: +2 para acertar através dela [INVENÇÃO quanto ao efeito] | Base |
| **Iluminação** (a do cânone) | Num raio de 15 hexágonos (450 m) em volta do ponto de queda, anula o +2 de escuridão por 6 turnos, para os dois lados [INVENÇÃO quanto ao efeito] | Base |
| **Minas dispersáveis** | Seis disparos de 155 mm, ou doze de 105 mm, fazem um campo de densidade 1 num hexágono (12.1) | ×3 |

**Guiagem em 3026** [JOGADOR]:
- Laser e inercial.
- Satélite só onde houver constelação de navegação:
  - mundos de indústria e riqueza altas (`Planetas_e_Qualidade_de_Vida_3026.md`);
  - ou uma nave em órbita que tenha lançado satélites próprios.

### 4.4 Pedido de fogo e apoio aéreo

| Ligação | Tempo até os primeiros tiros |
|---|---|
| Observador na rede de batalha (seção 9) | 2 turnos |
| Observador por rádio | 3 turnos |
| Telefone de campanha ou mensageiro | 6 turnos ou mais |
| Radar de contrabateria passando a posição | Turno seguinte (seção 2.15) |
| Apoio aéreo em patrulha sobre a área | 2 turnos |
| Apoio aéreo em alerta no solo | 60 turnos (10 minutos) |

### 4.5 Barrage Rocket — lançador múltiplo de foguetes, padrão [JOGADOR, 23/12/2026]

Inspirado no LAR-160 e no M270.

| Classe | Foguete | Carga | Grupo por hexágono | No hexágono / vizinhos | Alcance | Lançador, vazio | Foguete | Preço |
|---|---|---|---|---|---|---|---|---|
| Média | 160 mm, 110 kg | 64 | 4 | 30 / 15 | 4 a 45 km | 4,8 t, com escudos | 1.200 | 320.000 |
| Pesada, só naval | 240 mm, 0,4 t | 24 | 2 | 40 / 20 | 8 a 80 km | 12 t | 6.000 | 900.000 |

- Sem guiagem: +1 para acertar; se errar, desvia 1D6 hexágonos, mais 2 acima de 30 km.
- A média atira 4 grupos por turno, ou 8 com +1. Esvazia, e recarrega em 10 minutos com carro próprio.
- Contra grau de 'Mech: um quarto, salvo o foguete anti-'Mech, raro.
- Os modelos são os da Federação: M-160 e Mk 240 *Congreve*, da Ashcombe. Foguetes, escudos e regras completas em `Armas/Congreve_e_Hale.md`. A classe leve e os modelos das outras Casas ficam [a definir]; o Nebelwerfer, o Huoshen e o Grad do catálogo serão convertidos para esta família.

---

## 5. Defesa aérea

### 5.1 Flak Gun — canhão antiaéreo autopropulsado, padrão

Inspirado no ZU-23, no Gepard de 35 mm, no Skynex e no Bofors Trinity de 40 mm. Inclui o radar de busca e tiro.

| Classe | Calibre | Rajada contra alvos em voo | Alcance contra o ar | Teto | Contra o solo | Disparos por tonelada | Peso | Preço |
|---|---|---|---|---|---|---|---|---|
| Leve | 23 a 25 mm | 6 projéteis de 1 | 2.500 m (83 hex) | 1.500 m | Como a Light Gun | 40 | 3 t | 30.000 |
| Média | 30 a 35 mm, dupla | 5 projéteis de 2 | 4.000 m (133 hex) | 3.000 m | Como a Rapid Gun | 25 | 8 t | 120.000 |
| Pesada | 40 a 57 mm | 3 projéteis de 4 | 8.000 m (até 8 hex navais) | 5.000 m | Como a Storm Gun | 15 | 12 t | 180.000 |

- Radar de tiro: −1 para acertar alvos em voo.
- A munição programável dá mais −1.
- Contra caças aeroespaciais e naves, um quarto.
- A munição custa 1.200 por tonelada; a programável, 2.400.

### 5.2 Flak-Missile System — sistema de canhão e míssil, padrão

Inspirado no Tunguska e no Pantsir. Canhões e mísseis no mesmo veículo, com radar e mira térmica.

| Classe | Canhões | Mísseis prontos | Alcance do míssil | Teto | Dano por míssil | Peso | Preço |
|---|---|---|---|---|---|---|---|
| Leve | 2 de 30 mm (Flak Gun média) | 4 | 8 km | 3.500 m | 8 | 12 t | 400.000 |
| Média | 2 de 30 mm | 12 | 20 km | 15.000 m | 12 | 18 t | 700.000 |
| Pesada | 2 de 57 mm (Flak Gun pesada) | 8 | 30 km | 18.000 m | 16 | 24 t | 1.000.000 |

- Mísseis guiados por comando de rádio, com radar ou ótica: imunes a sinalizadores.
- O interferidor de radar e guiagem pesa contra eles (seção 10).
- Espoleta de proximidade: +1 de dano por acerto.
- Recarga: mísseis a 25.000, 50.000 e 70.000; 4 mísseis por tonelada.
- Contra grau de 'Mech, um quarto.

### 5.3 Os mísseis superfície-ar da seção 2.14

Os três níveis da seção 2.14 de `Regras_de_Combate.md` (portátil, curto e longo alcance) entram nesta família como estão, com os modelos de cada Casa [JOGADOR]. Como são armas padrão, fazem um quarto do dano contra caças aeroespaciais e naves.

Uma bateria de longo alcance que acerta uma DropShip em descida faz 5 por míssil, não 20. É o desenho do jogador: derrubar uma nave pede armas combinadas, com os mísseis antinave das aeronaves (6.7), os canhões anti-'Mech e as armas de nave.

### 5.4 Antidrone

| Sistema | Peso | Efeito | Preço |
|---|---|---|---|
| **Radar antidrone** | 0,25 t | Detecta drones pequenos a 5 km. Sem ele, um drone é alvo não localizado (+2) | 15.000 |
| **Interferidor antidrone** | 0,5 t | Raio de 2 km: cada drone no raio perde o enlace com 6 ou mais em 2D6 e volta para casa ou pousa. Drones dentro da bolha de um Guardian são imunes | 20.000 |
| **Rajada programável** | Munição | A Light Gun, a Rapid Gun, a Storm Gun e a Flak Gun com explosivo programável: −2 contra drones | Munição ×2 |

### 5.5 O nível médio [JOGADOR, 23/12/2026]

Entre o curto alcance, de 10 km, e o longo, de 40, a Federação tem o ***Parapet***, disparado do lançador modular *Hale*: 14 de dano, 25 km, teto de 18.000 m, 0,35 t, 30.000 C-bills. O mesmo lançador aceita mísseis antinavio, de ataque ao solo e anti-'Mech: `Armas/Congreve_e_Hale.md`, seção 5. Os das outras Casas ficam [a definir].

---

## 6. Armas de aeronave

### 6.1 Regras gerais

- **Quem leva:** caças atmosféricos, bombardeiros, helicópteros, VTOLs, caças aeroespaciais e caças de transporte (seção 2.12 de `Regras_de_Combate.md`).
- **Grau:** as armas padrão fazem um quarto contra grau de 'Mech. Isso inclui os caças aeroespaciais e as naves.
  - Os mísseis ar-ar padrão servem contra aeronaves convencionais, helicópteros, VTOLs e mísseis.
  - Contra caças aeroespaciais, quem mata é o Tankbuster (6.3).
- **Vácuo e atmosfera** [JOGADOR]:
  - Os canhões, os mísseis ar-ar, os antinave e os antirradiação funcionam nos dois ambientes.
  - No vácuo, os alcances caem (6.12).
  - Bombas, foguetes e mísseis ar-terra só servem contra alvos no solo, salvo o Heavy Attack Missile contra naves (6.6).
- **Carga externa:** a regra da seção 2.8 de `Regras_de_Combate.md` continua. A cada 5 pontos ocupados, −1 de empuxo seguro; qualquer carga externa anula a blindagem furtiva.
- **Contramedidas da seção 2.7 continuam:** sinalizadores térmicos e manobra evasiva.
- **Escala:**
  - Combate aéreo além de 2 km: na escala naval (1 km e 1 minuto).
  - Combate aproximado e ataques ao solo: na escala de solo.
- **Substituição** [JOGADOR]: esta família substitui os lançadores /AIR (2.7), as armas ar-terra (2.8) e as munições aéreas (2.11). Os nomes de fabricante que couberam passaram aos modelos novos (seção 14); os outros ficam livres.

### 6.2 Aircraft Cannon e Gun Pod — canhão de aeronave, padrão

Inspirado no M61 e no M197 de 20 mm, no BK-27 de 27 mm e no GSh-30 e no M230 de 30 mm.

| Classe | Calibre | Tiro a tiro | Rajada | Alcance (m) | Alcance (hex) | Disparos por tonelada | Peso | Preço |
|---|---|---|---|---|---|---|---|---|
| De helicóptero | 30 mm, de baixa pressão | 3 | 4 projéteis de 2 | 400 / 900 / 1.500 | 13 / 30 / 50 | 143 | 0,5 t | 45.000 |
| Leve | 20 mm, rotativo | 2 | 6 projéteis de 1 | 300 / 800 / 1.500 | 10 / 27 / 50 | 60 | 3 t | 30.000 |
| Média | 25 a 27 mm, revólver | 3 | 5 projéteis de 2 | 400 / 1.000 / 1.800 | 13 / 33 / 60 | 40 | 4 t | 40.000 |
| Pesada | 30 mm | 4 | 4 projéteis de 3 | 500 / 1.200 / 2.000 | 17 / 40 / 67 | 30 | 5 t | 50.000 |

- Dois modos, como a Light Gun.
- **Classe de helicóptero** [JOGADOR, 22/12/2026]: torre sob o nariz de helicópteros e VTOLs, com a munição num carregador interno. O cartucho curto tem pouco recuo, e por isso a arma é leve. Modelo da Federação: M-680E1, da Delacroix (`Veiculos/Hunter_HNT-1D.md`, seção 11.1).
- **Gun Pod:** qualquer canhão leve ou médio num casulo externo; +0,25 t e 2 pontos de carga.
- Munição: 900 por tonelada.

### 6.3 Tankbuster Cannon — canhão rotativo pesado anti-'Mech

Inspirado no GAU-8 do A-10: um canhão enorme, em volta do qual se constrói a aeronave.

| Classe | Calibre | Tiro a tiro | Rajada | Alcance (hex) | Alcance (m) | Disparos por tonelada | Peso | Preço |
|---|---|---|---|---|---|---|---|---|
| Leve | 30 mm | 5 | 5 projéteis de 2 | 6 / 12 / 18 | 180 / 360 / 540 | 20 | 12 t | 125.000 |
| Média | 30 mm, sete canos | 10 | 5 projéteis de 4 | 5 / 10 / 15 | 150 / 300 / 450 | 10 | 18 t | 200.000 |
| Pesada | 37 a 40 mm | 20 | 5 projéteis de 8 | 3 / 6 / 9 | 90 / 180 / 270 | 5 | 21 t | 300.000 |

- Referência: AC/5, AC/10 e AC/20, com 1,5 vez a massa [CÂNONE quanto à referência].
- Munição anti-'Mech: penetrador pesado (7.2). A munição custa como a da Giantslayer.
- No combate entre caças aeroespaciais, é a arma que decide.

### 6.4 Air-to-Air Missile — míssil ar-ar, padrão

Inspirado no AIM-9, no AIM-120, no Meteor e no R-37. A guiagem é do modelo (seção 14).

| Classe | Papel | Guiagem típica | Dano por míssil | Alcance na atmosfera | No vácuo | Peso | Pontos de carga | Preço |
|---|---|---|---|---|---|---|---|---|
| Leve | Curto alcance | Infravermelho | 6 | 300 m a 18 km | Faixa curta | 0,1 t | 1 | 15.000 |
| Média | Médio alcance | Radar ativo ou semiativo | 8 | 2 a 80 km | Faixa média | 0,15 t | 1 | 40.000 |
| Pesada | Longo alcance | Radar ativo, estatorreator | 10 | 5 a 160 km | Faixa longa | 0,5 t | 1 | 80.000 |

- Espoleta de proximidade: +1 de dano por acerto.
- −1 para acertar alvos em voo, pelo rastreamento feito para alvos rápidos.
- Contra caças aeroespaciais, um quarto: 1, 2 e 2, com a espoleta.

### 6.5 Ground Attack Missile — míssil ar-terra, padrão

Inspirado no Hellfire, no Brimstone, no Maverick e no Kh-29.

| Classe | Guiagem | Dano | Alcance | Peso | Pontos de carga | Preço |
|---|---|---|---|---|---|---|
| Leve | Laser semiativo ou radar milimétrico, por modelo | 10 num só local | 500 m a 8 km | 0,05 t; trilho de 4: 0,25 t | 1 por trilho | 20.000 |
| Média | TV ou infravermelho de imagem, dispare e esqueça | 14 | 1 a 20 km | 0,3 t | 1 | 35.000 |
| Pesada | Laser semiativo ou TV | 20 | 2 a 20 km | 0,7 t | 1 | 50.000 |

- Ataca unidades e construções no solo ou na água, com linha de visada ou designação.
- O laser semiativo exige um designador: a própria aeronave, outra aeronave, um drone ou um observador.
- Contra grau de 'Mech, um quarto. A reativa reduz o dano à metade.
- **Exceção** [JOGADOR, 22/12/2026]: o AGM-163 Bodkin, da Federação, tem carga dupla e ignora a reativa, mas continua em um quarto contra grau de 'Mech.

### 6.6 Heavy Attack Missile — míssil ar-terra pesado, anti-'Mech

A carga dupla pesada, feita para a blindagem de 'Mech.

| Classe | Dano cheio | Alcance | Guiagem | Peso | Pontos de carga | Preço |
|---|---|---|---|---|---|---|
| Leve | 10 | 500 m a 6 km | Laser semiativo | 0,15 t | 1 | 40.000 |
| Média | 15 | 1 a 8 km | Laser semiativo ou infravermelho de imagem | 0,5 t | 1 | 65.000 |
| Pesada | 20 | 1 a 10 km | Infravermelho de imagem | 1 t | 2 | 90.000 |

- Ignora a blindagem reativa; +1 na rolagem de crítico.
- No vácuo, ataca naves, com o alcance da faixa média.

### 6.7 Antiship Missile — míssil antinave, anti-'Mech

O míssil antinavio de aeronave de `Regras_de_Combate_Naval.md`, seção 4, passa a ser a classe média desta família, com os mesmos números.

| Classe | Inspiração | Dano cheio | Alcance | Voo | Peso | Pontos de carga | Preço |
|---|---|---|---|---|---|---|---|
| Leve | Kh-35 | 15 num só local | 30 km | Rasante, 15 hex por turno | 0,6 t | 1 | 45.000 |
| Média | Harpoon, Kh-31 | 20 num só local | 40 km | 15 hex por turno | 1 t | 2 | 60.000 |
| Pesada | Kh-22 | 30 num só local | 150 km | Supersônico, 30 hex por turno | 2 t | 3 | 150.000 |

- Contra navios, acima da linha d'água (`Regras_de_Combate_Naval.md`), e contra DropShips e naves auxiliares, na atmosfera ou no vácuo.
- Radar ativo terminal.
- No vácuo, faixa longa.

### 6.8 Bombas

| Família | Classe | Guiagem | Dano | Peso | Pontos de carga | Para acertar | Preço |
|---|---|---|---|---|---|---|---|
| **Iron Bomb**, queda livre (inspirada nas Mk 82, 83 e 84) | Leve | Nenhuma | 4 no hexágono | 0,25 t | 1 | +2 | 600 |
| | Média | Nenhuma | 6 | 0,5 t | 1 | +2 | 1.000 |
| | Pesada | Nenhuma | 10 [CÂNONE] | 1 t [CÂNONE] | 1 [CÂNONE] | +2 | 2.000 |
| **Guided Bomb** (inspirada na SDB e nas GBU-12 e GBU-16) | Leve, planadora | Inercial | 6 num só alvo | 0,13 t; 4 por ponto | 1 | +1; planeia 40 km se lançada do alto | 8.000 |
| | Média | Laser semiativo | 8 | 0,25 t | 1 | 0 | 12.000 |
| | Pesada | Laser semiativo | 12 no hexágono, 4 nos vizinhos | 1 t | 1 | 0 | 25.000 |
| **Cluster Bomb**, a antiga Swarm (2.8) | — | Nenhuma | 5 em cada unidade do hexágono, 2 nos vizinhos; dobra contra infantaria a descoberto | 1 t | 1 | 0 | 4.000 |
| **Penetrator Bomb**, anti-'Mech (inspirada na GBU-28) | Leve | Laser semiativo | 15 cheio; 25 contra casamatas e estruturas | 0,5 t | 1 | 0 | 30.000 |
| | Média | Laser semiativo | 18; 30 | 1 t | 1 | 0 | 45.000 |
| | Pesada | Laser semiativo | 20; 40 | 2 t | 2 | 0 | 70.000 |

- A Iron Bomb que erra cai a 1D6 hexágonos, como na seção 2.8. A guiada inercial erra por 1 hexágono. A guiada a laser que perde o designador vira bomba comum.
- As bombas padrão fazem um quarto contra grau de 'Mech.

### 6.9 Rocket Pod — casulo de foguetes não guiados, padrão

Inspirado no Hydra de 70 mm, no S-8 de 80 mm e no S-13 de 122 mm.

| Classe | Foguetes | Dano | Alcance (m) | Alcance (hex) | Peso carregado | Pontos de carga | Preço |
|---|---|---|---|---|---|---|---|
| Leve | 7 de 70 mm | Salva de 7 de 1 | 500 / 2.500 / 5.000 | 17 / 83 / 167 | 0,25 t | 1 | 6.000 |
| Leve, Quiver | 16 de 80 mm | Salva de 16 de 1, pela coluna de 15; três zonas de 8, 4 e 4 tubos, com foguetes diferentes (`Veiculos/Hunter_HNT-1D.md`, seção 11.3) | 500 / 2.500 / 5.000 | 17 / 83 / 167 | 0,35 t | 1 | 12.000 |
| Média | 19 de 70 mm | Salva de 19 de 1, pela coluna de 20 | 500 / 2.500 / 5.000 | 17 / 83 / 167 | 0,6 t | 1 | 14.000 |
| Pesada | 5 de 122 mm | Salva de 5 de 3 | 600 / 3.000 / 6.000 | 20 / 100 / 200 | 0,5 t | 1 | 10.000 |

- Uma salva por casulo; +1 para acertar.
- Recarga no solo: um terço do preço do casulo.
- A referência é o lançador de foguetes, que agora é arma de 'Mech (seção 2.4 de `Regras_de_Combate.md`).

### 6.10 Antiradiation Missile — míssil antirradiação, padrão

Inspirado no HARM. Só ataca radares ligados: antiaéreos, postos de comando, naves, navios. Leva −2 para acertar contra eles.

| Classe | Dano | Alcance | Peso | Pontos de carga | Preço |
|---|---|---|---|---|---|
| Leve | 8 | 40 km | 0,2 t | 1 | 25.000 |
| Média | 10 | 100 km | 0,36 t | 1 | 45.000 |
| Pesada | 14 | 150 km | 0,7 t | 1 | 70.000 |

O radar que desliga a tempo faz o míssil errar com 8 ou mais em 2D6, se o míssil não tiver memória de posição (modelo).

### 6.11 Cruise Missile — míssil de cruzeiro aéreo, padrão

Inspirado no Storm Shadow e no JASSM.

| Classe | Contra estruturas e casamatas | Contra unidades | Alcance | Peso | Pontos de carga | Preço |
|---|---|---|---|---|---|---|
| Leve | 20 | 7 | 200 km | 0,5 t | 1 | 120.000 |
| Média | 30 | 10 | 300 km | 1 t | 2 | 200.000 |
| Pesada | 40 | 13 | 500 km | 1,5 t | 3 | 300.000 |

Guiagem inercial e câmera terminal; onde houver constelação de navegação, −1.

### 6.12 As faixas no espaço [ESTIMATIVA]

No vácuo, a família nova usa estas faixas do mapa espacial (`Regras_de_Combate_Espacial.md`, seção 1). Elas substituem, para a família nova, a conversão pelo alcance longo da seção 1.1 daquele documento:

| Arma | Faixa no vácuo |
|---|---|
| Canhões (padrão e Tankbuster), foguetes | Curta |
| Air-to-Air Missile leve | Curta |
| Air-to-Air Missile médio; Heavy Attack Missile | Média |
| Air-to-Air Missile pesado; Antiship Missile; Antiradiation Missile | Longa |

---

## 7. Munições de canhão

### 7.1 Munições padrão [JOGADOR quanto aos tipos]

| Munição | Efeito | Famílias | Preço |
|---|---|---|---|
| **Alto explosivo** | O dano da tabela | Todas as de cano | Base |
| **Munição perfurante**, de flecha (inspirada no APFSDS) [nome do JOGADOR] | Contra blindados, +2 na rolagem de crítico; contra infantaria e estruturas, metade; a reativa tira 2 de dano | Tank Gun, Giantslayer Gun, Light, Rapid e Storm Gun, canhões de aeronave | ×1,5 |
| **Carga oca** (inspirada no HEAT) | +1 na rolagem de crítico; contra estruturas e casamatas, ×1,5; a reativa reduz à metade | Tank Gun, Assault Gun, Recoilless Rifle | ×1,2 |
| **Traçante** [JOGADOR] | À noite ou na escuridão, os aliados com visada do rastro levam −1 contra o alvo que o veículo atacou com traçante naquele turno; dano da tabela | Light, Rapid e Storm Gun, ISM Gun, canhões de aeronave, Flak Gun | ×1,5 |
| **Explosivo programável** (inspirado no DM11 e no AHEAD) | Contra infantaria em trincheira, janela ou atrás de muro, ignora a cobertura; contra helicópteros, VTOLs e drones, −1 para acertar; contra blindados, metade | Tank Gun, Light, Rapid e Storm Gun, Assault Gun, Flak Gun, Grenade Gun pesada | ×2 |

### 7.2 Munições anti-'Mech: só nas armas anti-'Mech [JOGADOR]

| Munição | Efeito | Preço |
|---|---|---|
| **Penetrador pesado** | Dano cheio contra grau de 'Mech; +2 na rolagem de crítico contra 'Mechs | ×2 da munição do autocanhão de referência |
| **Carga oca em tandem** | Dano cheio; ignora a reativa; +1 na rolagem de crítico | ×1,5 |
| **Cabeça esmagável** (inspirada no HESH) | Dano cheio −20%, arredondado para baixo; rola a tabela de crítico mesmo sem chegar à estrutura interna, com 10 ou mais em 2D6 | ×1,5 |

Contra blindados de grau de veículo, as três fazem o dano da tabela.

---

## 8. Proteção dos blindados

### 8.1 As blindagens [JOGADOR quanto aos três tipos; ESTIMATIVA quanto aos números]

| Blindagem | Pontos por tonelada | Grau | Preço por tonelada | Reparo |
|---|---|---|---|---|
| **Aço laminado** | 12 | Veículo | 2.000 | Qualquer oficina solda |
| **Compósita** | 16 | Veículo | 5.000 | Placas de fábrica, do estoque |
| **Modular** | 16 | Veículo | 6.000 | Troca de módulo no campo: uma face em 1 hora, com guindaste |
| **Blindagem de 'Mech** | 16 | 'Mech | 10.000 | Placas de fábrica; só nos veículos de fusão de ponta |

- Os 16 pontos por tonelada são o padrão do repositório, por exemplo a Thara: 100 t, 1.600 pontos.
- Os 10.000 C-bills por tonelada da blindagem de 'Mech vêm de fonte secundária.
- Os outros números são do roleplay.

### 8.2 Blindagem reativa explosiva

Inspirada na Kontakt-5 e na Relikt. Blocos que estouram no impacto.

- **Peso por face** (frente, cada flanco, traseira, torre): 1 t em veículos de até 40 t; 2 t até 70 t; 3 t acima.
- **Efeito:**
  - Cada face tem 6 blocos.
  - Cada acerto de carga oca, míssil ou foguete padrão naquela face gasta um bloco e faz metade do dano.
  - A munição perfurante perde 2.
  - Tandem e armas anti-'Mech: nenhum efeito.
- **Perigo:** infantaria amiga no mesmo hexágono leva 2 de dano por bloco que estoura.
- **Preço:** 20.000 por face; repor um bloco custa 2.000 e leva 10 minutos.

### 8.3 Proteção ativa de interceção

Inspirada no Trophy e na Arena. Radar e lançadores que derrubam mísseis e foguetes antes do impacto.

- 1 t; 360°.
- Por turno, engaja até 2 mísseis ou foguetes que vêm contra o veículo: cada um é destruído com 7 ou mais em 2D6.
- 10 interceções por carga; recarga em 2 minutos, fora de combate.
- Não age contra projéteis de canhão.
- Infantaria no mesmo hexágono leva 1D6 por interceção.
- 150.000; recarga, 5.000.

### 8.4 Proteção ativa de interferência

Inspirada na Shtora.

- 0,5 t.
- Alerta de laser, interferidor infravermelho e fumaça automática.
- Contra mísseis guiados por fio: +2 para acertar.
- Contra feixe laser e designação laser (bombas, mísseis e granadas guiados a laser): a fumaça sai sozinha, antes do disparo, uma vez por turno: +2.
- Inclui o receptor de alerta de laser da seção 2.15.
- 60.000.

### 8.5 Paiol [JOGADOR]

O CASE do cânone existe desde 2476, está extinto desde 2840 e volta em 3036 [CÂNONE]. Os blindados de 3026 resolvem o problema com desenho do século XXI:

| Desenho | Peso | Crítico de munição |
|---|---|---|
| **Paiol isolado com painéis de alívio** | +0,5 t; 15.000 | A explosão sai pelo teto: perde-se o paiol e a munição, e a tripulação vive; o veículo fica sem aquela arma até o reparo |
| **Carrossel no casco** | Sem peso extra | A munição restante explode: o veículo é destruído e a tripulação morre, como na regra canônica |

### 8.6 Carregador [JOGADOR]

| Carregador | Tripulação | Cadência |
|---|---|---|
| **Automático** | Um a menos | Fixa: 1 disparo por turno |
| **Humano** | Mais um | Descansado e ileso: 1 disparo por turno e, a cada 3 turnos, um disparo a mais. Cansado (depois de 30 disparos sem pausa) ou ferido: 1 a cada 2 turnos |

### 8.7 Blindagem reativa não explosiva [JOGADOR quanto a existir; ESTIMATIVA quanto aos números]

Inspirada nas placas de camadas que não explodem, como as do Puma e do Merkava. Nasceu do pedido do jogador por uma proteção que não ponha em risco a infantaria que luta ao lado do veículo, a partir da Lilith LTH-2.

- **Peso por face:** 0,5 t em veículos de até 40 t; 1 t até 70 t; 1,5 t acima. É a metade da reativa explosiva.
- **Efeito na face coberta:**
  - Carga oca, míssil e foguete padrão perdem 3 de dano por acerto, com mínimo de 1.
  - A munição perfurante perde 1.
  - Tandem e armas anti-'Mech: nenhum efeito.
- **Não se gasta e não fere ninguém:** a infantaria pode andar colada ao casco. Uma placa destruída se repõe como blindagem modular.
- **Preço:** 15.000 por face.

---

## 9. Sensores e controle de tiro [JOGADOR quanto aos sistemas; ESTIMATIVA quanto aos números]

| Sistema | Peso | Efeito | Preço |
|---|---|---|---|
| **Mira térmica estabilizada** | 0 t | A da seção 2.15 de `Regras_de_Combate.md` e mais o estabilizador: o modificador de movimento de quem dispara cai 1 (mínimo 0). Não é computador de mira, que só existe em 3062 [CÂNONE] | 30.000 |
| **Caçador-matador** | 0 t; exige a mira térmica estabilizada | O comandante tem mira própria. O veículo não leva o +1 de alvo secundário e tem −1 contra o alvo que o comandante marcou no turno anterior | 45.000 |
| **Radar de contrabateria** | 1 t | O da seção 2.15 | 250.000 |
| **Rede de batalha** | 0 t | O alvo visto por um membro deixa de ser não localizado para todos; a artilharia e os morteiros da rede disparam no turno seguinte sem observador próprio; o tempo de pedido de fogo cai a 2 turnos (4.4). Cai com o interferidor de comunicações e dentro da bolha de um Guardian inimigo | 20.000 por veículo; 60.000 o posto de comando |

---

## 10. Guerra eletrônica [JOGADOR quanto aos sistemas; ESTIMATIVA quanto aos números]

| Sistema | Peso | Efeito | Preço |
|---|---|---|---|
| **Interferidor de comunicações** | 1 t | Raio de 5 km. A cada turno, com 7 ou mais em 2D6, rádio e enlace inimigos no raio caem: a rede de batalha, o pedido de fogo por rádio, o enlace dos drones. Telefone de campanha e cabo continuam. Ligado, denuncia o veículo à goniometria | 80.000 |
| **Interferidor de radar e guiagem** | 1,5 t | Raio de 3 km. Armas guiadas por radar contra unidades no raio levam +2: mísseis antiaéreos, ar-ar de radar, radar de tiro da antiaérea. Não afeta fio, feixe laser, infravermelho nem inercial | 120.000 |
| **Goniometria** | 0,5 t | Localiza emissores (rádio, radar, interferidor) a até 30 km. Dois veículos que cruzam as marcações dão a posição com 100 m de erro: a artilharia dispara contra ela, com +1, sem observador | 50.000 |
| **Interferidor de alta potência** (*Hourvari*, no Mammoth) [JOGADOR quanto a existir, 23/12/2026] | 5 t; exige reator de fusão | Num arco de 120°: comunicações a 15 km, com 7 ou mais; radar e guiagem a 8 km, +2. Goniometria a 60 km | 1.900.000 |
| **Comunicação sob interferência** (*Relais*, no Mammoth) [JOGADOR quanto à função, 23/12/2026] | 4 t; exige reator de fusão | Rádio com grito: a até 15 km, o rádio amigo só cai com 10 ou mais, ou 11 com salto de frequência. Laser, micro-ondas, fibra e drone preso por cabo, imunes ao interferidor. Regras em `Veiculos/Mammoth_MTH-1D.md`, seção 7 | 1.600.000 |
| **Iscas e emissores falsos** | 0,5 t por conjunto de 3 | Infláveis com assinatura térmica e emissor de rádio e radar. Para sensores, drones, radar e goniometria, são veículos. Um observador a menos de 1 km as distingue com 8 ou mais em 2D6 por turno de observação | 15.000 o conjunto |

**O Guardian.** A contramedida Guardian do cânone foi reforçada para ficar muito acima de tudo isso (`Regras_de_Combate.md`, seção 2.16) [JOGADOR]:
- Anula a guiagem moderna.
- Protege da interferência.
- Esconde quem está na bolha da rede e dos drones.
- A bolha tem 600 m.

---

## 11. Drones [JOGADOR]

**A proibição** [JOGADOR; RETCON sobre o CÂNONE]
- Os drones de ataque foram proibidos pelas Convenções de Ares.
- Muitas vezes eram considerados armas de sofrimento excessivo.
- Os acidentes contra civis justificaram o banimento do drone como arma direta.
- Um drone só pode observar, ajustar o tiro e designar alvos.

**O que diz o cânone**
- As Convenções foram assinadas em 13 de junho de 2412, em New Olympia, no planeta Ares [CÂNONE].
- Proíbem armas nucleares, químicas e biológicas e regulam o bombardeio orbital e o combate em cidades [CÂNONE].
- O texto canônico consultado não fala de drones. A cláusula dos drones é do roleplay.

**Por que a proibição vale em 3026**
- Os Senhores Sucessores renegaram as Convenções no começo da Primeira Guerra de Sucessão [CÂNONE].
- Elas continuam vistas como o guia da guerra civilizada [CÂNONE].
- A proibição do drone armado sobreviveu como costume [INVENÇÃO], como a convenção informal de não atacar JumpShips (`Regras_de_Combate.md`, seção 8).
- Quem usa drone armado:
  - quebra o contrato;
  - leva sanção do Conselho de Revisão Mercenária;
  - vira alvo de represália sem quartel (`Politica_Leis_e_Nobreza_3026.md`).

| Drone | Peso | Efeito | Preço |
|---|---|---|---|
| **Drone leve de reconhecimento** | 0 t | O da seção 2.15: 30 a 40 minutos, enlace de 5 km | 15.000 |
| **Drone com compartimento** | 1 t | O da seção 2.15: 2 horas, enlace de 15 km | 60.000 |
| **Drone designador** | Como o com compartimento | Leva designador laser: guia granadas, bombas e mísseis guiados a laser contra o alvo que vê | 75.000 |
| **Drone de asa fixa, de longo alcance** (inspirado no ScanEagle e no Orlan-10) | Lançador de catapulta, 2 t, com 2 drones | 6 horas de voo, enlace de 50 km; observador da artilharia de longo alcance; recolhido por rede ou gancho | 150.000 o conjunto |

Todos caem com qualquer acerto. Perdem o enlace com o interferidor antidrone e o de comunicações, e não passam a posição de quem está na bolha de um Guardian.

---

## 12. Engenharia de combate [JOGADOR quanto aos sistemas; ESTIMATIVA quanto aos números]

### 12.1 Minas terrestres

Estas regras ampliam as minas terrestres de `Regras_de_Combate_Naval.md`, seção 5.

| Mina | Detona | Dano | Peso | Preço |
|---|---|---|---|---|
| **Antitanque de pressão** (inspirada na TM-62) | Veículo ou 'Mech que entra no hexágono | 10 | 10 kg | 300 |
| **Antitanque de influência**, de ataque ao fundo | Pelo campo magnético | 12; +2 na rolagem de crítico; ignora a reativa | 15 kg | 800 |
| **Antipessoal** | Infantaria | 5 | 1 kg | 50 |
| **Dispersável** (inspirada no FASCAM e no Volcano) | Como a de pressão ou a antipessoal; autodestrói em 4 horas, 24 horas ou 15 dias, à escolha | 8 antitanque; 4 antipessoal | — | O dobro |

**O campo minado**
- A densidade vai de 1 a 3.
- Cada turno em que uma unidade entra no hexágono ou se move nele, rola 2D6. Uma mina detona contra ela com:
  - 10 ou mais na densidade 1;
  - 8 ou mais na densidade 2;
  - 7 ou mais na densidade 3, que é a regra antiga de 7 ou mais.
- As minas são armas padrão: contra 'Mechs, um quarto.

**Lançamento**
- **Engenheiros a pé:** um pelotão lança um hexágono de densidade 1 em 2 horas.
- **Lançador de minas veicular:**
  - 3 t, 960 minas;
  - um hexágono de densidade 1 por turno de movimento;
  - 120.000; recarga de 960 minas por 40.000.
- **Artilharia:** 4.3.
- **Aeronaves:** como bombas, um hexágono de densidade 1 por ponto de carga.

### 12.2 Desminagem

| Sistema | Peso | Efeito | Preço |
|---|---|---|---|
| **Kit de desminagem frontal** (rolos) | 5 t | O da seção 2.15 | 40.000 |
| **Arado de minas** | 3 t | Empurra as minas para os lados, sem detonar: abre uma trilha segura no hexágono por onde passa, a até 15 km/h; não serve contra minas de influência, que detonam com 7 ou mais | 30.000 |
| **Carga linear explosiva** (inspirada no MICLIC) | Reboque de 1,5 t, 2 cargas | Abre uma trilha de 3 hexágonos em linha, com densidade zero, num disparo; 1 turno | 20.000; carga, 6.000 |
| **Engenheiros com detectores** | — | Limpam um hexágono em 30 minutos, a pé | — |

### 12.3 Pontes

| Sistema | Vão | Carga | Lançamento | Recolhimento | Preço |
|---|---|---|---|---|---|
| **Módulo lança-pontes leve** (o da seção 2.15) | 20 m | 70 t | 24 turnos (4 minutos) | 48 turnos | Conforme a ficha |
| **Lança-pontes pesado** (inspirado no Leguan) | 26 m, em duas seções | 100 t: atravessa 'Mechs de assalto | 30 turnos (5 minutos) | 60 turnos | Módulo de 12 t, 350.000 |
| **Ponte flutuante em caminhões** | 7 m por caminhão-módulo | 100 t | 15 caminhões fecham 100 m de rio em 1 hora | 1 hora | 40.000 por caminhão-módulo |

### 12.4 Obras de campo

| Obra | Com o quê | Tempo | Efeito |
|---|---|---|---|
| **Posição de casco abaixo** | Lâmina de engenharia (2.15) ou escavadeira blindada | 10 minutos | +1 para ser acertado; os acertos de movimento não contam; vale a manobra de casco abaixo (13.2) |
| **Trincheira para um pelotão** | Escavadeira blindada; engenheiros a pé, em 4 horas | 1 hora | Infantaria nela: cobertura, +2 para ser acertada; só o explosivo programável, o termobárico e a artilharia de submunição a ignoram |
| **Vala antitanque** | Escavadeira blindada | 1 hora por hexágono de comprimento | Veículos de rodas e de lagartas não cruzam sem ponte ou aterro; 'Mechs cruzam pagando 2 PM a mais |
| **Berma** | Escavadeira blindada | 20 minutos por hexágono | Cobertura parcial: +1 para ser acertado |

**Escavadeira blindada** (inspirada na D9 blindada): é um veículo do catálogo e terá ficha. O módulo de engenharia pesa 6 t, com lâmina, escarificador e guincho de 30 t, e custa 180.000.

### 12.5 Veículos de recuperação e de manutenção de 'Mechs [JOGADOR quanto a existirem]

**Veículo de recuperação de 'Mech**
- Chassi pesado de lagartas, de 60 a 80 t; tripulação de 4.
- **Módulo de recuperação** (15 t, 450.000):
  - guindaste de 35 t;
  - guincho de 120 t, ou 360 t com polias;
  - lâmina estabilizadora;
  - plataforma de reboque para 'Mech caído de até 100 t, a 15 km/h fora de estrada.
- Tira um 'Mech caído do campo em 20 minutos: 10 para engatar e o resto do reboque até a cobertura.
- Com o guindaste, tira e repõe braços, armas, giroscópio e o motor de um 'Mech de até 50 t.

**Transportador de 'Mech**
- Cavalo mecânico e carreta rebaixada; tripulação de 2.
- Leva um 'Mech de até 100 t deitado, a 50 km/h em estrada.
- Carrega em 30 minutos, com o veículo de recuperação, ou em 1 hora, com o guincho próprio.
- 250.000 a carreta e o cavalo.

**Oficina de campanha de 'Mech**
- Veículo-oficina de 40 t, de rodas ou de lagartas; equipe de 6 técnicos.
- Guindaste de 20 t; solda; ferramentas; 4 t de placas e peças comuns.
- **Pórtico de 'Mech** desmontável (3 t; monta em 1 hora): deixa trocar atuador, motor e giroscópio no campo.
- 300.000 o veículo; 120.000 o pórtico.
- **Efeito na tabela de reparo** (`Regras_de_Combate.md`, seção 7):
  - Com a oficina, "blindagem perdida numa seção" e "atuador ou membro" se fazem no campo, nos mesmos prazos; sem ela, só na base.
  - Giroscópio e motor, no campo, só com o pórtico.
  - Uma equipe troca até 2 t de placas por dia.

---

## 13. Doutrina

### 13.1 Armas combinadas [JOGADOR]

> Na AFFS, a mistura é permanente a partir da companhia (com 'Mechs) e da divisão (sem 'Mechs): `Doutrina_da_AFFS.md` [JOGADOR, 23/12/2026]. O texto abaixo é o padrão geral das outras Casas.

**O grupo de combate**
- Cada batalhão de 'Mechs recebe companhias anexas:
  - blindados;
  - infantaria mecanizada;
  - artilharia;
  - apoio aéreo dedicado.
- Quando há 'Mechs, eles são o centro da formação e lutam junto com as forças anexas.

**Os 'Mechs são escassos**
- Há muito mais formações de infantaria, de blindados e de artilharia sem 'Mechs do que unidades com 'Mechs.

**Grupo de combate típico de um batalhão de 'Mechs** [ESTIMATIVA]:

| Elemento | Composição |
|---|---|
| Batalhão de 'Mechs | 3 companhias, 36 'Mechs, mais o comando |
| Companhia de blindados anexa | 12 a 16 blindados, com pelo menos um pelotão de anti-'Mech |
| Companhia de infantaria mecanizada | 100 a 130 soldados em 12 a 16 blindados de combate de infantaria |
| Bateria de artilharia | 4 a 6 obuses, ou 6 a 8 morteiros pesados, com radar de contrabateria |
| Apoio aéreo dedicado | Um voo de 2 a 4 caças, ou de 4 helicópteros de ataque, à disposição do grupo, em patrulha ou em alerta no solo (4.4) |
| Antiaérea | Um pelotão de 2 a 4 veículos (Flak Gun ou Flak-Missile System) |
| Engenharia e recuperação | Uma seção de engenheiros, uma escavadeira blindada, um veículo de recuperação de 'Mech e uma oficina de campanha |

**Proporção** [ESTIMATIVA]: para cada regimento com 'Mechs, uma Casa tem de três a cinco brigadas ou regimentos sem 'Mechs: blindados, mecanizados, de infantaria, de artilharia.

### 13.2 Manobras de doutrina [JOGADOR: variam de Casa para Casa, de doutrina para doutrina e de modelo para modelo]

São quatro manobras com efeito de regra. Para usar uma delas, valem duas condições:
- **O modelo precisa permitir** (tabela abaixo; a ficha do veículo confirma).
- **A doutrina define quem faz sem esforço.**
  - Quem treinou a manobra pela doutrina da sua Casa ou unidade faz sem rolar.
  - Quem não treinou rola 2D6 a cada turno em que tenta: 8 ou mais para tripulação comum, 7 para veterana, 6 para elite. Se falhar, a manobra não acontece, e o veículo age normalmente.

| Manobra | O modelo precisa de | Efeito |
|---|---|---|
| **Casco abaixo** | Torre, ou canhão de casamata com depressão suficiente, e uma crista ou posição cavada | Só a torre fica exposta: todo acerto vai para a torre (veículo sem torre: para a frente); +1 para ser acertado |
| **Vigilância** | Mira térmica estabilizada | O veículo parado que não disparou guarda o tiro e dispara contra o primeiro inimigo que se mostrar no movimento dele, antes que termine, com +1 (sem o +1, se a manobra for de doutrina) |
| **Disparar e sair** | Obus ou morteiro com computador balístico (2.15) | A peça dispara e se move até metade dos PM no mesmo turno; a contrabateria contra ela leva +2 |
| **Supressão** | Arma de cadência: ISM Gun, Light, Rapid ou Storm Gun, Grenade Gun, Flak Gun, artilharia ou morteiro | A arma dispara no hexágono, sem rolar e sem dano. No turno seguinte, quem está nele leva +1 em todos os ataques; a infantaria, +2, e não avança |

**As doutrinas de cada Casa** [INVENÇÃO sobre o caráter CÂNONE de cada exército]:

| Casa | Doutrina | Manobras de doutrina | Traço |
|---|---|---|---|
| **Federação dos Sóis** | Armas combinadas e manobra | Vigilância, disparar e sair, supressão | Rede de batalha comum nos regimentos de linha |
| **Comunidade de Lyran** | Massa de fogo e blindagem pesada | Casco abaixo, supressão | Blindados pesados e artilharia em quantidade |
| **Combine Draconis** | Ataque, infiltração e emboscada | Vigilância | Ataques noturnos; tripulações relutam em recuar |
| **Confederação Capelana** | Defesa em profundidade e engano | Casco abaixo, disparar e sair | Iscas, emissores falsos e posições preparadas |
| **Liga dos Mundos Livres** | Doutrina de cada província | Duas, escolhidas por província; por padrão, casco abaixo e disparar e sair | Equipamento variado |
| **Mercenários e Periferia** | A da unidade | As da ficha da unidade | — |

### 13.3 Transportes da infantaria mecanizada [JOGADOR]

| Tipo | Leva | Armas típicas | Papel |
|---|---|---|---|
| **Blindado de combate de infantaria** (inspirado no Bradley, no BMP e no Puma) | Um esquadrão de 7 [CÂNONE quanto ao esquadrão]; na AFFS, de 6 [JOGADOR] | Light, Rapid ou Storm Gun e Lineguide Missile | Leva a tropa, a desembarca e luta ao lado dela |
| **Blindado de transporte de pessoal** (inspirado no M113, no Stryker e no BTR) | 10 a 12: um esquadrão e uma equipe de armas | ISM Gun, às vezes numa estação remota | Leva a tropa até a linha e recua. O da AFFS é o Slim, de 12 lugares (`Veiculos/Slim_SLM-36D.md`) [JOGADOR] |

**Embarque e desembarque**
- Leva 1 turno.
- O veículo que desembarca não corre naquele turno.
- Se o veículo for destruído com a tropa dentro, cada soldado rola 2D6 e sai ileso com 7 ou mais.

### 13.4 Logística

- **Combustível dos blindados:** `Combustivel_e_Propulsao_3026.md`, seção 10. A autonomia é realista: de 400 a 500 km de estrada, metade fora dela, e reabastecimento todo dia em operação [JOGADOR].
- **Munição:** as tabelas dão o preço por tonelada. Um blindado de linha gasta, num dia de combate, de metade a toda a munição que leva [ESTIMATIVA].

---

## 14. Modelos por Casa [JOGADOR quanto ao critério; INVENÇÃO quanto aos nomes e aos traços]

Cada traço altera pouco os números da família. As classes que a tabela não mostra seguem a mesma designação com o calibre delas. Todos se vendem em toda a Esfera Interna, mais caros fora da Casa de origem.

### 14.1 Tank Gun

| Casa | Designação (média) | Fabricante | Nome | Traço |
|---|---|---|---|---|
| Federação dos Sóis | M-118, 115 mm L/55 | Ashcombe Ordnance | Longarm | Cano longo: +10% de alcance; 9 disparos por tonelada. O M-118A1, do Churchill, tem freio de boca e pesa 11 t |
| Comunidade de Lyran | KwK 120/55 | Brandt Waffenwerke | — | O padrão de referência da Esfera; munição 10% mais barata |
| Combine Draconis | Type 14, 120 mm | Kanemitsu Kōgyō | Hayate | Carregador automático de fábrica: tripulação de 3 |
| Confederação Capelana | ZPT-125 | Fang Heavy Industries | — | Carrossel no casco (8.5) e carregador automático; 11 t |
| Liga dos Mundos Livres | Mod. 120/52 | Ferrante Armi | Lancia | Mira térmica estabilizada embutida, sem custo |

### 14.2 Giantslayer Gun

| Casa | Designação (média) | Fabricante | Nome | Traço |
|---|---|---|---|---|
| Federação dos Sóis | M-122, 120 mm | Ashcombe Ordnance | Dragonbane | Perfil rápido de fábrica (2.5) |
| Comunidade de Lyran | PaK 125 | Kessler Rüstung | Riesentöter | Perfil pesado de fábrica (2.5) |
| Combine Draconis | Type 20, 120 mm | Tōdō Heiki | Onikiri | Cabeça esmagável como munição de dotação, ao preço do penetrador |
| Confederação Capelana | ZPT-125A | Fang Heavy Industries | Tulong | 17 t; carrossel no casco |
| Liga dos Mundos Livres | Mod. 120/58 | Ferrante Armi | Gigantomachos | Carga oca em tandem como munição de dotação, com +1 disparo por tonelada |

### 14.3 Light Gun

| Casa | Designação (leve) | Fabricante | Traço |
|---|---|---|---|
| Federação dos Sóis | M-230, 30 mm | Ashcombe Ordnance | Alimentação dupla: troca de munição sem perder turno |
| Federação dos Sóis (rotativo) | M-30R, 30 mm | Ashcombe Ordnance | 1.200 tiros por minuto: rajada longa de 10 projéteis de 1; não faz tiro a tiro; 6,5 t, 45.000 (`Veiculos/Montgomery_MTG-1D.md`, seção 6.2) |
| Federação dos Sóis (reparo duplo) | M-30RT, dois M-30R | Ashcombe Ordnance | 20 projéteis de 1, em duas rolagens de 10, ou um alvo para cada cano; 11,5 t, 140.000 (`Veiculos/Mammoth_MTH-1D.md`, seção 9.4) |
| Comunidade de Lyran | MK 30-2 | Brandt Waffenwerke | Explosivo programável de dotação |
| Combine Draconis | Type 09, 30 mm | Kanemitsu Kōgyō | Rajada de 6 projéteis de 1 |
| Confederação Capelana | ZPT-30, de 2 canos | Fang Heavy Industries | Rajada de 6 projéteis de 1; −1 disparo por tonelada |
| Liga dos Mundos Livres | Mod. 35/90 | Ferrante Armi | 35 mm como Light Gun: alcance da Rapid Gun, peso da Light Gun, 40 disparos por tonelada |

### 14.4 Lineguide Missile

| Casa | Designação (média) | Fabricante | Nome | Guiagem e traço |
|---|---|---|---|---|
| Federação dos Sóis | FGM-71 | Delacroix Armaments | Lancer | Fio; lançador duplo de 1,5 t |
| Federação dos Sóis (leve) | FGM-93 | Corbeau Systems | Affût | Feixe laser; lançamento suave, dispara de dentro de prédios; míssil a 3.600 |
| Federação dos Sóis (pesada) | FGM-102 | Corbeau Systems | Hallali | Feixe laser; dano 20 |
| Federação dos Sóis (leve) | DV-M3 | Du Val's Division | Arbalétrier | Fio; 20% mais barato; com 2 nos dados da jogada para acertar, o fio parte e o míssil erra |
| Comunidade de Lyran | LFK 3 | Kessler Rüstung | Spieß | Fio; ogiva de 13 |
| Combine Draconis | Type 16 FGM | Kanemitsu Kōgyō | Hachi | Feixe laser; voo mais rápido: até 3 km no mesmo turno |
| Confederação Capelana | HJ-9 | Wei Arsenal | Hongjian | Feixe laser; metade do preço do míssil; +1 para acertar |
| Liga dos Mundos Livres | — | Argyros Systems | Akontio | Fio com câmera térmica; ignora a fumaça comum |

### 14.5 Field Howitzer

| Casa | Designação (média) | Fabricante | Traço |
|---|---|---|---|
| Federação dos Sóis | M-155 L/52 | Ashcombe Ordnance | Carregador semiautomático (2.15) de série |
| Federação dos Sóis (pesada, rebocada) | M-203, 203 mm | Ashcombe Ordnance | Só rebocada; calha automática; ×1,5 contra estruturas; ficha em `Veiculos/M-203_Last_Argument.md` |
| Comunidade de Lyran | PzH 155/52 | Kessler Rüstung | Alcance de 32 km; 40 com propulsão adicional |
| Combine Draconis | Type 05, 155 mm | Kanemitsu Kōgyō | Peça leve de 11 t |
| Confederação Capelana | PLZ-155 | Fang Heavy Industries | Metade do preço da munição guiada inercial |
| Liga dos Mundos Livres | Mod. 155/39 | Ferrante Armi | Cano curto: 26 km; 10 t |

### 14.6 Flak Gun e Flak-Missile System

| Casa | Flak Gun (média) | Flak-Missile System (média) | Traço |
|---|---|---|---|
| Federação dos Sóis | M-35 duplo, Ashcombe | M-9 Bulwark, Delacroix | Radar com alcance de 5 km para o canhão |
| Comunidade de Lyran | FlaK 35 Zwilling, Brandt | LFK Schirm, Kessler | Munição programável de dotação |
| Combine Draconis | Type 11, 35 mm, Kanemitsu | Type 22 Tsurugi, Kanemitsu | Mira térmica de busca: sem radar ligado até o disparo |
| Confederação Capelana | PGZ-30, Fang | PGZ-30M Tianzhao, Wei | Mais 4 mísseis prontos no sistema |
| Liga dos Mundos Livres | Mod. 40/70, Ferrante | Aspis, Argyros | Flak Gun pesada no lugar da média, com 10 t |

### 14.7 Mísseis de aeronave

| Casa | Air-to-Air leve | Air-to-Air médio | Air-to-Air pesado | Ground Attack | Heavy Attack (anti-'Mech) | Antirradiação | Antinave |
|---|---|---|---|---|---|---|---|
| Federação dos Sóis | Gadfly: infravermelho de cauda; +1 para acertar se no arco frontal do alvo | Highreach: radar semiativo | Farcaster: radar ativo | Lookdown (médio): TV; AGM-163 Bodkin (leve): laser ou radar milimétrico, carga dupla | — | — | Gimlet (leve): perfurante, +1 no crítico |
| Comunidade de Lyran | Rundblick: infravermelho de todos os aspectos | Fernblick: radar ativo | Fernspeer: estatorreator, +20 km | Nachtjäger (médio): infravermelho, ignora escuro e fumaça | — | — | — |
| Combine Draconis | Kitsunebi: infravermelho de imagem; sinalizadores só +1 | Mimizuku: infravermelho de imagem passivo | — | Tobi (leve): laser semiativo | Kabutowari (médio): tandem; infravermelho de imagem | — | Kiri (médio): dispara e esquece |
| Confederação Capelana | Shiliu: fragmentação; +2 de dano contra aeronaves | Lianhuan: haste contínua; +1 de dano | — | Shenjian (leve): radar milimétrico, dispara e esquece | — | Tingfeng (leve) | — |
| Liga dos Mundos Livres | Smeriglio: radar ativo curto; imune a sinalizadores | Astore: comando por rádio, imune a sinalizadores | — | Martello (pesado): contra estruturas, ×1,5 | — | Segugio (médio): memória de posição | — |

Os nomes antigos sem uso ficam livres para modelos futuros: Funkenflug, Scintilla e Xunlei.

### 14.8 Tankbuster Cannon

| Casa | Designação (média) | Fabricante | Nome | Traço |
|---|---|---|---|---|
| Federação dos Sóis | M-61A, 30 mm | Delacroix Armaments | Thunderhand | Rajada de 6 projéteis de 4 com 15 disparos por tonelada |
| Comunidade de Lyran | MK 30-7 | Kessler Rüstung | Hammerschlag | 17 t |
| Combine Draconis | Type 18, 30 mm | Tōdō Heiki | Kanabō | Cabeça esmagável de dotação |
| Confederação Capelana | — | — | — | Compra dos outros |
| Liga dos Mundos Livres | Mod. 30/7 | Ferrante Armi | Martellone | Pode ser montado em casulo externo de 4 pontos |

### 14.9 Arc Cannon

| Casa | Designação (média) | Fabricante | Nome | Traço |
|---|---|---|---|---|
| Federação dos Sóis | M-10E | Delacroix Armaments | Stormcall | Mínimo de 2 hexágonos |
| Comunidade de Lyran | Blitzkanone 10 | Kessler Rüstung | Blitzschlag | 10 t |
| Combine Draconis | Type 19E | Tōdō Heiki | Raijin | O arco atordoa a eletrônica: −1 para o alvo atacar no turno seguinte |
| Confederação Capelana | — | Fang Heavy Industries | Leigong | 175.000 |
| Liga dos Mundos Livres | — | Argyros Systems | Keraunos | Alcance longo de 20 hexágonos |

---

## 15. A conversão do catálogo, numa etapa seguinte [JOGADOR]

O jogador decidiu a ordem: primeiro este documento, depois as perguntas da infantaria e, por último, a conversão do catálogo e das fichas. O método para quando chegar a hora:

1. **Peso por peso.** Cada arma do cânone vira a arma nova de papel equivalente, com a mesma massa total de armas e munição. A tonelagem e a blindagem não mudam.
2. **Equivalência de papel:**

| Arma do cânone | Vira, conforme o papel do veículo |
|---|---|
| AC/2, AC/5 | Light Gun ou Storm Gun; Flak Gun nos antiaéreos |
| AC/10, AC/20 | Tank Gun média ou pesada; Giantslayer Gun nos caçadores de 'Mech |
| LRM | Lineguide Missile; nos veículos de artilharia, Field Mortar |
| SRM | Lineguide Missile leve, Rocket Tube ou Thermobaric Launcher |
| Lasers e PPC, em veículo a combustão | Tank Gun ou Lineguide Missile da mesma massa |
| Lasers e PPC, em veículo de fusão de ponta | Arc Cannon |
| Metralhadora | ISM Gun 12,7 |
| Lança-chamas | Flame Projector |
| Thumper, Sniper, Long Tom | Field Howitzer da classe do calibre |
| /AIR, bombas e mísseis ar-terra | As famílias da seção 6 |

3. **Motores de fusão:** ficam só nos veículos caros. A troca de motor de fusão por combustão, nos que deixarem de ser exceção, vai no lote de perguntas da conversão.

---

## 16. Registro

### CÂNONE verificado (19/12/2026)

| Fato | Fonte |
|---|---|
| Guardian ECM: Esfera Interna, extinta em 2845, de volta em 3045 pela Confederação Capelana; 1,5 t; alcance de 6 hexágonos (180 m); 200.000; afeta armas guiadas, Artemis IV, C3 e Narc e interfere nas sondas ativas; não afeta as comunicações amigas | https://cfw.sarna.net/wiki/Guardian_ECM |
| Convenções de Ares: 13 de junho de 2412, New Olympia, Ares; proíbem armas nucleares contra civis e perto de planetas, armas químicas e biológicas, e regulam o bombardeio orbital e o combate em cidades; renegadas no começo da Primeira Guerra de Sucessão; continuam vistas como o guia da guerra civilizada; a página não fala de drones | https://cfw.sarna.net/wiki/Ares_Convention |
| CASE: produção em 2476, extinto em 2840, recuperado em 3036 | https://www.mordel.net/equipment.php?a=ve&id=50 e https://kosgames.com/battletech-weapons-and-heavy-equipment-98/ |
| BAR: a blindagem de 'Mech tem BAR 10; a blindagem comercial, BAR 5 | https://cfw.sarna.net/wiki/BAR |
| No cânone, 'Mechs e veículos de combate usam a mesma blindagem padrão | https://www.sarna.net/wiki/Armor |
| Armas de referência (AC/2, AC/5, AC/10, AC/20, metralhadora, PPC; Thumper e Sniper) | Tabela 2.1 e seção 2.6 de `Regras_de_Combate.md` |

### Fonte secundária

- Blindagem a 10.000 C-bills por tonelada: https://web.mit.edu/jbf/www/btech/repair.html

### RETCON e decisões do jogador (19/12/2026)

- **Graus e alcance:**
  - Armas do cânone só nos 'Mechs.
  - Dois graus de arma nos veículos: padrão e anti-'Mech. Um quarto contra grau de 'Mech.
  - Anti-'Mech com o dano das armas de 'Mech, 50% mais pesada.
  - Munição anti-'Mech só nas anti-'Mech.
  - Alcance realista nas padrão e de 'Mech nas anti-'Mech.
- **Energia:**
  - Nada de energia nos veículos, salvo o canhão de partículas anti-'Mech, só nos de fusão.
  - A maioria dos tanques a combustão.
- **Escopo:**
  - Caças aeroespaciais com a família de aeronave, no vácuo e na atmosfera.
  - 'Mechs sem armas da família nova.
  - Nomes em quatro camadas.
  - Conversão peso por peso; armas baratas.
- **Fogo direto:**
  - Famílias escolhidas: canhão de tanque, canhão automático, míssil anticarro, metralhadoras, lança-granadas, canhão de baixa pressão, sem recuo, lança-chamas e termobárico.
  - Versão anti-'Mech só do canhão de tanque e da energia.
  - Três classes por família.
  - Canhão automático com dois modos.
  - Míssil anticarro por fio ou feixe laser, mais lançadores de foguetes.
- **Fogo indireto:**
  - Obus e morteiro; sem munição vagante. O lançador múltiplo, então excluído, entrou em 23/12/2026.
  - Um quarto contra 'Mechs na artilharia.
  - Alcance realista com munição guiada.
  - Guiagem laser e inercial, satélite onde houver.
- **Antiaérea e aeronaves:**
  - Antiaérea com canhão, sistema canhão e míssil, os SAM de 2.14 e antidrone.
  - Grau de 'Mech: 'Mechs, caças aeroespaciais, naves e veículos de fusão de ponta.
  - Armas de aeronave: canhão, ar-ar, ar-terra, bombas, foguetes, antirradiação, cruzeiro, casulos e fragmentação.
  - Versões anti-'Mech: canhão rotativo pesado, ar-terra pesado, antinave e bomba penetradora.
  - Ar-ar realista na atmosfera e menor no vácuo.
  - As regras aéreas antigas (2.7, 2.8, 2.11) substituídas.
- **Munições e proteção:**
  - Munições padrão: carga oca, munição perfurante e programável.
  - Munições anti-'Mech: penetrador pesado, tandem, cabeça esmagável.
  - Reativa, ativa de interceção e ativa de interferência.
  - Três blindagens.
- **Sensores e guerra eletrônica:**
  - Mira térmica estabilizada, caçador-matador, contrabateria, rede de batalha.
  - Interferidores, goniometria, iscas.
  - Guardian reforçado.
- **Blindado por dentro:** paiol em dois desenhos; carregador nos dois tipos.
- **Drones:**
  - Drones de ataque proibidos pelas Convenções de Ares; só observação e designação.
  - Drones comuns, limitados por interferência.
- **Engenharia:** minas, desminagem, pontes, obras de campo e veículos de recuperação e manutenção de 'Mechs.
- **Doutrina:**
  - Grupos de armas combinadas, com apoio aéreo dedicado.
  - 'Mechs escassos e no centro quando presentes.
  - Manobras variando por Casa, doutrina e modelo.
  - Autonomia realista.
  - Blindado de combate e de transporte de infantaria.
- **Ordem de entrega:** armas, infantaria, conversão.

### ESTIMATIVA

Todos os números das famílias, das munições, da proteção, dos sensores, da guerra eletrônica, da engenharia, dos grupos de combate e das faixas no espaço, salvo os marcados como cânone.

### INVENÇÃO

- O motivo no mundo para as armas próprias dos veículos.
- Os fabricantes e os nomes de modelo.
- A sobrevivência da proibição dos drones como costume depois da renúncia às Convenções.
- As doutrinas de cada Casa.
- A leitura de que mísseis e bombas anti-'Mech guardam o alcance do voo.

### NÃO VERIFICADO

- As regras canônicas de visibilidade e de carga externa.
- A regra canônica de campo minado.
