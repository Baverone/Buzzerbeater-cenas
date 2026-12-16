# Rotação e macros — team Orebound (Nightmare, Disk 4)

Versão 3, de 2026-12-16: teclas do jogo e macros do rato (Razer Naga + Synapse) como estão agora.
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
| Mega Aerodactyl ✅ | Ancient Armor *(buff, à mão)* | Falling Rocks | Ancient Power *(slow)* | Giga Impact *(stun)* | Stone Edge (50) *(só na lure A com Elixir: botão 1)* | Bite | Rock Throw, Rock Slide |
| Shiny Pupitar ✅ | Ancient Power | Sand Tomb | Hyper Beam | Magnitude (50) | Earthquake *(slow)* | Sandstorm *(blind + slow)* | Rock Tomb, Dark Pulse, Rock Slide, Stone Edge |
| Shiny Krookodile ✅ | Dig | Stomping Tantrum | Earthquake (50) | Shadow Rush (50) | Bite | Sand Tomb *(stun)* | Crunch, Sand Attack, Scratch |
| Mega Barbaracle ✅ | Hone Claws *(buff)* | Falling Rocks | Rock Blast | Stone Edge (50) | Rock Throw | Power-Up Punch *(slow, alvo)* | Bubble Beam |
| Shiny Rhydon (TM) ✅ | Earth Power | Fissure | Magnitude (50) | Horn Drill | Earthquake *(slow)* | Epicenter *(stun)* | Horn Burst, Mud Sludge, Horn Attack |
| Mega Excadrill ✅ | Dig | Earthquake | Earth Power | Fissure (50) | Horn Drill | Sandstorm *(blind + slow)* | Iron Head, Sand Attack |

✅ = já arrumado no jogo (confirmado no print do Pupitar e no teu ficheiro de configurações).

Notas:
- **O Aero** começa com Falling Rocks, como o Mass Roon, e acaba no Giga Impact (stun). O **Stone Edge (golpe 5) só sai na lure A com Elixir**: a macro do botão 1 carrega-o a seguir ao Giga Impact. Nas outras lures e na do Revive, o Aero fica só com os golpes de 40 s.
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

As macros usam o Ctrl+F2 … Ctrl+F8 por dentro. Não precisas de as decorar.

### Macros do rato (Synapse)

Cada botão corre uma macro **uma vez** ("tocar uma vez").

| Botão | Macro | O que faz |
|---|---|---|
| `1` | PXG 1 Aero 50s | Ficar Parado → F2 Falling Rocks → F3 Ancient Power → F4 Giga Impact → **F5 Stone Edge (50 s)** |
| `.` | PXG ponto Aero | Ficar Parado → F2 → F3 → F4 |
| `7` | PXG 7 Aero Revive | Espaço (recolhe) → R (Revive) → Espaço (solta) → Ficar Parado → F2 → F3 → F4 |
| `4` | PXG 4 Pupitar Elixir | Ctrl+F2 → Ficar Parado → **Elixir de Ataque** → F1 … F6 |
| `2` | PXG 2 Krookodile | Ctrl+F3 → Ficar Parado → F1 … F6 |
| `5` | PXG 5 Barbaracle | Ctrl+F4 → Ficar Parado → F1 … F6 |
| `3` | PXG 3 Rhydon | Ctrl+F5 → Ficar Parado → F1 … F6 |
| `6` | PXG 6 Excadrill | Ctrl+F6 → Ficar Parado → F1 … F6 |

Os botões `/` (Ficar Parado), `0` (transporte), `8` e `9` são teclas normais, não macros.

O **Elixir de Ataque está na macro do Pupitar** (botão `4`), não na do Aero. O Pupitar bebe-o logo a seguir a sair, por isso os +35% durante 20 s apanham o combo todo dele. Se o Elixir ainda estiver a recarregar, o jogo ignora o Ctrl+F7 e o Pupitar faz o combo normal. No Ultra Lab, o mesmo botão `4` serve para soltar o Pupitar já com o Elixir.

**Esperas dentro das macros:**
- 1 s entre golpes;
- 0,5 s depois de chamar um Pokémon;
- 1 s entre o Ficar Parado e o 1.º golpe de um Pokémon acabado de chamar. Com 0,15 s, o golpe 1 (Hone Claws, Dig) perdia-se;
- no Aero, que já está cá fora, só 0,15 s.

**Teclas à mão (não são macros):**
- **F1:** Ancient Armor do Aero, 3 a 6 s antes de puxar.
- **Espaço:** traz o Aero de volta depois dos bursts.
- **Ultimate Nightmare Potion** no Aero sempre que ele volta. O Mass Roon faz isto em todas as lures.
- **Rato em cima do retrato do Aero** antes do botão `7`, para o R do Revive acertar nele.

Uma macro = um Pokémon, e carregas tu em cada uma. É exatamente o que a FAQ de macros da PXG permite.

---

## 5. A rotação: ciclo de 3 lures

```
LURE A com Elixir:   F1 → puxa → [1] Aero + Stone Edge → [4] Pupitar + Elixir → Espaço + Potion
LURE A com Revive:   F1 → puxa → [.] Aero → [7] Revive + Aero → [4] Pupitar (Elixir a recarregar) → Espaço + Potion
LURE B               F1 → puxa → [.] Aero → [2] Krookodile → [5] Barbaracle → Espaço + Potion
LURE C               F1 → puxa → [.] Aero → [3] Rhydon TM  → [6] Excadrill  → Espaço + Potion
…e volta à A, trocando Elixir ↔ Revive.
```

- **Lure A = Aero + 1:** o Aero, que tem o device, é quem faz mais dano aqui. A lure alterna entre Elixir e Revive:
  - **Elixir:** o botão 1 faz o combo do Aero **com a skill de 50 s (Stone Edge)**. A seguir, o botão 4 chama o Pupitar e bebe o Elixir com ele cá fora, e os +35% durante 20 s apanham o combo todo do Pupitar. É o que se vê nos vídeos: o Elixir vai no Pokémon que sai depois de quem lura.
  - **Revive (botão 7):** dá ao Aero um segundo combo de 40 s. Nesta lure o Aero **não** usa o Stone Edge.
    - Ordem: **Aero → Revive → Aero → Pupitar**. O Revive só funciona com nenhum Pokémon cá fora.
    - O botão 4 tenta beber o Elixir outra vez, mas a esta altura ainda está a recarregar, por isso não gasta nenhum.
    - Os bichos ficam sempre presos: o 1.º combo do Aero acaba em stun e cobre o tempo que o Revive demora. O 2.º acaba em stun, e o Pupitar acaba em slow + blind.
- **Lures B e C = Aero + 2:** o Aero não usa o Stone Edge. Fica só com os golpes de 40 s, e é isso que deixa as lures rápidas: o ritmo passa a ser o dos 40 s.
- **O Stone Edge do Aero** só entra na lure A com Elixir, uma vez a cada 2 ciclos, por isso está sempre pronto.
- **Quando começar cada lure:** quando o **golpe 1 do Aero (Ancient Armor) estiver pronto**. É o Aero que marca o ritmo, como na live.
- **Quando passar ao Pokémon seguinte:** assim que o último golpe do combo sair.
- **Ritmo de referência:** ~48 s por lure, ou seja, ~2,5 min por ciclo. É o tempo que o Disk 4 precisa para os golpes de 50 s voltarem.
  - Se fores bastante mais rápido (menos de ~45 s por lure), alguns golpes de 50 s ainda não estão prontos quando o Pokémon volta. A macro carrega na mesma, o jogo diz "aguarde" e perdes só esse golpe.
- **Recargas:**
  - Elixir de Ataque: 3,5 min.
  - Revive: 5 min, segundo a wiki.
  - Com Elixir e Revive alternados, cada um repete a cada 2 ciclos (~4,8 min a 48 s por lure). O Elixir chega sempre a tempo. Na lure do Revive, ~2,4 min depois, o Elixir ainda está a recarregar, por isso o botão 4 não o gasta. Se fores mais lento que ~70 s por lure, o Elixir já está pronto nessa lure e o Pupitar bebe-o lá também. O Revive pode faltar uns segundos: nesse caso espera um pouco antes de puxar a lure A, ou faz a lure A com o botão 1 em vez do 7.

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

- Se os golpes 1 (Hone Claws, Dig) já saem com a espera de 1 s.
- Se o intervalo entre golpes pode descer de 1 s (experimentar 0,5 s e depois 0,4 s).
- Se o Stone Edge do Aero é frontal. Se for, os bichos têm de estar à frente do Aero quando carregas no botão 1.
- A recarga real do Revive (a wiki diz 5 min).
- Se as duplas fecham as lures ao teu nível (ver secção 5).
