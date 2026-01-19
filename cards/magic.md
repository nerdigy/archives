# 🧙‍♂️ Magic: The Gathering Rules Guide ✨

A comprehensive guide to Magic: The Gathering gameplay and deck construction rules.

---

## 📑 Table of Contents

1. [📖 Overview](#overview)
2. [🃏 Parts of a Card](#parts-of-a-card)
3. [📜 Card Types](#card-types)
4. [🌈 Mana and Colors](#mana-and-colors)
5. [🗺️ Game Zones](#game-zones)
6. [⏱️ Turn Structure](#turn-structure)
7. [📚 The Stack and Priority](#the-stack-and-priority)
8. [⚔️ Combat](#combat)
9. [🔑 Keyword Abilities](#keyword-abilities)
10. [🏆 Win and Lose Conditions](#win-and-lose-conditions)
11. [🔄 Mulligan Rules](#mulligan-rules)
12. [🏗️ Deck Construction](#deck-construction)
13. [🎯 Formats](#formats)

---

## 📖 Overview

Magic: The Gathering is a strategic trading card game where players take on the role of powerful wizards, known as **Planeswalkers**, who wield spells, summon creatures, and command artifacts to defeat their opponents.

### 🎮 Basic Game Setup

- ❤️ Each player starts with **20 life** (40 in Commander)
- 🃏 Players draw an initial hand of **seven cards**
- 🔄 Players may mulligan if unsatisfied with their hand
- ⏭️ The first player in a two-player game does not draw on their first turn

---

## 🃏 Parts of a Card

### Card Layout

```
┌─────────────────────────────────┐
│ [Name]              [Mana Cost] │
├─────────────────────────────────┤
│                                 │
│         [Illustration]          │
│                                 │
├─────────────────────────────────┤
│ [Type Line]     [Set Symbol]    │
├─────────────────────────────────┤
│                                 │
│ [Rules Text / Oracle Text]      │
│                                 │
│ [Flavor Text in italics]        │
│                                 │
├─────────────────────────────────┤
│ [Collector Info]      [P/T]     │
└─────────────────────────────────┘
```

### 🔑 Key Components

| Component                | Description                                                     |
| ------------------------ | --------------------------------------------------------------- |
| 📛 **Name**              | Identifies the card; rules reference cards by name              |
| 💎 **Mana Cost**         | Symbols showing what mana is required to cast the spell         |
| 🏷️ **Type Line**         | Shows card type, subtypes, and supertypes                       |
| 📜 **Rules Text**        | The card's abilities and effects (Oracle text is authoritative) |
| ✨ **Flavor Text**       | Italicized lore text with no gameplay effect                    |
| ⚔️ **Power/Toughness**   | Combat stats for creatures (bottom right)                       |
| 💠 **Loyalty**           | Starting loyalty for planeswalkers (bottom right)               |
| 🎴 **Expansion Symbol**  | Indicates which set the card is from                            |

### 🏷️ Supertypes

- 🌍 **Basic** - Can have any number in deck (for lands)
- 👑 **Legendary** - Only one with the same name can be controlled
- ❄️ **Snow** - Interacts with snow-related abilities

---

## 📜 Card Types

### 🏛️ Permanent Types

Cards that stay on the battlefield after being played:

| Type                 | Description                                                       |
| -------------------- | ----------------------------------------------------------------- |
| 🐉 **Creature**      | Has power and toughness; can attack and block                     |
| ⚙️ **Artifact**      | Typically colorless; represents objects and devices               |
| ✨ **Enchantment**   | Ongoing magical effects; some attach to other permanents (Auras)  |
| 🌍 **Land**          | Produces mana; one can be played per turn (doesn't use the stack) |
| 🧙 **Planeswalker**  | Powerful allies with loyalty abilities; can be attacked           |
| ⚔️ **Battle**        | Permanents that enter under an opponent's control (newer type)    |

### ⚡ Non-Permanent Types

Cards that go to the graveyard after resolving:

| Type            | Description                                                     |
| --------------- | --------------------------------------------------------------- |
| ⚡ **Instant**  | Can be cast any time you have priority                          |
| 📖 **Sorcery**  | Can only be cast during your main phase when the stack is empty |

### 🔀 Multi-Type Cards

Cards can have multiple types (e.g., "Artifact Creature," "Enchantment Land"). Such cards combine the aspects of all their types.

---

## 🌈 Mana and Colors

### The Five Colors

| Color        | Symbol | Basic Land | Philosophy                           |
| ------------ | ------ | ---------- | ------------------------------------ |
| ☀️ **White** | W      | Plains     | Order, law, protection, community    |
| 💧 **Blue**  | U      | Island     | Knowledge, reason, trickery, control |
| 💀 **Black** | B      | Swamp      | Power, ambition, death, selfishness  |
| 🔥 **Red**   | R      | Mountain   | Freedom, emotion, chaos, impulse     |
| 🌲 **Green** | G      | Forest     | Nature, growth, instinct, strength   |

### ◇ Colorless Mana

- ⬜ **Colorless (C)** is not a color but a type of mana
- 🏜️ Produced by **Wastes** (basic land) and various other sources
- ◇ Some cards specifically require colorless mana (indicated by ◇)

### 🔢 Generic vs. Colorless

- 🔢 **Generic mana cost** (numbers like {3}) can be paid with any type of mana
- ◇ **Colorless mana** (◇) is a specific type of mana, not a cost category
- ✅ Colorless mana can pay generic costs, but generic costs don't require colorless

---

## 🗺️ Game Zones

There are **seven main zones** in Magic:

### 🔒 Private Zones

| Zone            | Description                                            |
| --------------- | ------------------------------------------------------ |
| 📚 **Library**  | Your deck; cards are face-down and in a specific order |
| ✋ **Hand**     | Cards you've drawn; hidden from opponents (usually)    |

### 👁️ Public Zones

| Zone                 | Description                                               |
| -------------------- | --------------------------------------------------------- |
| 🏟️ **Battlefield**   | Where permanents exist; shared by all players             |
| 🪦 **Graveyard**      | Your discard pile; cards are face-up and ordered          |
| 📚 **Stack**         | Where spells and abilities wait to resolve                |
| 🚪 **Exile**         | Removed cards; often used for temporary effects           |
| 👑 **Command Zone**  | Special zone for commanders, emblems, and similar objects |

### 📋 Zone Rules

- 🔄 Objects changing zones become new objects with no memory of previous existence
- 📊 Library, graveyard, and stack maintain a specific order
- 👤 Each player has their own library, hand, and graveyard

---

## ⏱️ Turn Structure

A turn consists of **five phases**, further divided into steps:

### 1️⃣ Beginning Phase

| Step           | What Happens                                                 |
| -------------- | ------------------------------------------------------------ |
| 🔄 **Untap**   | Untap all your permanents; no player gets priority           |
| ⬆️ **Upkeep** | "At the beginning of your upkeep" triggers happen            |
| 🃏 **Draw**    | Draw one card (mandatory); first player skips this on turn 1 |

### 2️⃣ First Main Phase (Pre-Combat)

- 🌍 Play lands (one per turn, unless effects allow more)
- 🎴 Cast creatures, sorceries, artifacts, enchantments, planeswalkers
- ⚡ Activate abilities
- 📍 Main phases are the only time you can play lands

### 3️⃣ Combat Phase

| Step                        | What Happens                                                      |
| --------------------------- | ----------------------------------------------------------------- |
| 🚩 **Beginning of Combat**  | "At the beginning of combat" triggers                             |
| 🗡️ **Declare Attackers**    | Choose which creatures attack and their targets                   |
| 🛡️ **Declare Blockers**     | Defending player assigns blockers                                 |
| 💥 **Combat Damage**        | Damage is dealt simultaneously (two steps if first strike exists) |
| 🏁 **End of Combat**        | "At end of combat" triggers; damage wears off at end of turn      |

⏭️ _If no attackers are declared, the declare blockers and combat damage steps are skipped._

### 4️⃣ Second Main Phase (Post-Combat)

- 🔁 Same rules as the first main phase
- 🛡️ Good for playing creatures after combat (they can block next turn)

### 5️⃣ Ending Phase

| Step             | What Happens                                                                                     |
| ---------------- | ------------------------------------------------------------------------------------------------ |
| 🌙 **End Step**  | "At the beginning of the end step" triggers                                                      |
| 🧹 **Cleanup**   | Discard down to maximum hand size (usually 7); damage wears off; "until end of turn" effects end |

---

## 📚 The Stack and Priority

### 🎯 Priority

**Priority** is the right to cast spells, activate abilities, or take special actions.

- 👆 The **active player** (whose turn it is) receives priority first in each step/phase
- ➡️ After taking an action (or choosing not to), priority passes to the next player
- ✅ When all players pass priority in succession with an empty stack, the phase/step ends
- ⚡ When all players pass with something on the stack, the top item resolves

### ⏰ Casting Restrictions

| Card Type        | When You Can Cast                                              |
| ---------------- | -------------------------------------------------------------- |
| ⚡ Instant       | Any time you have priority                                     |
| 📖 Sorcery       | Your main phase, when the stack is empty and you have priority |
| 🎴 Other spells  | Your main phase, when the stack is empty and you have priority |

### 📚 The Stack

The stack is where spells and abilities wait before resolving.

**🔑 Key Rules:**

- 📊 **Last In, First Out (LIFO)**: The most recent addition resolves first
- 🔄 Players can respond to anything on the stack before it resolves
- ➕ Multiple spells/abilities can be added before any resolve

### ✅ What Uses the Stack

| ✅ Uses the Stack                | ❌ Does NOT Use the Stack                |
| -------------------------------- | ---------------------------------------- |
| 🎴 Casting spells                | 🌍 Playing lands                         |
| ⚡ Activated abilities (non-mana)| 💎 Mana abilities                        |
| 🎯 Triggered abilities           | 🔀 Special actions (turning face-up morphs) |

### ✋ Holding Priority

You can explicitly "hold priority" to add multiple items to the stack before passing priority to opponents.

---

## ⚔️ Combat

### 🔄 Combat Phase Flow

1. 🚩 **Beginning of Combat**: Last chance to tap/remove attackers before attacks
2. 🗡️ **Declare Attackers**: Choose attacking creatures (they tap unless they have vigilance)
3. 🛡️ **Declare Blockers**: Defending player assigns blockers
4. 💥 **Combat Damage**: Damage is assigned and dealt
5. 🏁 **End of Combat**: Cleanup for combat-related effects

### 🗡️ Attacking Rules

- 🔓 Only untapped creatures can attack (unless an effect allows otherwise)
- 🎯 Creatures attack players or planeswalkers, not other creatures
- 🔄 Attacking causes creatures to tap (unless they have vigilance)
- 😴 Creatures cannot attack the turn they enter the battlefield (summoning sickness) unless they have haste

### 🛡️ Blocking Rules

- 🔓 Any untapped creature can block
- 👥 Multiple creatures can block a single attacker
- 1️⃣ One creature can only block one attacker (unless it has special abilities)
- ✅ Blocking does not cause creatures to tap

### 💥 Combat Damage

- ⚔️ Attacking creatures deal damage equal to their power
- 🔄 Blocked creatures deal damage to their blockers (and vice versa)
- 🎯 Unblocked creatures deal damage to the player/planeswalker they attacked
- 🦶 Creatures with **trample** deal excess damage to the defending player

### ⚡ First Strike and Double Strike

When creatures with first strike or double strike are in combat:

1. 1️⃣ **First Combat Damage Step**: Only creatures with first strike or double strike deal damage
2. 2️⃣ **Second Combat Damage Step**: Remaining creatures deal damage (plus double strike creatures again)

💀 _If a creature dies in the first damage step, it doesn't deal damage in the second._

---

## 🔑 Keyword Abilities

### ⭐ Evergreen Keywords (Always Used)

| Keyword                | Effect                                                                    |
| ---------------------- | ------------------------------------------------------------------------- |
| 🕊️ **Flying**          | Can only be blocked by creatures with flying or reach                     |
| 🌲 **Reach**           | Can block creatures with flying                                           |
| ⚡ **First Strike**    | Deals combat damage before creatures without first strike                 |
| ⚡⚡ **Double Strike** | Deals combat damage in both the first strike and normal damage steps      |
| ☠️ **Deathtouch**      | Any damage dealt to a creature is lethal                                  |
| ❤️‍🩹 **Lifelink**       | Damage dealt also gains you that much life                                |
| 👁️ **Vigilance**       | Attacking doesn't cause this creature to tap                              |
| 💨 **Haste**           | Can attack and tap the turn it enters the battlefield                     |
| 🦶 **Trample**         | Excess combat damage is dealt to the defending player/planeswalker        |
| 👥 **Menace**          | Can only be blocked by two or more creatures                              |
| 🛡️ **Hexproof**        | Cannot be targeted by opponents' spells or abilities                      |
| 💎 **Indestructible**  | Cannot be destroyed by damage or "destroy" effects                        |
| ⚡ **Flash**           | Can be cast any time you could cast an instant                            |
| 🏰 **Defender**        | Cannot attack                                                             |
| 🛡️ **Ward [cost]**     | When targeted by an opponent, counter that spell unless they pay the cost |

### 🛡️ Protection

**Protection from [quality]** prevents:

- 💥 **D**amage from sources with that quality
- 🔗 **E**nchanting/Equipping by permanents with that quality
- 🚫 **B**locking by creatures with that quality
- 🎯 **T**argeting by spells/abilities with that quality

📝 _(Remember: DEBT)_

---

## 🏆 Win and Lose Conditions

### ❌ Ways to Lose

| Condition                          | Description                                  |
| ---------------------------------- | -------------------------------------------- |
| 💔 **Life at 0 or less**           | Most common loss condition                   |
| 📚 **Drawing from empty library**  | If you must draw and cannot, you lose        |
| ☠️ **10+ Poison Counters**         | Accumulated from infect/toxic/proliferate    |
| 👑 **21+ Commander Damage**        | In Commander, from a single commander        |
| 🎴 **Card Effects**                | Some cards explicitly cause a player to lose |
| 🏳️ **Concession**                 | You can concede at any time                  |

### ✅ Ways to Win

| Condition              | Description                              |
| ---------------------- | ---------------------------------------- |
| 💀 **Opponent loses**  | When all opponents have lost             |
| 🎴 **Card Effects**    | Some cards have alternate win conditions |

### ⚠️ Special Rules

- 🤝 If a player would win and lose simultaneously, they lose
- 🛡️ "You can't lose the game" effects prevent normal loss conditions
- 🚫 "Opponents can't win" effects prevent alternate win conditions

---

## 🔄 Mulligan Rules

Magic uses the **London Mulligan** (since Core Set 2020):

### 📋 Process

1. 🃏 Draw 7 cards
2. 🤔 Decide to keep or mulligan
3. 🔄 If you mulligan: shuffle hand into library, draw 7 new cards
4. 🔁 Repeat until satisfied
5. ⬇️ When keeping: put X cards from hand on bottom of library (X = number of mulligans taken)

### 📝 Example

- ✅ Keep opening 7: Start with 7 cards
- 1️⃣ Mulligan once, keep: Draw 7, put 1 on bottom, start with 6
- 2️⃣ Mulligan twice, keep: Draw 7, put 2 on bottom, start with 5

### 👥 Multiplayer Exception

In Commander and other multiplayer formats, your **first mulligan is free** 🆓 (you don't put a card on bottom).

---

## 🏗️ Deck Construction

### 📋 General Constructed Rules

| Rule                      | Description                                |
| ------------------------- | ------------------------------------------ |
| 📊 **Minimum deck size**  | 60 cards (99+1 commander in Commander)     |
| ♾️ **Maximum deck size**  | No limit                                   |
| 📦 **Sideboard**          | Up to 15 cards                             |
| 🔢 **Card copies**        | Maximum 4 of any card (except basic lands) |

### ⚠️ Card Limit Exceptions

- 🌍 **Basic lands**: Any number allowed
- 📜 **Cards that say so**: e.g., Relentless Rats, Shadowborn Apostle
- 👑 **Commander**: Only 1 of each card (singleton format)

### 📐 General Guidelines

- 🌍 **Lands**: Typically 20-25 in a 60-card deck (35-40 in Commander)
- 🎴 **Spells**: 35-40 in a 60-card deck
- 📈 **Mana curve**: Balance cheap and expensive spells

---

## 🎯 Formats

### 🏟️ Constructed Formats

| Format           | Deck Size  | Card Pool                 | Special Rules                      |
| ---------------- | ---------- | ------------------------- | ---------------------------------- |
| 🔄 **Standard**  | 60 minimum | Last ~3 years of sets     | Rotates annually                   |
| 🗺️ **Pioneer**   | 60 minimum | Return to Ravnica forward | No rotation                        |
| ⚙️ **Modern**    | 60 minimum | 8th Edition forward       | No rotation                        |
| 📜 **Legacy**    | 60 minimum | All sets                  | Powerful cards banned              |
| 🏛️ **Vintage**   | 60 minimum | All sets                  | Most cards legal (some restricted) |
| 💰 **Pauper**    | 60 minimum | Commons only              | Budget-friendly                    |

### 👑 Commander (EDH)

| Rule                     | Description                                     |
| ------------------------ | ----------------------------------------------- |
| 📊 **Deck size**         | Exactly 100 cards (including commander)         |
| 👑 **Commander**         | A legendary creature that leads your deck       |
| 🎨 **Color identity**    | All cards must match commander's color identity |
| 1️⃣ **Singleton**         | Only one copy of each card (except basic lands) |
| ❤️ **Starting life**     | 40                                              |
| ⚔️ **Commander damage**  | 21 combat damage from one commander = loss      |
| 🏛️ **Command zone**      | Commander starts here; can be cast from here    |
| 💰 **Commander tax**     | Costs {2} more each time cast from command zone |
| 👥 **Multiplayer**       | Typically 4 players in free-for-all             |

### 🎨 Color Identity

A card's color identity includes:

- 💎 Colors in its mana cost
- 📜 Colors in its rules text (mana symbols)
- 🎨 Colors from color indicators

📝 _Reminder text and color words (like "Protection from black") don't count._

### 📦 Limited Formats

| Format          | Description                                      |
| --------------- | ------------------------------------------------ |
| 📦 **Sealed**   | Build 40-card deck from 6 booster packs          |
| 🔄 **Draft**    | Pick cards from passed packs, build 40-card deck |

---

## ⚡ Quick Reference

### ⚙️ State-Based Actions (Checked Constantly)

- 💀 Creature with 0 or less toughness dies
- ☠️ Creature with lethal damage marked on it dies
- 💔 Player with 0 or less life loses
- ☠️ Player with 10+ poison counters loses
- 💠 Planeswalker with 0 loyalty is put into graveyard
- 👑 Legendary rule: If you control 2+ legendaries with same name, choose one to keep
- 🔗 Aura not attached to legal permanent goes to graveyard
- ✨ Token in a zone other than battlefield ceases to exist

### ⏰ Common Timing Windows

| When                              | What You Can Do                   |
| --------------------------------- | --------------------------------- |
| ⚡ Any time you have priority     | Cast instants, activate abilities |
| 🏠 Your main phase (empty stack)  | Cast any spell, play lands        |
| 🗡️ Declare attackers step         | Last chance to tap attackers      |
| 🛡️ Declare blockers step          | Last chance to remove blockers    |

---

## 📚 Sources

- 🌐 [Official Magic: The Gathering Rules](https://magic.wizards.com/en/rules)
- 📖 [MTG Wiki - Comprehensive Rules](https://mtg.fandom.com/wiki/Comprehensive_Rules)
- 📖 [MTG Wiki - Turn Structure](https://mtg.fandom.com/wiki/Turn_structure)
- 📖 [MTG Wiki - Commander Format](<https://mtg.fandom.com/wiki/Commander_(format)>)
- 👑 [Official Commander Rules](https://mtgcommander.net/index.php/rules/)
- 📊 [Draftsim - MTG Guides](https://draftsim.com/)
- 🗞️ [Star City Games - How to Play MTG](https://articles.starcitygames.com/)
