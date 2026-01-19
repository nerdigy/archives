# 🦖 Digimon Card Game Rules Guide

A comprehensive guide to the Digimon Card Game (2020) gameplay, deck construction, and game mechanics.

---

## 📑 Table of Contents

1. [Overview](#overview)
2. [Card Anatomy](#card-anatomy)
3. [Card Types](#card-types)
4. [Card Rarity](#card-rarity)
5. [Memory System](#memory-system)
6. [Colors and Playstyles](#colors-and-playstyles)
7. [Game Zones](#game-zones)
8. [Turn Structure](#turn-structure)
9. [Digivolution](#digivolution)
10. [Combat and Security](#combat-and-security)
11. [Keywords and Abilities](#keywords-and-abilities)
12. [Win and Lose Conditions](#win-and-lose-conditions)
13. [Deck Construction](#deck-construction)

---

## 🎮 Overview

The Digimon Card Game (2020), also known as Digimon TCG, is a trading card game developed by Bandai based on the Digimon franchise. Players build decks featuring Digimon, Tamers, and Option cards to battle opponents by attacking their Security Stack and ultimately their opponent directly.

### 🏁 Basic Game Setup

- 🛡️ Each player starts with **5 Security cards** (from their deck, face-down)
- 🃏 Players draw an initial hand of **5 cards**
- 🔄 Players may mulligan once (shuffle hand back and draw 5 new cards)
- ⚡ The **Memory Gauge** starts at 0
- ⏭️ The first player does not draw on their first turn

---

## 🎴 Card Anatomy

### 🦕 Digimon Card Layout

```
┌─────────────────────────────────┐
│ [Play Cost]    [Digivolution    │
│                 Requirements]   │
├─────────────────────────────────┤
│ [Level]                  [DP]   │
│                                 │
│         [Card Art]              │
│                                 │
├─────────────────────────────────┤
│ [Name]                          │
│ [Form] | [Attribute] | [Type]   │
├─────────────────────────────────┤
│ [Effect Text]                   │
│                                 │
│ [Inherited Effect]              │
│ (bottom colored section)        │
├─────────────────────────────────┤
│ [Card Number]         [Rarity]  │
└─────────────────────────────────┘
```

### 🔑 Key Components

| Component                        | Description                                               |
| -------------------------------- | --------------------------------------------------------- |
| 💰 **Play Cost**                 | Memory cost to play from hand (top-left number)           |
| 🔀 **Digivolution Requirements** | Color, level, and cost needed to digivolve into this card |
| 📊 **Level (Lv.)**               | Evolution stage number (2-7)                              |
| ⚔️ **DP (Digimon Power)**        | Combat strength; higher DP wins battles                   |
| 📛 **Name**                      | Card name; identifies the Digimon                         |
| 🏷️ **Form**                      | Evolution stage name (Rookie, Champion, etc.)             |
| 🧬 **Attribute**                 | Vaccine, Data, Virus, or Free                             |
| 🐉 **Type**                      | Digimon species/group (Dragon, Beast, etc.)               |
| 📜 **Effect Text**               | Card abilities and effects                                |
| ⬇️ **Inherited Effect**          | Effect gained when this card is in digivolution sources   |
| 🔢 **Card Number**               | Unique identifier (e.g., BT1-001)                         |

### ⚡ Option Card Layout

```
┌─────────────────────────────────┐
│ [Play Cost]            [Color]  │
├─────────────────────────────────┤
│                                 │
│         [Card Art]              │
│                                 │
├─────────────────────────────────┤
│ [Name]                          │
│ [Traits]                        │
├─────────────────────────────────┤
│ [Main Effect]                   │
│                                 │
│ [Security Effect]               │
│ (shield icon section)           │
└─────────────────────────────────┘
```

### 👤 Tamer Card Layout

```
┌─────────────────────────────────┐
│ [Play Cost]            [Color]  │
├─────────────────────────────────┤
│                                 │
│         [Card Art]              │
│                                 │
├─────────────────────────────────┤
│ [Name]                          │
│ [Traits]                        │
├─────────────────────────────────┤
│ [Effect Text]                   │
│                                 │
│ [Security Effect]               │
└─────────────────────────────────┘
```

---

## 🃏 Card Types

The Digimon Card Game has four main card types:

### 🦖 Digimon Cards

The primary card type representing digital monsters.

| Feature                 | Description                                         |
| ----------------------- | --------------------------------------------------- |
| ⚔️ **DP**               | Determines battle outcomes                          |
| 📊 **Level**            | Evolution stage (Lv.2 to Lv.7)                      |
| 🗡️ **Can Attack**       | Yes, once per turn while unsuspended                |
| 🛡️ **Can Block**        | Yes, if it has the Blocker keyword                  |
| ⬇️ **Inherited Effect** | Active when in another Digimon's digivolution cards |

- 🏟️ Digimon are placed in the **Battle Area** when played or moved from Breeding
- 💀 If a Digimon's DP is reduced to 0, it is deleted
- 🗑️ When deleted, all digivolution cards go to the trash

### 🥚 Digi-Egg Cards

Special cards that start the digivolution chain.

| Feature              | Description                                  |
| -------------------- | -------------------------------------------- |
| 📊 **Level**         | Always Lv.2                                  |
| 🏷️ **Form**          | Digi-Egg or In-Training                      |
| 📦 **Separate Deck** | Kept in the Digi-Egg deck (0-5 cards)        |
| 🎨 **Back Design**   | Different from regular cards                 |
| 🐣 **Hatching**      | Placed face-up in Breeding Area when hatched |

- ❌ Cannot be included in the main deck
- 🚫 Cannot enter the Battle Area until digivolved to Lv.3+

### 👤 Tamer Cards

Cards representing human characters that support your Digimon.

| Feature                | Description                              |
| ---------------------- | ---------------------------------------- |
| 🚫 **Cannot Attack**   | Tamers cannot attack opponents           |
| 🚫 **Cannot Block**    | Tamers cannot block attacks              |
| ♾️ **No Limit**        | No maximum number in Battle Area         |
| 🎁 **Support Effects** | Provide memory, draw, or other benefits  |
| 🛡️ **Security Effect** | Effect when revealed from Security Stack |

- 🏟️ Tamers remain on the field providing ongoing effects
- 🔄 Can be suspended to activate certain effects

### ⚡ Option Cards

One-time effect cards that go to trash after use.

| Feature                  | Description                                         |
| ------------------------ | --------------------------------------------------- |
| 🎨 **Color Requirement** | Must have a Digimon/Tamer of matching color in play |
| ✨ **Main Effect**       | Effect when played from hand                        |
| 🛡️ **Security Effect**   | Effect when revealed from Security (ignores color)  |

- 🆓 Security effects don't require color matching
- 💰 Option cards in Security don't cost memory to activate

---

## ✨ Card Rarity

Cards have six rarity levels indicated by letters after the card number:

| Rarity             | Symbol | Visual Characteristics                         |
| ------------------ | ------ | ---------------------------------------------- |
| ⚪ **Common**      | C      | No special treatment                           |
| 🔵 **Uncommon**    | U      | No special treatment                           |
| 🟡 **Rare**        | R      | Gold border, minor reflections                 |
| 🟠 **Super Rare**  | SR     | Full foil artwork and borders                  |
| 🔴 **Secret Rare** | SEC    | Full foil with gold lettering, detailed border |
| ⭐ **Promo**       | P      | Silver-tinted holographic                      |

### 📊 Pull Rates (Approximate)

| Rarity         | Probability per Pack |
| -------------- | -------------------- |
| ⚪ Common      | High                 |
| 🔵 Uncommon    | Medium               |
| 🟡 Rare        | ~14%                 |
| 🟠 Super Rare  | ~2%                  |
| 🔴 Secret Rare | ~0.2%                |

### 🖼️ Parallel/Alternate Art

- 🎨 Exist for all rarities
- 🏷️ Share the same rarity symbol as the original
- ✨ Always fully foiled
- 📈 Approximate chance: 0.30-0.35% for non-SEC, 0.12% for SEC

---

## ⚡ Memory System

The Memory Gauge is a unique shared resource system that determines turn flow.

### 📊 Memory Gauge Basics

```
Your Side                    Opponent's Side
[10][9][8][7][6][5][4][3][2][1][0][1][2][3][4][5][6][7][8][9][10]
                              ▲
                         Game Start
```

| Rule                    | Description                                |
| ----------------------- | ------------------------------------------ |
| 🤝 **Shared Gauge**     | Both players use the same Memory Gauge     |
| 🔟 **Maximum**          | 10 memory on either side                   |
| ➡️ **Paying Costs**     | Moves counter toward opponent's side       |
| 🛑 **Turn End Trigger** | When counter reaches 1+ on opponent's side |
| ⏭️ **Passing**          | Moves counter to 3 on opponent's side      |

### ⚙️ How Memory Works

1. 💰 When you pay a cost, move the counter toward your opponent's side by that amount
2. 🛑 If the counter lands on 1 or more on your opponent's side, your turn ends
3. ▶️ Your opponent's turn begins with that memory available
4. 🔢 To play a card costing more than 10, you must have at least (cost - 10) memory

### 📝 Example Turn Flow

```
Turn 1: Memory at 0
- Player A plays a 3-cost Digimon
- Memory moves to 3 on Player B's side
- Player A's turn ends

Turn 2: Memory at 3 (Player B's side)
- Player B has 3 memory to spend
- Player B plays a 5-cost Digimon
- Memory moves to 2 on Player A's side
- Player B's turn ends
```

---

## 🎨 Colors and Playstyles

The game features six colors, each with distinct playstyles:

### 🌈 Primary Colors

| Color         | Playstyle             | Key Mechanics                              |
| ------------- | --------------------- | ------------------------------------------ |
| 🔴 **Red**    | Aggressive, offensive | High DP, Blitz, Raid, DP-based deletion    |
| 🔵 **Blue**   | Control, manipulation | Jamming, source strip, memory gain, draw   |
| 🟡 **Yellow** | Defensive, recovery   | DP reduction, Recovery, Security control   |
| 🟢 **Green**  | Speed, board control  | Fast digivolution, Suspend, cost reduction |
| ⚫ **Black**  | Defensive, disruption | Blocker, Reboot, De-Digivolve, deletion    |
| 🟣 **Purple** | Discard, recursion    | Trash manipulation, On Deletion effects    |

### 💭 Color Philosophies

🔴 **Red** - Dragons and fire Digimon. Focus on raw power and destroying opponents quickly through aggressive attacks and high DP.

🔵 **Blue** - Aquatic and holy Digimon. Balanced strategy focused on card advantage, memory manipulation, and removing digivolution sources.

🟡 **Yellow** - Holy and angel Digimon. Defensive strategies centered around Security manipulation, DP reduction, and recovery.

🟢 **Green** - Nature and insect Digimon. Speed-focused with cheap digivolution costs, suspension effects, and board control.

⚫ **Black** - Machine and dark Digimon. Defensive powerhouse with Blocker, Reboot (unsuspend during opponent's turn), and De-Digivolve.

🟣 **Purple** - Demon and ghost Digimon. Utilizes the trash as a resource with On Deletion triggers, reanimation, and mill strategies.

### 🌐 Multi-Color Cards

Some cards have multiple colors and can satisfy color requirements for either color.

---

## 📍 Game Zones

The playing field consists of several distinct zones:

### 👤 Player Zones

| Zone                  | Description                                         |
| --------------------- | --------------------------------------------------- |
| 📚 **Deck**           | Main deck of 50 cards; draw from here               |
| 🥚 **Digi-Egg Deck**  | Separate deck of 0-5 Digi-Egg cards                 |
| ✋ **Hand**           | Cards drawn; hidden from opponent                   |
| ⚔️ **Battle Area**    | Where Digimon and Tamers are played                 |
| 🐣 **Breeding Area**  | Where Digi-Eggs hatch and early digivolution occurs |
| 🛡️ **Security Stack** | 5 face-down cards that protect you from attacks     |
| 🗑️ **Trash**          | Discard pile; face-up and visible to all players    |

### 🤝 Shared Zone

| Zone                | Description                     |
| ------------------- | ------------------------------- |
| ⚡ **Memory Gauge** | Shared resource between players |

### 📋 Zone Rules

- 🐣 **Breeding Area**: Digimon here cannot attack, be attacked, or be targeted by effects
- 🛡️ **Security Stack**: Cards are face-down; number is public but contents are hidden
- ⚔️ **Battle Area**: No limit to Tamers; practical limit to Digimon based on board space

---

## 🔄 Turn Structure

A turn consists of four phases in order:

### 1️⃣ Unsuspend Phase

| Action                         | Description                          |
| ------------------------------ | ------------------------------------ |
| 🔄 Unsuspend all your cards    | Digimon and Tamers return to upright |
| 🚫 No effects can be activated | This phase has no response window    |

### 2️⃣ Draw Phase

| Action            | Description                                  |
| ----------------- | -------------------------------------------- |
| 🃏 Draw one card  | Mandatory (unless first player's first turn) |
| ⚠️ Deck out check | If you cannot draw, you lose the game        |

- ⏭️ The player going first skips the draw on their first turn only

### 3️⃣ Breeding Phase

Choose **one** of the following actions (optional):

| Action            | Description                                          |
| ----------------- | ---------------------------------------------------- |
| 🐣 **Hatch**      | Flip top Digi-Egg face-up to Breeding Area           |
| ➡️ **Move**       | Move Lv.3+ Digimon from Breeding Area to Battle Area |
| ⏭️ **Do Nothing** | Skip this phase                                      |

#### 🥚 Hatching Rules

- 📭 Can only hatch if Breeding Area is empty
- 🎴 Place the hatched Digi-Egg face-up in Breeding Area

#### 🚶 Moving Rules

- 📊 Digimon must be Lv.3 or higher to move to Battle Area
- 🆓 Moving costs no memory
- 🚫 Digimon moved this way cannot attack this turn (unless it has Rush)

### 4️⃣ Main Phase

Perform any of these actions in any order, as many times as desired:

| Action              | Description                                           |
| ------------------- | ----------------------------------------------------- |
| 🦖 **Play Digimon** | Pay play cost to put Digimon from hand to field       |
| 🔀 **Digivolve**    | Pay digivolution cost to evolve a Digimon             |
| 👤 **Play Tamer**   | Pay play cost to put Tamer from hand to field         |
| ⚡ **Use Option**   | Pay cost and activate an Option card's effect         |
| ⚔️ **Attack**       | Suspend a Digimon to attack opponent or their Digimon |
| ⏭️ **Pass**         | End your turn (memory moves to 3 on opponent's side)  |

#### 🛑 Turn End Conditions

- ⚡ Memory counter reaches 1+ on opponent's side
- ⏭️ You declare Pass
- ✅ All effects and actions have resolved after memory crosses

---

## 🔀 Digivolution

Digivolution is the core mechanic of evolving Digimon into stronger forms.

### 📊 Evolution Levels

| Level   | Form        | Alternative Names       |
| ------- | ----------- | ----------------------- |
| 🥚 Lv.2 | Digi-Egg    | Digitama, In-Training I |
| 🐣 Lv.3 | Rookie      | Child                   |
| 🦖 Lv.4 | Champion    | Adult                   |
| 🐲 Lv.5 | Ultimate    | Perfect                 |
| 👑 Lv.6 | Mega        | Ultimate (JP)           |
| ⭐ Lv.7 | Ultra/Mega+ | Super Ultimate          |

### ⚙️ How to Digivolve

1. ✅ **Check Requirements**: The digivolving card must match the color and level shown
2. 📚 **Stack Cards**: Place the new Digimon on top, keeping inherited effects visible
3. 💰 **Pay Cost**: Pay the digivolution cost (usually cheaper than play cost)
4. 🃏 **Draw One Card**: Digivolving always lets you draw a card
5. ✨ **Activate Effects**: "When Digivolving" effects trigger

### 🎁 Digivolution Benefits

| Benefit                  | Description                                    |
| ------------------------ | ---------------------------------------------- |
| 💰 **Cheaper Cost**      | Usually costs less than playing from hand      |
| 🃏 **Draw a Card**       | Always draw when digivolving                   |
| ⬇️ **Inherited Effects** | Gain effects from cards underneath             |
| ⚔️ **Can Attack**        | Digivolved Digimon can attack immediately      |
| ✨ **On Digivolving**    | Many powerful effects trigger when digivolving |

### ⬇️ Inherited Effects

When a Digimon has cards underneath it (digivolution sources):

- ✨ It gains all inherited effects from those cards
- 🎨 Inherited effects are shown in the colored box at the bottom
- ➕ Multiple instances of the same effect stack
- ❌ If a source is removed, the inherited effect is lost immediately

### 🌟 Special Digivolution Types

#### 🧬 DNA Digivolution (Jogress)

- 🔗 Combines two Digimon into one
- ✅ Requires two specific Digimon in the Battle Area
- 📚 Stack both Digimon's sources under the new card
- 🆓 Usually costs 0 memory
- 🃏 Still draw one card

#### ⚡ Blast Digivolution (ACE Cards)

- 🛡️ Can digivolve during opponent's turn as a Counter
- 🆓 Costs no memory to use
- ⚠️ Has **Overflow** cost: lose memory if the Digimon is removed from play

#### 📋 Special Digivolution Requirements

- 📦 Some cards have alternate requirements in a black box
- 🏷️ May digivolve from specific named Digimon or traits
- ⚙️ Follows normal digivolution procedure

---

## ⚔️ Combat and Security

### 🗡️ Declaring an Attack

1. 🔄 **Suspend** an unsuspended Digimon you control
2. 🎯 **Choose Target**: Opponent's suspended Digimon OR opponent directly
3. ⚙️ **Resolve** blocking, effects, and battle/security checks

### 🛡️ Attacking the Opponent (Security Check)

| Step | Action                                                 |
| ---- | ------------------------------------------------------ |
| 1️⃣   | Attacker is suspended                                  |
| 2️⃣   | Flip the top Security card face-up (this is a "check") |
| 3️⃣   | If it's a Digimon, battle occurs                       |
| 4️⃣   | If it's an Option/Tamer, Security Effect activates     |
| 5️⃣   | Security card goes to trash after resolving            |
| 6️⃣   | Repeat for each Security Attack (default is 1)         |

### 🦖 Security Digimon Battle

When a Digimon is revealed from Security:

| Outcome                 | Result                                  |
| ----------------------- | --------------------------------------- |
| ✅ Attacker has more DP | Attacker wins; Security Digimon trashed |
| ❌ Security has more DP | Attacker deleted; attack ends           |
| 🤝 Equal DP             | Both are deleted/trashed; attack ends   |

- ⚠️ Security Digimon are NOT regular Digimon
- 🚫 They cannot be targeted by most effects
- 🗑️ They are always trashed after the battle regardless of outcome
- ✨ Their Security Effects still activate

### ⚔️ Attacking Opponent's Digimon

| Step | Action                                    |
| ---- | ----------------------------------------- |
| 1️⃣   | Suspend your attacking Digimon            |
| 2️⃣   | Target an opponent's suspended Digimon    |
| 3️⃣   | Compare DP: higher wins, loser is deleted |
| 4️⃣   | Equal DP: both Digimon are deleted        |

### 🛡️ Blocking

Digimon with **Blocker** can intercept attacks:

1. ⚔️ When opponent attacks, you may suspend a Blocker
2. 🎯 The Blocker becomes the new target
3. ⚙️ Battle is resolved between attacker and Blocker
4. 🔢 Multiple Blockers can be activated, but only the last one battles

### 📊 Security Attack Modifiers

| Modifier                  | Effect                            |
| ------------------------- | --------------------------------- |
| ➕ **Security Attack +X** | Check X additional Security cards |
| ➖ **Security Attack -X** | Check X fewer Security cards      |

- ➕ Effects stack (e.g., +2 and -1 = +1 total)
- 🚫 Cannot go below 0 checks
- ❌ If attacker leaves play mid-attack, remaining checks are cancelled

---

## 📖 Keywords and Abilities

### ⚔️ Combat Keywords

| Keyword         | Effect                                                    |
| --------------- | --------------------------------------------------------- |
| 🛡️ **Blocker**  | Suspend to redirect an attack to this Digimon             |
| 💨 **Rush**     | Can attack the turn it was played                         |
| 🗡️ **Piercing** | When deleting a Digimon in battle, perform security check |
| 🌊 **Jamming**  | Cannot be deleted in battles against Security Digimon     |
| 🔄 **Reboot**   | Unsuspends at the start of opponent's unsuspend phase     |
| ⚡ **Blitz**    | Can attack when opponent has 1+ memory; ends the turn     |

### 🛡️ Defensive Keywords

| Keyword            | Effect                                                     |
| ------------------ | ---------------------------------------------------------- |
| 🛡️ **Blocker**     | Suspend to become the target of an attack                  |
| 🧥 **Armor Purge** | Trash top digivolution card instead of being deleted       |
| 💨 **Evade**       | Suspend this Digimon instead of being deleted              |
| 🏰 **Barrier**     | Trash top Security card instead of being deleted in battle |
| 🐐 **Scapegoat**   | Delete another of your Digimon instead of this one         |

### 🗡️ Offensive Keywords

| Keyword                   | Effect                                                                |
| ------------------------- | --------------------------------------------------------------------- |
| ➕ **Security Attack +X** | Check X additional Security cards when attacking                      |
| 🎯 **Raid**               | May change attack target to opponent's highest DP unsuspended Digimon |
| 💥 **Collision**          | All opponent's Digimon gain Blocker and must block if able            |
| ➡️ **Progress**           | During attack, opponent's effects don't affect this Digimon           |

### ⚡ Triggered Keywords

| Keyword                 | Timing                                                     |
| ----------------------- | ---------------------------------------------------------- |
| 🎮 **On Play**          | When played from hand to Battle Area                       |
| 🔀 **When Digivolving** | When this Digimon digivolves from another                  |
| ⚔️ **When Attacking**   | When this Digimon is declared as an attacker               |
| 💀 **On Deletion**      | When this Digimon is deleted                               |
| ⚡ **Retaliation**      | When deleted in battle, also delete the opponent's Digimon |
| 🌙 **End of Turn**      | At the end of each turn                                    |

### 🛡️ Counter Keywords

| Keyword                | Effect                                                      |
| ---------------------- | ----------------------------------------------------------- |
| 🛡️ **Blocker**         | Can block during opponent's turn (suspend to use)           |
| ⚡ **Blast Digivolve** | Digivolve for free during opponent's turn (ACE)             |
| ⬇️ **De-Digivolve X**  | Return X cards from an opponent's Digimon's sources to hand |

### 🔧 Other Keywords

| Keyword            | Effect                                               |
| ------------------ | ---------------------------------------------------- |
| 🃏 **Draw X**      | Draw X cards from your deck                          |
| 💚 **Recovery +X** | Place X cards from deck to top of Security           |
| 🗑️ **Trash X**     | Send X cards from Security to trash                  |
| ⚠️ **Overflow -X** | When removed from Battle Area, lose X memory (ACE)   |
| 🔗 **Link**        | Attach a Link card sideways to a Digimon for bonuses |

---

## 🏆 Win and Lose Conditions

### ✅ How to Win

| Condition            | Description                                     |
| -------------------- | ----------------------------------------------- |
| ⚔️ **Direct Attack** | Attack opponent when they have 0 Security cards |
| 📚 **Deck Out**      | Opponent cannot draw during their Draw Phase    |
| ✨ **Card Effect**   | Some cards have special win conditions          |

### ❌ How to Lose

| Condition                | Description                                          |
| ------------------------ | ---------------------------------------------------- |
| 💔 **Security Depleted** | Opponent attacks you with 0 Security cards remaining |
| 📚 **Cannot Draw**       | Your deck is empty during your Draw Phase            |
| ✨ **Card Effect**       | Some cards can cause you to lose                     |

### ⚠️ Important Notes

- 🛡️ Reducing Security to 0 does not end the game immediately
- ⚔️ You must be **attacked** with 0 Security to lose
- ✅ The attacking Digimon must complete the attack (not be deleted)
- 🚫 Damage from effects or abilities does not cause game loss

---

## 🏗️ Deck Construction

### 📚 Main Deck Rules

| Rule               | Requirement                                     |
| ------------------ | ----------------------------------------------- |
| 📊 **Deck Size**   | Exactly **50 cards**                            |
| 🔢 **Card Copies** | Maximum **4** of any card (by card number)      |
| 🃏 **Card Types**  | Any combination of Digimon, Tamer, Option cards |

### 🥚 Digi-Egg Deck Rules

| Rule               | Requirement                                    |
| ------------------ | ---------------------------------------------- |
| 📊 **Deck Size**   | **0 to 5 cards** (optional)                    |
| 🔢 **Card Copies** | Maximum **4** of any Digi-Egg (by card number) |
| 🃏 **Card Types**  | Only Digi-Egg cards allowed                    |

### 📋 Important Clarifications

- 🏷️ Cards with the same **name** but different **card numbers** are treated as different cards
- 📝 Example: ST1-03 Agumon and BT1-010 Agumon can each have 4 copies (8 total)
- 🚫 Digi-Egg cards cannot go in the main deck
- 🚫 Regular cards cannot go in the Digi-Egg deck

### 📊 Deck Building Guidelines

| Component         | Suggested Count | Purpose                       |
| ----------------- | --------------- | ----------------------------- |
| 🐣 Lv.3 Rookies   | 10-14           | Early game, digivolution base |
| 🦖 Lv.4 Champions | 8-12            | Mid-game presence             |
| 🐲 Lv.5 Ultimates | 6-10            | Late-game power               |
| 👑 Lv.6+ Megas    | 4-8             | Finishers                     |
| 👤 Tamers         | 2-6             | Support and memory fixing     |
| ⚡ Options        | 4-8             | Removal, draw, utility        |
| 🥚 Digi-Eggs      | 4-5             | Consistent hatching           |

---

## 📋 Quick Reference

### 🏁 Game Start Checklist

| Step | Action                                           |
| ---- | ------------------------------------------------ |
| 1️⃣   | Shuffle main deck and Digi-Egg deck separately   |
| 2️⃣   | Place 5 cards face-down as Security Stack        |
| 3️⃣   | Draw 5 cards for starting hand                   |
| 4️⃣   | Mulligan once if desired (shuffle and draw 5)    |
| 5️⃣   | Set Memory Gauge to 0                            |
| 6️⃣   | Determine first player (first player skips draw) |

### 🔄 Turn Phase Summary

| Phase        | Key Actions                            |
| ------------ | -------------------------------------- |
| 🔄 Unsuspend | All your cards unsuspend               |
| 🃏 Draw      | Draw 1 card (or lose if deck empty)    |
| 🐣 Breeding  | Hatch, Move to field, or skip          |
| ⚔️ Main      | Play cards, digivolve, attack, or pass |

### ⚡ Memory Quick Guide

| Action                             | Memory Effect                         |
| ---------------------------------- | ------------------------------------- |
| 💰 Play/Use a card                 | Move counter by cost paid             |
| ⏭️ Pass turn                       | Counter moves to 3 on opponent's side |
| 🛑 Counter reaches opponent's side | Your turn ends                        |

---

## 📚 Sources

- 🌐 [Official Digimon Card Game Website](https://world.digimoncard.com/)
- 📖 [Official Rules Page](https://world.digimoncard.com/rule/)
- 📚 [Digimon Card Game Wiki (Fandom)](https://digimoncardgame.fandom.com/)
- 🔍 [Wikimon - Digimon Card Game](https://wikimon.net/Digimon_Card_Game)
- 📊 [Digimon Card Meta](https://digimonmeta.com/)
- 🗃️ [DigimonCard.io Database](https://digimoncard.io/)
- 📄 [Official Rule Manual PDF](https://world.digimoncard.com/rule/pdf/manual.pdf)
- 📄 [Official Glossary PDF](https://world.digimoncard.com/rule/pdf/glossary.pdf)
