# Rotação e macros — team Orebound (Nightmare, Disk 4)

Versão 1, de 2026-12-15. Feita a partir de 6 minutos de uma live do Mass Roon na hunt
Braviary (444 bichos/hora), aplicada ao team abaixo. O dano não foi testado:
as duplas de cada lure afinam-se em jogo (ver "Se a lure não fechar").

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
| 1 | Mega Aerodactyl | lura (sempre fora) | Ctrl+F1 |
| 2 | Shiny Pupitar | burst com CC (slow e blind), sai sozinho | Ctrl+F2 |
| 3 | Shiny Krookodile | burst com CC (Sand Tomb: stun) | Ctrl+F3 |
| 4 | Mega Barbaracle | burst **sem CC**, acaba os bichos | Ctrl+F4 |
| 5 | Shiny Rhydon (TM) | burst com CC (Epicenter: stun) | Ctrl+F5 |
| 6 | Mega Excadrill | burst **sem CC** | Ctrl+F6 |

**Regra do CC:** o Barbaracle e o Excadrill não têm controlo. Saem sempre **logo a
seguir** a um Pokémon com stun, para os bichos estarem presos e não te matarem o boneco.

Chamar outro Pokémon com Ctrl+F(slot) recolhe o que está fora e solta o novo, com uma só tecla.

---

## 3. Ordem dos golpes na barra (igual para todos)

**Regra:**
- **F1:** buff, se o Pokémon tiver um.
- **F1 a F6:** golpes de área, primeiro os de 40 s e no fim os de 50 s.
- **F7 em diante:** alvo único e o resto.

A macro carrega sempre F1 a F6. Se um slot desses tiver um golpe de alvo único, ele sai no bicho marcado, e isso não estraga nada.

| Pokémon | F1 | F2 | F3 | F4 | F5 | F6 | F7 em diante |
|---|---|---|---|---|---|---|---|
| Mega Aerodactyl | Ancient Armor *(buff, à mão)* | Falling Rocks | Ancient Power | Stone Edge (50) | Giga Impact | Bite | Rock Throw, Rock Slide |
| Shiny Pupitar | Earthquake | Sand Tomb | Ancient Power | Hyper Beam | Magnitude (50) | Sandstorm | Rock Tomb, Dark Pulse, Rock Slide, Stone Edge |
| Shiny Krookodile | Sand Tomb | Dig | Stomping Tantrum | Earthquake (50) | Shadow Rush (50) | Bite | Crunch, Sand Attack, Scratch |
| Mega Barbaracle | Hone Claws *(buff)* | Falling Rocks | Rock Blast | Stone Edge (50) | Power-Up Punch | Rock Throw | Bubble Beam |
| Shiny Rhydon (TM) | Epicenter | Earthquake | Earth Power | Fissure | Magnitude (50) | Horn Drill | Horn Burst, Mud Sludge, Horn Attack |
| Mega Excadrill | Dig | Earthquake | Earth Power | Fissure (50) | Sandstorm | Horn Drill | Iron Head, Sand Attack |

Notas:
- **Aerodactyl e Barbaracle** seguem a ordem que o Mass Roon usa: buff, Falling Rocks, depois o resto, e o Stone Edge depois dos de 40 s.
- **Primeiro os que prendem os bichos** (Epicenter, Sand Tomb, Earthquake com slow), para o grupo ficar junto antes dos outros golpes.
- **Shadow Rush** (golpe Nightmare do Krookodile) só funciona dentro da Nightmare.
- **No Pupitar, a wiki tem dois golpes marcados como M6.** Confirma no jogo os nomes e arruma-os pela tabela.

### Golpes frontais
- O Pokémon sai no teu quadrado **virado para norte**. Chega à lure por sul, para os bichos ficarem a norte. Na live, o Mass Roon tinha os bichos a norte em todas as lures.
- Prováveis frontais: **Stone Edge, Hyper Beam, Fissure, Rock Slide**. Não está confirmado, por isso vale a pena ver no jogo.
- Ancient Power, Falling Rocks, Giga Impact, Earthquake e Magnitude saem à volta do Pokémon.

---

## 4. As 6 macros do ElfKey

| Tecla do ElfKey | Nome da macro | Sequência |
|---|---|---|
| 1 | Lura | Numpad7 → F2 → F3 → F4 → F5 → F6 |
| 2 | Burst 2 | Ctrl+F2 → Numpad7 → F1 → F2 → F3 → F4 → F5 → F6 |
| 3 | Burst 3 | Ctrl+F3 → Numpad7 → F1 … F6 |
| 4 | Burst 4 | Ctrl+F4 → Numpad7 → F1 … F6 |
| 5 | Burst 5 | Ctrl+F5 → Numpad7 → F1 … F6 |
| 6 | Burst 6 | Ctrl+F6 → Numpad7 → F1 … F6 |

**Esperas, a editar na lista de ações depois de gravar:**
- depois do Ctrl+F(slot): **500 ms**. O Pokémon leva ~0,5 s a sair, como se vê na live.
- depois do Numpad7: **150 ms**.
- entre golpes: **400 ms**. O Mass Roon anda nos 250–500 ms. Se algum golpe não sair, sobe para 500 ms.

**Configuração:**
- **Run Mode: "Once".** Nunca uses os modos Loop: a PXG proíbe macros que repetem sozinhas.
- **NumLock ligado ao gravar.** Com ele desligado, o Numpad7 é gravado como "Home".
- Cada macro tem cerca de 18 ações, abaixo do limite de 30.
- Se o teu ElfKey tiver menos de 6 teclas, diz-me e junto a "Lura" com outra tecla.

**Teclas normais (não são macros):**
- **F1:** Ancient Armor do Aero, 3 a 6 s antes de puxar.
- **Ctrl+F1:** traz o Aero de volta depois dos bursts.
- **Ultimate Nightmare Potion** no Aero sempre que ele volta. O Mass Roon faz isto em todas as lures.
- **Elixir de Ataque**, na lure A (ver abaixo).

Uma macro = um Pokémon, e carregas tu em cada uma. É exatamente o que a FAQ de macros da PXG permite.

---

## 5. A rotação: ciclo de 3 lures

```
LURE A   F1 (Ancient Armor) → puxa → [Lura] → [Burst 2] Pupitar (+ Elixir se pronto)      → Ctrl+F1 + Potion
LURE B   F1 (Ancient Armor) → puxa → [Lura] → [Burst 3] Krookodile → [Burst 4] Barbaracle → Ctrl+F1 + Potion
LURE C   F1 (Ancient Armor) → puxa → [Lura] → [Burst 5] Rhydon TM  → [Burst 6] Excadrill  → Ctrl+F1 + Potion
…e volta à A.
```

- **Quando começar cada lure:** quando o **F1 do Aero (Ancient Armor) estiver pronto**. É o Aero que marca o ritmo, como na live.
- **Quando passar ao Pokémon seguinte:** assim que o último golpe do combo sair, cerca de 2,5–3 s depois de carregares na macro.
- **Ritmo de referência:** ~48 s por lure, ou seja, ~2,5 min por ciclo. É o tempo que o Disk 4 precisa para os golpes de 50 s voltarem.
  - Se fores bastante mais rápido (menos de ~45 s por lure), alguns golpes de 50 s ainda não estão prontos quando o Pokémon volta. A macro carrega na mesma, o jogo diz "aguarde" e perdes só esse golpe.
- **Stone Edge do Aero (50 s):** às vezes ainda não está pronto, porque o Aero quase não descansa. O Mass Roon salta-o nessas lures, e a macro faz o mesmo sozinha.
- **Elixir de Ataque** (+35% durante 20 s, recarga 3,5 min): usa-o na lure A sempre que estiver pronto, ou seja, mais ou menos de ciclo e meio em ciclo e meio.

### Se a lure não fechar
1. Sobram 1 ou 2 bichos: acaba-os com os golpes de alvo único (F7 em diante) do último Pokémon, como o Mass Roon faz com o Barbaracle.
2. **A lure A não fecha:** usa o Elixir nela sempre que puderes. Se ainda assim não fechar, passa o **Barbaracle para a A** (Pupitar → Barbaracle), e a B fica com o Krookodile sozinho. O Pupitar prende os bichos com slow e blind antes de o Barbaracle sair.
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

- Se o jogo deixa reordenar a barra de todos os Pokémon. O Mass Roon fê-lo em vários.
- Se 400 ms entre golpes chega (alguns golpes podem ter uma pequena animação).
- A direção dos golpes frontais.
- Se as duplas fecham as lures ao teu nível (ver secção 5).
