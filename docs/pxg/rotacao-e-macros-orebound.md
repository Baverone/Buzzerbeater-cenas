# Rotação e macros — team Orebound (Nightmare, Disk 4)

Versão 4, de 2026-12-16: só 2 macros no rato (combo com e sem a skill de 50 s), iguais para todos os Pokémon.
Chamas tu cada Pokémon e carregas logo a seguir no botão do combo.
A rotação vem de 6 minutos de uma live do Mass Roon na hunt Braviary (444 bichos/hora), aplicada ao
team abaixo. O dano não foi testado: as duplas de cada lure afinam-se em jogo (ver "Se a lure não fechar").

> **Em que hunts usar este team.** Quase todo o dano dele é Ground (Krookodile,
> Rhydon TM, Excadrill e parte do Pupitar). Ground não acerta em Flying (na
> Nightmare fica a 0,5×). Por isso:
> - **Serve:** Luxray, Magnezone, Eelektross, Raichu e Manectric, Tynamo e
>   Eelektrik, Elekid, Pyroar, Houndoom, Torkoal, Turtonator, Simisear, Mixed
>   Fire, Magby e Pansear, Litleo, Lycanroc, Rockruff, Cranidos, Rampardos e
>   Sudowoodo, Grimer, Alolan Grimer, Muk e Seviper.
> - **Não serve:** Braviary, Honchkrow, Pidgeot, Rufflet e Farfetch'd. Lá
>   precisas de um team de golpes Rock, como o do Mass Roon na secção 6.

---

## 1. Como o Disk 4 funciona de facto

- **Na bola, o cooldown só desce pelo Disk:** 1 s a cada 3 s. Cá fora desce 1 s por segundo.
- Um golpe de 40 s precisa de cerca de **2 min na bola**. Um de 50 s precisa de cerca de **2,5 min**.
- Por isso:
  - **o lurador fica sempre cá fora**, e só entra na bola durante os bursts;
  - **cada Pokémon de burst sai uma vez por ciclo de 3 lures** (~2,5 min), com o kit todo.

Isto foi confirmado com três Pokémon na live: os números de cooldown só batem certo com esta regra.

---

## 2. O team e a função de cada um

| Slot | Pokémon | Função | Chamar | Botão do rato |
|---|---|---|---|---|
| 1 | Mega Aerodactyl | lura e dá dano (tem o device), sempre fora | Espaço | `1` / `.` / `7` |
| 2 | Shiny Pupitar | burst, sai sozinho com o Aero (lure A) | Ctrl+F2 | `4` |
| 3 | Shiny Krookodile | burst com CC (Sand Tomb: stun) | Ctrl+F3 | `2` |
| 4 | Mega Barbaracle | burst **sem CC**, acaba os bichos | Ctrl+F4 | `5` |
| 5 | Shiny Rhydon (TM) | burst com CC (Epicenter: stun) | Ctrl+F5 | `3` |
| 6 | Mega Excadrill | burst **sem CC** | Ctrl+F6 | `6` |

**Regras do CC:**
- O Barbaracle e o Excadrill não têm controlo. Saem sempre **logo a seguir** a um Pokémon
  com stun, para os bichos estarem presos e não te matarem o boneco.
- O golpe de CC é sempre o **último** do combo, ou o penúltimo, para o stun durar o mais
  possível enquanto o Pokémon seguinte bate.

Chamar outro Pokémon recolhe o que está fora e solta o novo, com uma só tecla. O Espaço traz o Aero de volta.

---

## 3. Ordem dos golpes na barra (igual para todos)

O golpe 1 sai com o F1, o golpe 2 com o F2, e assim por diante até ao F12.

**Regra:**
- **Golpe 1:** buff, se o Pokémon tiver um.
- **A seguir:** golpes de dano em área, primeiro os de 40 s e depois os de 50 s.
- **No fim, no golpe 6 (ou 5):** o CC.
- **Golpe 7 em diante:** alvo único e o resto.

A macro de burst carrega sempre F1 a F6. Quando sobra um lugar nos golpes 1–6, fica lá um golpe de alvo único, que sai no bicho marcado e não estraga nada.

| Pokémon | 1 | 2 | 3 | 4 | 5 | 6 | 7 em diante |
|---|---|---|---|---|---|---|---|
| Mega Aerodactyl ✅ | Ancient Armor *(buff, à mão)* | Falling Rocks | Ancient Power *(slow)* | Giga Impact *(stun)* | Stone Edge (50) *(só na lure A com Elixir: combo com 50)* | Bite | Rock Throw, Rock Slide |
| Shiny Pupitar ✅ | Ancient Power | Sand Tomb | Hyper Beam | Magnitude (50) | Earthquake *(slow)* | Sandstorm *(blind + slow)* | Rock Tomb, Dark Pulse, Rock Slide, Stone Edge |
| Shiny Krookodile ✅ | Dig | Stomping Tantrum | Earthquake (50) | Shadow Rush (50) | Bite | Sand Tomb *(stun)* | Crunch, Sand Attack, Scratch |
| Mega Barbaracle ✅ | Hone Claws *(buff)* | Falling Rocks | Rock Blast | Stone Edge (50) | Rock Throw | Power-Up Punch *(slow, alvo)* | Bubble Beam |
| Shiny Rhydon (TM) ✅ | Earth Power | Fissure | Magnitude (50) | Horn Drill | Earthquake *(slow)* | Epicenter *(stun)* | Horn Burst, Mud Sludge, Horn Attack |
| Mega Excadrill ✅ | Dig | Earthquake | Earth Power | Fissure (50) | Horn Drill | Sandstorm *(blind + slow)* | Iron Head, Sand Attack |

✅ = já arrumado no jogo (confirmado no print do Pupitar e no teu ficheiro de configurações).

Notas:
- **O Aero** começa com Falling Rocks, como o Mass Roon, e acaba no Giga Impact (stun). O **Stone Edge (golpe 5) só sai na lure A com Elixir**: o combo com 50 (botão `7`) carrega-o a seguir ao Giga Impact. Nas outras lures e na do Revive, o Aero usa o combo sem 50 (botão `.`): golpes 1 a 4.
- **O Barbaracle e o Excadrill** não têm stun. Acabam com o que têm de mais parecido (Power-Up Punch com slow, Sandstorm com blind), mas saem sempre depois de um Pokémon com stun.
- **Shadow Rush** (golpe Nightmare do Krookodile) só funciona dentro da Nightmare.
- **Pupitar confirmado no jogo:** tem os 10 golpes da tabela. O Hyper Beam e o Ancient Power são os dois "M6" da wiki.
- **Na janela de golpes do jogo**, a fila de cima são os golpes 1 a 6 e a de baixo os golpes 7 em diante. Arrumado pela tabela, a fila de cima fica com os 6 golpes da macro e a de baixo com os de alvo único.
- **A ordem de origem no jogo é a da wiki**, com os golpes de alvo único primeiro. Por isso, em todos os Pokémon, o trabalho é subir os golpes de área para a fila de cima.

### Golpes frontais
- O Pokémon sai no teu quadrado **virado para norte**. Chega à lure por sul, para os bichos ficarem a norte. Na live, o Mass Roon tinha os bichos a norte em todas as lures.
- **Hyper Beam: confirmado frontal** ("grande área frontal" na descrição do jogo).
- Prováveis frontais: **Stone Edge, Fissure, Rock Slide**. Vê no jogo passando o rato por cima do golpe: a descrição diz se é frontal.
- Ancient Power, Falling Rocks, Giga Impact, Earthquake e Magnitude saem à volta do Pokémon.

---

## 4. Teclas do jogo e macros do rato

### Teclas do jogo

| Ação | Tecla |
|---|---|
| Golpes 1 … 12 | F1 … F12 |
| Chamar 1 (Aero) | Espaço |
| Chamar 2 … 6 | Ctrl+F2 … Ctrl+F6 |
| Ficar Parado | Numpad / e Ctrl+F8 |
| Elixir de Ataque | Ctrl+F7, no lugar dele na barra de ações |
| Revive | R, com o rato em cima do retrato do Aero |
| Transporte | Numpad 0 |

As macros só usam o Ctrl+F8 (Ficar Parado) e os golpes F1 a F6.

### Botões do rato (Synapse)

Só há **2 macros**, iguais para todos os Pokémon. Não chamam o Pokémon: chamas tu e carregas logo a seguir num dos botões de combo.

| Botão | O que faz | No Synapse |
|---|---|---|
| `7` | **Combo com 50:** Ficar Parado → golpes 1 a 6 | macro "PXG Combo com 50" |
| `.` | **Combo sem 50:** Ficar Parado → golpes 1 a 4 | macro "PXG Combo sem 50" |
| `1` | Chamar o Aero (Espaço) | função de teclado |
| `4` | Chamar o Pupitar (Ctrl+F2) | função de teclado |
| `2` | Chamar o Krookodile (Ctrl+F3) | função de teclado |
| `5` | Chamar o Barbaracle (Ctrl+F4) | função de teclado |
| `3` | Chamar o Rhydon (Ctrl+F5) | função de teclado |
| `6` | Chamar o Excadrill (Ctrl+F6) | função de teclado |
| `/`, `0`, `8`, `9` | Ficar Parado, transporte, Elixir de Vida, Elixir de Def | como estavam |

Os botões 1 a 6 chamam o mesmo Pokémon de antes, só que já não fazem o combo.

**Qual dos dois combos:**
- **Com 50 (`7`):** em todos os Pokémon que acabaste de chamar, e no Aero na lure do Elixir.
- **Sem 50 (`.`):** só no Aero (quem lura), nas outras lures e nos dois combos da lure do Revive.

**Porque funciona com a tua barra como está:** no Aero, os golpes 1 a 4 não têm nenhuma skill de 50 s e o stun está no 4; o Stone Edge (50 s) está no 5. Nos outros, o CC está no 6. Num Pokémon novo que vá lurar, arruma-o igual: CC no 4 e a skill de 50 s no 5.

**Esperas dentro das macros:** 0,8 s entre o Ficar Parado e o golpe 1 (para um Pokémon acabado de sair não perder o golpe 1) e 1 s entre golpes.

**À mão:**
- **Chamar e carregar logo no combo.** Se demorares, o Pokémon pode andar antes do Ficar Parado e estragar os golpes frontais.
- **Esperar que o combo acabe antes de chamar o seguinte.** Se chamares a meio, os golpes que faltam saem no Pokémon novo.
- **F1** (Ancient Armor do Aero) 3 a 6 s antes de puxar. O combo também carrega no F1: se já o usaste, o jogo ignora e o Aero começa ~1 s mais tarde.
- **Elixir de Ataque, Potions e Revive** (Espaço → R com o rato em cima do retrato do Aero → Espaço).

Cada botão solta o combo de um só Pokémon, e carregas tu em cada um. É o que a FAQ de macros da PXG permite.

---

## 5. A rotação: ciclo de 3 lures

```
LURE A com Elixir:   F1 → puxa → [7] Aero → [4] Pupitar [7] + Elixir → [1] Aero + Potion
LURE A com Revive:   F1 → puxa → [.] Aero → Espaço · R · Espaço → [.] Aero → [4] Pupitar [7] → [1] Aero + Potion
LURE B               F1 → puxa → [.] Aero → [2] Krookodile [7] → [5] Barbaracle [7] → [1] Aero + Potion
LURE C               F1 → puxa → [.] Aero → [3] Rhydon TM [7]  → [6] Excadrill [7]  → [1] Aero + Potion
…e volta à A, trocando Elixir ↔ Revive.
```

- **Lure A = Aero + 1:** o Aero, que tem o device, é quem faz mais dano aqui. A lure alterna entre Elixir e Revive:
  - **Elixir:** o Aero faz o combo **com 50** (`7`), com o Stone Edge. A seguir chamas o Pupitar (`4`), carregas no `7` e bebes o Elixir logo a seguir, durante a espera antes do golpe 1. Os +35% durante 20 s apanham o combo todo do Pupitar. É o que se vê nos vídeos: o Elixir vai no Pokémon que sai depois de quem lura.
  - **Revive:** dá ao Aero um segundo combo de 40 s, os dois **sem 50** (`.`).
    - Ordem: **Aero → Revive → Aero → Pupitar**. O Revive só funciona sem nenhum Pokémon cá fora.
    - Os bichos ficam sempre presos: o 1.º combo do Aero acaba em stun e cobre o tempo que o Revive demora. O 2.º acaba em stun, e o Pupitar acaba em slow + blind.
- **Lures B e C = Aero + 2:** o Aero faz o combo sem 50. Fica só com os golpes de 40 s, e é isso que deixa as lures rápidas: o ritmo passa a ser o dos 40 s.
- **O Stone Edge do Aero** só entra na lure A com Elixir, uma vez a cada 2 ciclos, por isso está sempre pronto.
- **Quando começar cada lure:** quando o **golpe 1 do Aero (Ancient Armor) estiver pronto**. É o Aero que marca o ritmo, como na live.
- **Quando passar ao Pokémon seguinte:** assim que o último golpe do combo sair.
- **Ritmo de referência:** ~48 s por lure, ou seja, ~2,5 min por ciclo. É o tempo que o Disk 4 precisa para os golpes de 50 s voltarem.
  - Se fores bastante mais rápido (menos de ~45 s por lure), alguns golpes de 50 s ainda não estão prontos quando o Pokémon volta. A macro carrega na mesma, o jogo diz "aguarde" e perdes só esse golpe.
- **Recargas:**
  - Elixir de Ataque: 3,5 min.
  - Revive: 5 min, segundo a wiki.
  - Com Elixir e Revive alternados, cada um repete a cada 2 ciclos (~4,8 min a 48 s por lure). O Elixir chega sempre a tempo. O Revive pode faltar uns segundos: nesse caso espera um pouco antes de puxar a lure A, ou faz a lure do Elixir em vez da do Revive.

### Se a lure não fechar
1. Sobram 1 ou 2 bichos: acaba-os com os golpes de alvo único (F7 em diante) do último Pokémon, como o Mass Roon faz com o Barbaracle.
2. **A lure A não fecha, mesmo com Elixir ou Revive:** passa o **Barbaracle para a A** (Pupitar → Barbaracle), e a B fica com o Krookodile sozinho. O Pupitar acaba com slow e blind antes de o Barbaracle sair.
3. **A B ou a C sobram muito** (os bichos morrem antes do segundo Pokémon): é dano desperdiçado. Diz-me e passo esse Pokémon para a lure que precisa, mantendo sempre um Pokémon com CC antes do Barbaracle e do Excadrill.

---

## 6. Referência: o que o Mass Roon faz (Braviary, 444/h)

| Lure | Lura | Burst |
|---|---|---|
| A | Mega Aerodactyl | Shiny Rampardos sozinho (às vezes + Elixir, ou + metade do kit do Tyrantrum) |
| B | Mega Aerodactyl | Tyrantrum (metade do kit) → Golden Sudowoodo |
| C | Mega Aerodactyl | Onix de cristal → Mega Barbaracle |

- O Tyrantrum sai duas vezes por ciclo, com metades diferentes do kit, para alternar os seus dois golpes de 50 s.
- No teu team ninguém precisa disso: com 5 Pokémon de burst para 5 lugares, todos saem uma vez com o kit inteiro.

Análise completa da live: `docs/pxg/analise-massroon-braviary.md`.

---

## 7. Por confirmar no jogo

- Se os golpes 1 (Hone Claws, Dig) saem com a espera de 0,8 s depois do Ficar Parado (mais o tempo que demoras a carregar no botão do combo).
- Se o intervalo entre golpes pode descer de 1 s (experimentar 0,5 s e depois 0,4 s).
- Se o Stone Edge do Aero é frontal. Se for, os bichos têm de estar à frente do Aero quando carregas no combo com 50.
- A recarga real do Revive (a wiki diz 5 min).
- Se as duplas fecham as lures ao teu nível (ver secção 5).
