# Rotação e macros — team Orebound (Nightmare, Disk 4)

Versão 2, de 2026-12-15, com as teclas do jogo reformuladas (secção 4). Feita a partir de 6 minutos
de uma live do Mass Roon na hunt Braviary (444 bichos/hora), aplicada ao team abaixo. O dano não
foi testado: as duplas de cada lure afinam-se em jogo (ver "Se a lure não fechar").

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

| Slot | Pokémon | Função | Tecla para o chamar |
|---|---|---|---|
| 1 | Mega Aerodactyl | lura e dá dano (tem o device), sempre fora | F1 |
| 2 | Shiny Pupitar | burst com CC (slow e blind), sai sozinho | F2 |
| 3 | Shiny Krookodile | burst com CC (Sand Tomb: stun) | F3 |
| 4 | Mega Barbaracle | burst **sem CC**, acaba os bichos | F4 |
| 5 | Shiny Rhydon (TM) | burst com CC (Epicenter: stun) | F5 |
| 6 | Mega Excadrill | burst **sem CC** | F6 |

**Regras do CC:**
- O Barbaracle e o Excadrill não têm controlo. Saem sempre **logo a seguir** a um Pokémon
  com stun, para os bichos estarem presos e não te matarem o boneco.
- O golpe de CC é sempre o **último** do combo, ou o penúltimo, para o stun durar o mais
  possível enquanto o Pokémon seguinte bate.

Chamar outro Pokémon com F(slot) recolhe o que está fora e solta o novo, com uma só tecla.
Carregar na tecla do Pokémon que está fora recolhe-o para a bola.

---

## 3. Ordem dos golpes na barra (igual para todos)

O golpe 1 sai com a tecla 1, o golpe 2 com a tecla 2, e assim por diante (golpe 10 = tecla 0).

**Regra:**
- **Golpe 1:** buff, se o Pokémon tiver um.
- **A seguir:** golpes de dano em área, primeiro os de 40 s e depois os de 50 s.
- **No fim, no golpe 6 (ou 5):** o CC.
- **Golpe 7 em diante:** alvo único e o resto.

A macro de burst carrega sempre as teclas 1 a 6. Quando sobra um lugar nos golpes 1–6, fica lá um golpe de alvo único, que sai no bicho marcado e não estraga nada.

| Pokémon | 1 | 2 | 3 | 4 | 5 | 6 | 7 em diante |
|---|---|---|---|---|---|---|---|
| Mega Aerodactyl | Ancient Armor *(buff, à mão)* | Falling Rocks | Ancient Power *(slow)* | Giga Impact *(stun)* | Stone Edge (50) *(à mão, só lure A com Elixir)* | Bite | Rock Throw, Rock Slide |
| Shiny Pupitar ✅ | Ancient Power | Sand Tomb | Hyper Beam | Magnitude (50) | Earthquake *(slow)* | Sandstorm *(blind + slow)* | Rock Tomb, Dark Pulse, Rock Slide, Stone Edge |
| Shiny Krookodile | Dig | Stomping Tantrum | Earthquake (50) | Shadow Rush (50) | Bite | Sand Tomb *(stun)* | Crunch, Sand Attack, Scratch |
| Mega Barbaracle | Hone Claws *(buff)* | Falling Rocks | Rock Blast | Stone Edge (50) | Rock Throw | Power-Up Punch *(slow, alvo)* | Bubble Beam |
| Shiny Rhydon (TM) | Earth Power | Fissure | Magnitude (50) | Horn Drill | Earthquake *(slow)* | Epicenter *(stun)* | Horn Burst, Mud Sludge, Horn Attack |
| Mega Excadrill | Dig | Earthquake | Earth Power | Fissure (50) | Horn Drill | Sandstorm *(blind + slow)* | Iron Head, Sand Attack |

✅ = já arrumado e confirmado no jogo.

Notas:
- **O Aero** começa com Falling Rocks, como o Mass Roon, e acaba no Giga Impact (stun). O Stone Edge fica fora da macro: só o usas na lure A (ver secção 5).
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

## 4. Teclas do jogo e macros do ElfKey

### Teclas do jogo (nova configuração)

Regra: **F = Pokémon, números = golpes.** Sem Ctrl, e com os botões do rato todos livres.

| Separador do jogo | Ação | Tecla | O que mudar |
|---|---|---|---|
| Golpes | Usar 1 … 12 | 1 2 3 4 5 6 7 8 9 0 - = | apagar a segunda coluna (F1–F12) |
| Pokémon | Chamar 1 … 6 | F1 … F6 | trocar Ctrl+F1 … Ctrl+F6 por F1 … F6 |
| Pokémon | Ficar Parado | Numpad7 | fica igual |
| Modos de Batalha | todos | como estão | fica igual |
| Itens | Revive | R (com o rato em cima do Aero) | fica igual |
| Rato | todos os botões | livres | nada |

Passos no jogo:
1. Em **Golpes**, apaga as teclas F1 a F12 da segunda coluna. Ficam só 1 … =.
2. Em **Pokémon**, muda "Chamar 1" a "Chamar 6" para F1 … F6, sem Ctrl.
3. Se o jogo avisar que alguma das F1–F6 já está noutra ação, tira-a de lá.

Isto também resolve o Ctrl+F1, que não funcionava no teu PC: chamar o Aero passa a ser só F1.

**Por ficheiro, em vez de mudar à mão:** há um `settings.otml` só com estas teclas (perfil "Nightmare")
e as marcações do mapa do Alemaosao, sem mais nada das configurações dele.
1. Guarda primeiro o teu: Opções (O) → Backup → Salvar, numa pasta tua, com tudo marcado.
2. Na pasta do mapa do Alemaosao, troca o `settings.otml` dele por este. O `minimap.otmm` fica.
3. Opções (O) → Backup → Carregar → caminho dessa pasta → marca Mapa, Marcações do mapa e Configurações → Carregar.
4. Confirma em Atalhos (K). Se o jogo tiver reposto o resto das opções, volta a pôr as teclas que eram
   só tuas (por exemplo R para o Revive, a Potion e o Elixir).

### As 6 macros do ElfKey

| Tecla do ElfKey | Nome da macro | Sequência |
|---|---|---|
| 1 | Lura | Numpad7 → 2 → 3 → 4 (Aero: Falling Rocks, Ancient Power, Giga Impact) |
| 2 | Burst 2 | F2 → Numpad7 → 1 → 2 → 3 → 4 → 5 → 6 |
| 3 | Burst 3 | F3 → Numpad7 → 1 … 6 |
| 4 | Burst 4 | F4 → Numpad7 → 1 … 6 |
| 5 | Burst 5 | F5 → Numpad7 → 1 … 6 |
| 6 | Burst 6 | F6 → Numpad7 → 1 … 6 |

**Esperas, a editar na lista de ações depois de gravar:**
- depois do F(slot): **500 ms**. O Pokémon leva ~0,5 s a sair, como se vê na live.
- depois do Numpad7: **150 ms**.
- entre golpes: **400 ms**. O mínimo deve rondar os 250 ms (o Mass Roon anda nos 250–500 ms). Começa com 400 ms e depois experimenta 300 e 250 ms. Se algum golpe deixar de sair, volta ao valor anterior.

**Configuração:**
- **Run Mode: "Once".** Nunca uses os modos Loop: a PXG proíbe macros que repetem sozinhas.
- **Golpes com os números da fila de cima do teclado**, não com os do numpad. São teclas diferentes para o jogo.
- **NumLock ligado ao gravar.** Com ele desligado, o Numpad7 é gravado como "Home".
- Cada macro de burst tem cerca de 18 ações e a "Lura" cerca de 8, abaixo do limite de 30.
- Se o teu ElfKey tiver menos de 6 teclas, diz-me e junto a "Lura" com outra tecla.

**Teclas normais (não são macros):**
- **1:** Ancient Armor do Aero, 3 a 6 s antes de puxar.
- **5:** Stone Edge do Aero, só na lure A com Elixir, logo a seguir à macro "Lura".
- **F1:** traz o Aero de volta depois dos bursts. Com o Aero cá fora, recolhe-o.
- **Ultimate Nightmare Potion** no Aero sempre que ele volta. O Mass Roon faz isto em todas as lures.
- **Elixir de Ataque** e **Revive**: alternados na lure A (ver abaixo).
- **R com o rato em cima do Aero:** usa o Revive. Só funciona com o Aero na bola e nenhum Pokémon cá fora. Fica fora das macros, porque o ElfKey só move o rato a partir de onde ele está e não o consegue pôr num ponto fixo do ecrã. Truque: deixa o rato parado em cima do retrato do Aero na barra dos Pokémon (slot 1) durante a lure A. Assim o Revive passa a ser só carregar R.

Uma macro = um Pokémon, e carregas tu em cada uma. É exatamente o que a FAQ de macros da PXG permite.

---

## 5. A rotação: ciclo de 3 lures

```
LURE A, ciclo com Elixir:
  1 → puxa → Elixir de Ataque → [Lura] + 5 (Stone Edge) → [Burst 2] Pupitar → F1 + Potion

LURE A, ciclo com Revive:
  1 → puxa → [Lura] → F1 (recolhe) → R (rato no Aero) → F1 (solta) → [Lura] → [Burst 2] Pupitar → F1 + Potion

LURE B   1 → puxa → [Lura] → [Burst 3] Krookodile → [Burst 4] Barbaracle → F1 + Potion
LURE C   1 → puxa → [Lura] → [Burst 5] Rhydon TM  → [Burst 6] Excadrill  → F1 + Potion
…e volta à A, trocando Elixir ↔ Revive.
```

- **Lure A = Aero + 1:** o Aero, que tem o device, é quem faz mais dano aqui. A lure alterna entre Elixir e Revive:
  - **Elixir:** antes da macro "Lura", para os +35% durante 20 s apanharem o Aero e o Pupitar. Nesta lure o Aero usa o Stone Edge (tecla 5).
  - **Revive:** dá ao Aero um segundo combo de 40 s. Nesta lure o Aero **não** usa o Stone Edge.
    - Ordem: **Aero → Revive → Aero → Pupitar**. O Revive só funciona com nenhum Pokémon cá fora.
    - Passos: depois da macro "Lura", F1 recolhe o Aero. Com o rato em cima do retrato dele na barra, carregas R. F1 volta a soltá-lo e a "Lura" faz o segundo combo. No fim entra o Pupitar.
    - Os bichos ficam sempre presos: o 1.º combo do Aero acaba em stun e cobre o segundo que o Revive demora. O 2.º acaba em stun, e o Pupitar acaba em slow + blind.
- **Lures B e C = Aero + 2:** o Aero não usa o Stone Edge. Fica só com os golpes de 40 s, e é isso que deixa as lures rápidas: o ritmo passa a ser o dos 40 s.
- **O Stone Edge do Aero** só entra na lure A com Elixir, uma vez a cada 2 ciclos, por isso está sempre pronto.
- **Quando começar cada lure:** quando o **golpe 1 do Aero (Ancient Armor) estiver pronto**. É o Aero que marca o ritmo, como na live.
- **Quando passar ao Pokémon seguinte:** assim que o último golpe do combo sair, cerca de 2,5–3 s depois de carregares na macro.
- **Ritmo de referência:** ~48 s por lure, ou seja, ~2,5 min por ciclo. É o tempo que o Disk 4 precisa para os golpes de 50 s voltarem.
  - Se fores bastante mais rápido (menos de ~45 s por lure), alguns golpes de 50 s ainda não estão prontos quando o Pokémon volta. A macro carrega na mesma, o jogo diz "aguarde" e perdes só esse golpe.
- **Recargas:**
  - Elixir de Ataque: 3,5 min.
  - Revive: 5 min, segundo a wiki.
  - Com Elixir e Revive alternados, cada um repete a cada 2 ciclos (~4,8 min a 48 s por lure). O Elixir chega sempre a tempo. O Revive pode faltar uns segundos: nesse caso espera um pouco antes de puxar a lure A, ou usa o Elixir no lugar dele.

### Se a lure não fechar
1. Sobram 1 ou 2 bichos: acaba-os com os golpes de alvo único (teclas 7 em diante) do último Pokémon, como o Mass Roon faz com o Barbaracle.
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

- O intervalo mínimo entre golpes: começar em 400 ms e descer até ~250 ms.
- A recarga real do Revive (a wiki diz 5 min).
- Se alguma das F1–F6 entra em conflito com outra ação do jogo.
- Que outros golpes são frontais (o Hyper Beam já está confirmado).
- Se as duplas fecham as lures ao teu nível (ver secção 5).
