# Mass Roon — rotação na Nightmare Hunt Braviary (VOD Twitch 2958430095)

Janela analisada: 12540–12900 s da VOD (6 min, 1440p, 2 imagens/s). 8 lures completas.
Fontes de leitura: barra de golpes (números de cooldown por cima de F1…F12), retrato do Pokémon ativo, falas do boneco no ecrã ("X, Falling Rocks!", "X, fique parado!", "X, já chega. Volte!"), minimapa.
Folhas de contacto: guardadas só na sessão de trabalho, não estão no repositório.

Legenda: **[visto]** = lido diretamente no ecrã; **[deduzido]** = conclusão a partir do que se viu.

---

## 1. Achado mais importante: dentro da bola o cooldown NÃO corre, só o Disk o reduz

**[visto]** Os números da barra quando um Pokémon volta a sair:

| Pokémon | Golpe | Último uso | Tempo fora / na bola até voltar | Mostrava ao voltar | Se o tempo corresse na bola + Disk |
|---|---|---|---|---|---|
| Mega Aerodactyl | Ancient Power (40) | 38 s às 12582 | ~1,5 s fora, 13,5 s na bola | **32** às 12597 | daria ~19 |
| Shiny Rampardos | Shadow Rush (50) | 49 s às 12545 | ~1 s fora, ~141 s na bola | **1** às 12687 | estaria pronto há muito |
| Tyrantrum | Falling Rocks (50) | usado 12586,5 | ~2,5 s fora, ~101,5 s na bola | **13** às 12691 | estaria pronto |

**[deduzido]** As contas só batem certo se, **dentro da bola, o cooldown descer apenas 1 s a cada 3 s (Disk 4) e nada mais**; cá fora desce 1 s por segundo:
- Aero: 1,5 + floor(13,5/3)=4 → 38 − 5,5 ≈ 32 ✔
- Rampardos: 50 − 1 − floor(141/3)=47 → 2 ✔ (mostrava 1, ele esperou ~1 s)
- Tyrantrum: 50 − 2,5 − floor(101,5/3)=33 → 14,5 ✔ (mostrava 13)

Consequências:
- Na bola, com Disk 4, um golpe de cooldown R precisa de **~3×R segundos** para ficar pronto (40 s → ~120 s; 50 s → ~150 s).
- Cá fora o tempo corre normal. Por isso **o lurador (Mega Aerodactyl) está sempre fora**, a andar entre lures, e só entra na bola durante os ~4–15 s do burst.
- Os Pokémon de burst saem 1 vez a cada ~3 lures (~145 s), que é o tempo para o Disk recuperar ~48 s.
- ⚠️ Isto contradiz a fórmula do desenho/plano (`t + floor(t/N) ≥ R`, que assume que o tempo corre na bola e o Disk soma). A fórmula certa parece ser: **na bola, recupera floor(t/N); fora, recupera t**.

---

## 2. Hunt e team

**Hunt [visto]:** Nightmare Hunt – **Braviary** (bichos "Braviary", "Angry Braviary", boss "Elite Farfetch'd"; mensagens "Saque de Braviary: nightmare gems, big eagle feather, compressed straws"). Wiki: dificuldade Alta, Pewter, Flying/Normal → Rock é efetivo; indicada para Orebound. Estatística no ecrã: **444 inimigos/hora**.

**Team [visto]** (barra da esquerda + falas):
1. **Mega Aerodactyl** — lurador/tank, fica sempre fora.
2. **Shiny Rampardos** (T1H) — burst.
3. **Tyrantrum** (vermelho/branco) — burst, com dois golpes de 50 s alternados.
4. **Golden Sudowoodo** (dourado) — burst/finalizador.
5. **Onix de cristal** (azul/rosa, nome "Onix") — burst.
6. **Mega Barbaracle** (alcunha "Barbecued") — burst/finalizador.

A barra da esquerda reordena-se sozinha (o ativo no topo e os outros por uma ordem que muda) [visto]. Não percebi a regra.

---

## 3. Ordem dos golpes na barra (F1…F12), por Pokémon

Nota [visto]: **ele reordenou os golpes** nalguns Pokémon: os de área ficam em F1–F5 e os de alvo único depois. O Golden Sudowoodo ficou na ordem natural (M1…M9).

| Pokémon | F1 | F2 | F3 | F4 | F5 | F6 | F7 | F8 | F9+ |
|---|---|---|---|---|---|---|---|---|---|
| Mega Aerodactyl | Ancient Power 40 [visto] | Falling Rocks 40 [deduzido] | Stone Edge 50 [visto] | Ancient Armor 40, buff [deduzido: aparecem 2 ícones de buff ~10 s quando o usa] | Giga Impact 40 [visto] | Bite 18 | Rock Throw 15 | Rock Slide 15 | ícone da Mega |
| Shiny Rampardos | Shadow Rush 50 [visto] | Ancient Power 40 [deduzido] | Rock Wrecker 50 [deduzido] | Falling Rocks 40 [deduzido] | Head Smash 40 [visto] | alvo | alvo | alvo | alvo |
| Tyrantrum | Hone Claws 40 [visto] | Stone Edge 50 [visto] | Falling Rocks 50 [visto] | Head Smash 40 [visto] | Fire Fang 15 [visto] | Thunder Fang 15 [visto] | Poison Fang 15 [visto] | ? (~18 s) | ? |
| Golden Sudowoodo | Rock Throw 8 | Stone Edge 12 | Rock Tomb 15 | Rock Slide 16 | ? (40) | Head Smash 30 [visto] | Hammer Arm 40 [deduzido] | Rock Blast 40 [visto] | F9 Rock Wrecker 50 [visto]; F10 escudo (Golden Complexion) |
| Onix de cristal | alvo? | alvo? | alvo? | Rock Wrecker 50 [visto] | Falling Rocks 40 [deduzido] | Stone Edge / Rock Blast 40 | idem | Crystalline Burst 40 [deduzido] | F9 rosa, não usado |
| Mega Barbaracle | laranja, não usado (Power-Up Punch?) | Hone Claws 40 [deduzido] | Falling Rocks 40 [deduzido] | Stone Edge 50 [visto] | Rock Blast 40 [deduzido] | Rock Throw 12 [visto] | Bubble Beam 15 | — | — |

---

## 4. Ordem de uso dentro de cada combo [visto, pelas falas]

- **Mega Aerodactyl (lura):** Ancient Armor (F4) ~3–6 s antes de puxar → anda/"mova-se" → "fique parado" → Falling Rocks / Ancient Power / Stone Edge (se pronto) / Giga Impact; por vezes Rock Throw e Bite no fim.
- **Shiny Rampardos:** Falling Rocks → Ancient Power → Rock Wrecker → Shadow Rush → Head Smash (L4, L7). Em L1: Falling Rocks → Ancient Power → Head Smash → Rock Wrecker → Shadow Rush.
- **Tyrantrum, kit A:** Head Smash → Falling Rocks (L2, L5, L8).
- **Tyrantrum, kit B:** Hone Claws → Stone Edge → Fire Fang → Thunder Fang → Poison Fang (L4).
- **Golden Sudowoodo:** Hammer Arm → Head Smash → Rock Wrecker → Rock Blast → Stone Edge → Rock Slide → Rock Tomb → Rock Throw (usa também os de alvo único).
- **Onix de cristal:** Falling Rocks → Rock Wrecker → Stone Edge → Rock Blast → Crystalline Burst (L3). Em L6: Rock Wrecker → Falling Rocks → Stone Edge → Rock Blast → Crystalline Burst.
- **Mega Barbaracle:** Hone Claws → Falling Rocks → Rock Blast → Stone Edge, depois Rock Throw nos que sobram.

**[deduzido]** O padrão é **buff primeiro (Hone Claws, Ancient Armor), depois os de 40 s, depois os de 50 s, por fim os de alvo único**. Há variações quando um golpe ainda está a acabar o cooldown: ele vai carregando e o golpe sai assim que fica pronto. As mensagens repetidas "Aguarde N segundo(s) para usar X" mostram que **carrega várias vezes na mesma tecla** enquanto espera.

**Ritmo [visto]:** cerca de **2 golpes por cada meio segundo**, ou seja ~250–500 ms entre golpes. Um combo de 5 golpes de área demora ~2–2,5 s.

---

## 5. Linha do tempo das lures

Lures definidas pelo primeiro golpe de área do Aero. Tempos em segundos da VOD.

| Lure | Início lura (Aero) | Burst | Volta Aero | Duração (Aero→Aero) | Notas |
|---|---|---|---|---|---|
| L1 | <12540 (antes da janela) | Rampardos 12541–12545 | 12546 | — | **Swordsman's Elixir** ao soltar o Rampardos ("FORÇA AUMENTADA"); Shadow Rush tinha 2 s quando saiu, esperou |
| L2 | buff 12573,5; área 12578,5–12582,5 | Tyrantrum (kit A) 12583,5–12589 → Golden Sudowoodo 12589,5–12596 | 12596,5 | ~18 s | Aero com Stone Edge |
| L3 | buff 12626,5; área 12630,5–12634 | Onix 12636–12639,5 → Barbaracle 12640,5–12649 | 12649,5 | ~19 s | Stone Edge do Aero não estava pronto (5 s) → não usou |
| L4 | buff 12678,5; área 12681,5–12685,5 | Rampardos 12686,5–12690 → Tyrantrum (kit B) 12690,5–12693,5 | 12694 | ~12 s | Rampardos saiu com Shadow Rush a 1 s |
| L5 | área ~12731–12733,5 | Tyrantrum (kit A) 12734–12736 → Sudowoodo 12736,5–12741 | 12741,5 | ~10,5 s | |
| L6 | área ~12779–12781,5 | Onix 12782–12785,5 → Barbaracle 12786–12789 | 12789,5 | ~10,5 s | |
| L7 | buff 12821,5; área 12827,5–12831 | Rampardos 12832–12836 | 12836,5 | ~9 s | Antes: recolheu o Aero e foi de montaria (12820), voltou a soltá-lo e mandou-o à frente ("mova-se") para puxar |
| L8 | área ~12873–12874,5 | Tyrantrum (kit A) 12875,5–12880 → Sudowoodo 12880,5–12884,5 | 12885 | ~12 s | |

**Intervalo entre lures [visto]:** inícios dos bursts em 12541, 12583, 12635,5, 12686, 12733,5, 12781,5, 12832 e 12875. Dá **~48 s em média** (38–55 s), ou seja ~75 lures/hora; com ~6 bichos por lure bate com os 444/h.

**Tempo fora por Pokémon de burst [visto]:** 2–6,5 s. O Barbaracle ficou até 8,5 s quando sobrou um bicho, a acabar com golpe de alvo único.

**Espera antes de lurar [visto]:**
- Começa a puxar quando o **Ancient Armor (F4) do Aero fica pronto**: L2 pronto 12573 → usado 12573,5; L3 12623 → 12626,5; L4 12677 → 12678,5.
- Entre L3 e L4 ficou **parado ~13 s** (12658–12671) com o Aero cá fora e os cooldowns do Aero a 6–11 s. Depois andou ~7 s até à lure.
- **[deduzido]** Quem marca o ritmo é o Aero (40 s, a correr cá fora), mais o tempo de caminhada. Os de burst estão sempre prontos ou a 1–2 s quando chega a vez deles.

**Itens [visto]:**
- **Ultimate Nightmare Potion** no Aero sempre que ele volta (cura).
- **Swordsman's Elixir** só 1 vez em 6 min (L1, com o Rampardos).
- Não vi Revive.

---

## 6. Padrão do ciclo [deduzido a partir do visto]

O ciclo tem **3 lures** e repete-se (L1→L4→L7, L2→L5→L8, L3→L6):

| Lure do ciclo | Lura | Burst | Fecha |
|---|---|---|---|
| A | Mega Aerodactyl | Shiny Rampardos (kit completo, incluindo 2×50 s) | Rampardos sozinho, ou + Tyrantrum kit B (L4), ou + Elixir (L1) |
| B | Mega Aerodactyl | Tyrantrum kit A (Head Smash + Falling Rocks 50) | Golden Sudowoodo (kit completo + alvo único) |
| C | Mega Aerodactyl | Onix de cristal (kit completo) | Mega Barbaracle (kit + alvo único) |

- Cada Pokémon de burst sai 1 vez por ciclo (~145 s na bola → o Disk 4 recupera ~48 s, o que chega à justa para os golpes de 50 s; às vezes espera 1–2 s).
- O **Tyrantrum** é o único que sai 2 vezes por ciclo (B e, às vezes, A). Alterna os dois golpes de 50 s: Falling Rocks no B, Stone Edge no A. É o "ciclar as skills de 50" dos vídeos.
- O Aero usa o Stone Edge (50) quando está pronto e salta-o quando não está (L3).

---

## 7. Pokestop, troca de Pokémon e posição

**Troca [visto]:** "X, já chega. Volte!" ou "X, obrigado!" é seguido de "Y, é hora da batalha!" no mesmo meio segundo. Um só atalho recolhe um e solta o outro, o que confirma o Ctrl+F(slot).

**Tempo entre sair e o primeiro golpe [visto]:** ~0,5 s (Onix 12636→12636,5; Tyrantrum 12690,5→12691; Sudowoodo 12736,5→12737). O Rampardos às vezes lança o primeiro golpe no mesmo meio segundo em que sai.

**Pokestop ("fique parado") [visto]:**
- **Onix:** logo a seguir a sair, antes do primeiro golpe (L3 e L6).
- **Barbaracle:** logo ao sair, junto com o Hone Claws (L3); em L6 depois do Hone Claws.
- **Tyrantrum:** depois do 1.º ou 2.º golpe (L2, L8), quando o boneco começa a afastar-se.
- **Golden Sudowoodo:** sai, recebe "mova-se" (é mandado contra os bichos) e só depois "fique parado".
- **Aero:** "mova-se" para ir puxar e "fique parado" na posição da lure (L6, L7).
- **Rampardos:** não vi pokestop (L1, L4, L7).
- **[deduzido]** Ele usa o pokestop sobretudo para **segurar o Pokémon no sítio quando o boneco se mexe** (afasta-se a meio do combo do Tyrantrum em L2 e L8) e nos Pokémon que mandou mover. Não é um passo fixo de todos os combos.

**Posição dos bichos [visto]:** em todas as 8 lures o grupo de Braviary está **por cima (a norte) do boneco** no momento do burst. Ele chega à lure de sul para norte ou fica a sul do grupo. Isto bate com "o Pokémon sai no quadrado do boneco virado para norte".

**Golpes frontais vs. à volta [visto, interpretação incerta]:**
- Parecem **à volta** (círculo ou área): Ancient Power (anel de pedras à volta), Falling Rocks (pedras a cair à volta), Giga Impact (círculo), Rock Wrecker (picos no ecrã todo), Shadow Rush (explosão vermelha à volta), Crystalline Burst (explosão de cristal à volta), Head Smash (fendas no chão a partir do Pokémon, para vários lados).
- Parecem **em linha ou fila** (candidatos a frontais): **Stone Edge** (fila de 3 orbes azuis; no Sudowoodo do lado norte, 12593–12594), Rock Slide e Rock Tomb do Sudowoodo (projéteis na mesma direção).
- ⚠️ O Stone Edge do Onix (12783,5) e do Barbaracle (12643–12644) mostra projéteis também a sul/sudeste. Não consigo afirmar a direção com certeza. Vale a pena confirmar no jogo.

---

## 8. Incertezas

- Os nomes de F2 e F4 do Aero e de F2–F4 do Rampardos foram deduzidos pelo cruzamento entre a fala e o número na barra. Os de F5–F8 do Onix e F2/F3/F5 do Barbaracle são prováveis, mas não estão confirmados um a um.
- A frequência do Swordsman's Elixir e se ele usa Revive precisam de uma janela maior.
- A direção dos golpes frontais (ver §7).
- A regra de ordenação da barra da esquerda.
- O ciclo de 3 lures foi visto 2,7 vezes. É consistente, mas curto.
