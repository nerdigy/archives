# ⚔️ Flesh and Blood Rules Guide

A comprehensive guide to Flesh and Blood TCG gameplay, deck construction, and game mechanics.

---

## 📑 Table of Contents

1. [Overview](#overview)
2. [Card Anatomy](#card-anatomy)
3. [Card Types](#card-types)
4. [Card Rarity](#card-rarity)
5. [Pitch System](#pitch-system)
6. [Heroes and Classes](#heroes-and-classes)
7. [Game Zones](#game-zones)
8. [Turn Structure](#turn-structure)
9. [Combat Chain](#combat-chain)
10. [Keywords and Abilities](#keywords-and-abilities)
11. [Win and Lose Conditions](#win-and-lose-conditions)
12. [Deck Construction](#deck-construction)
13. [Formats](#formats)

---

## 🎮 Overview

Flesh and Blood (FAB) is a competitive trading card game developed by Legend Story Studios, set in the world of Rathe. Players take on the role of powerful heroes engaged in tactical combat, using weapons, equipment, and action cards to defeat their opponents.

### 🏁 Basic Game Setup

- Each player starts with a **hero card** in play
- Heroes have a **life total** (20 in Blitz, 40 in Classic Constructed)
- Heroes have an **intellect** value that determines hand size
- Players equip **weapons** and **equipment** before the game begins
- Players draw cards equal to their hero's intellect to start

### ✨ What Makes FAB Unique

- 🔄 Cards serve **multiple purposes**: attack, defense, or resources
- 💪 Heroes start at **full strength** and weaken over time
- 🛡️ Equipment and weapons begin **in play**, not in the deck
- 💎 The **pitch system** creates dynamic resource management
- 🎯 Every card can block, creating constant tactical decisions

---

## 🃏 Card Anatomy

### 📐 Card Layout

```
┌─────────────────────────────────┐
│ [Pitch Value]    [Resource Cost]│
├─────────────────────────────────┤
│                                 │
│         [Card Art]              │
│                                 │
├─────────────────────────────────┤
│ [Card Name]                     │
│ [Card Type / Subtype]           │
├─────────────────────────────────┤
│ [Card Text / Abilities]         │
│                                 │
├─────────────────────────────────┤
│ [Power]              [Defense]  │
│              [Rarity Symbol]    │
└─────────────────────────────────┘
```

### 🔑 Key Components

| Component         | Location     | Description                                        |
| ----------------- | ------------ | -------------------------------------------------- |
| **Pitch Value**   | Top-left     | Colored strip indicating resource generation (1-3) |
| **Resource Cost** | Top-right    | Number of resources required to play the card      |
| **Card Name**     | Center       | Identifies the card                                |
| **Card Type**     | Below name   | Action, Attack, Instant, Equipment, etc.           |
| **Card Text**     | Text box     | Abilities and effects                              |
| **Power**         | Bottom-left  | Attack damage dealt (attack cards only)            |
| **Defense**       | Bottom-right | Defensive value when blocking                      |
| **Rarity**        | Bottom       | Colored symbol indicating rarity                   |

### 🧮 The Rule of 8

Flesh and Blood cards are designed around a value formula:

```
Card Value = (Power + Defense + Pitch) - Cost = 8
```

**Example**: Brutal Assault (1) costs 2, has 6 power, 3 defense, and pitches for 1:

- (6 + 3 + 1) - 2 = 8

---

## 📦 Card Types

### 📚 Deck Cards

Cards that can be included in your deck:

| Type                     | Description                                                |
| ------------------------ | ---------------------------------------------------------- |
| ⚔️ **Attack Action**     | Primary damage dealers; require action point to play       |
| 🎭 **Non-Attack Action** | Actions without attacking (buffs, draw, tokens)            |
| 💥 **Attack Reaction**   | Boost attacks during reaction step; no action point needed |
| 🛡️ **Defense Reaction**  | Mitigate damage during reaction step; costs resources      |
| ⚡ **Instant**           | Playable anytime; no action point needed; no defense value |

### 🏟️ Arena Cards

Cards that start in play, not in your deck:

| Type             | Description                                                       |
| ---------------- | ----------------------------------------------------------------- |
| 👤 **Hero**      | Your character; defines class, life total, and intellect          |
| 🗡️ **Weapon**    | One 2-handed or two 1-handed; can attack without action cards     |
| 🛡️ **Equipment** | Armor for head, chest, arms, and legs; provides defense/abilities |

### 📋 Card Type Details

#### ⚔️ Attack Action Cards

The most common card type. These are how you deal damage to opponents.

- Require an **action point** to play
- Have **power** (damage dealt) and **defense** (blocking value)
- Many have **Go Again** to continue your turn

#### 🎭 Non-Attack Action Cards

Actions that don't involve attacking directly.

- Require an **action point** to play
- Provide buffs, card draw, tokens, or other effects
- Can set up powerful attack turns

#### 💥 Attack Reactions

Played during the reaction step of combat.

- **No action point** required
- Played **after** the defender has declared blocks
- Increase attack power or add effects
- Go to graveyard after resolving

#### 🛡️ Defense Reactions

The defender's response during combat.

- **No action point** required but **costs resources**
- Only defense card type that can be played from **arsenal**
- Provides additional defense value
- Can disrupt attacker's plans

#### ⚡ Instants

Special cards playable at almost any time.

- **No action point** required
- Can be played on **either player's turn**
- Wide range of effects (draw, disruption, life gain)
- **No defense value** - cannot be used to block

---

## 💎 Card Rarity

Rarity is indicated by a colored symbol on the bottom of the card.

### 📊 Rarity Tiers

| Rarity           | Symbol Color | Pull Rate (approx.)     |
| ---------------- | ------------ | ----------------------- |
| ⚪ **Common**    | Grey (C)     | Multiple per pack       |
| 🔵 **Rare**      | Blue (R)     | 1-2 per pack            |
| 🔴 **Majestic**  | Red (M)      | 1 per 12 packs          |
| 🟠 **Legendary** | Orange (L)   | 1 per 96 packs          |
| 🟡 **Fabled**    | Gold (F)     | 1 per 960 packs         |
| 🟣 **Marvel**    | Purple       | Varies (Cold Foil only) |

### ✨ Special Printings

| Type                | Description                                             |
| ------------------- | ------------------------------------------------------- |
| 🌈 **Rainbow Foil** | Traditional holographic foil; available at all rarities |
| 🥶 **Cold Foil**    | Premium silver effect; typically weapons and equipment  |
| 🖼️ **Extended Art** | Full-art versions of select cards                       |

### 📦 Booster Pack Structure

- 🎴 1 double-sided token
- ⚪ 4 Generic Commons
- ⚪ 7 Class Commons
- 🔵 1 Rare (guaranteed)
- 🔵+ 1 Rare or higher slot

---

## 💰 Pitch System

The pitch system is Flesh and Blood's unique resource mechanic. Cards are "pitched" (placed in the pitch zone) to generate resources.

### 🎨 Pitch Values

| Card Color    | Pitch Value | Typical Characteristics     |
| ------------- | ----------- | --------------------------- |
| 🔴 **Red**    | 1 resource  | Highest power, lowest pitch |
| 🟡 **Yellow** | 2 resources | Balanced power and pitch    |
| 🔵 **Blue**   | 3 resources | Lowest power, highest pitch |

### ⚙️ How Pitching Works

1. To pay a card's resource cost, pitch cards from your hand
2. Pitched cards go to the **Pitch Zone** face-up
3. Resources generated must equal or exceed the cost
4. Excess resources are lost (no "mana pool")
5. At end of turn, pitch zone cards go to **bottom of deck**

### 🧠 Pitch Strategy

- 🔴 **Red cards**: Play aggressively; low pitch but high damage
- 🔵 **Blue cards**: Fuel expensive plays; pitch now, use later
- 🟡 **Yellow cards**: Flexible middle ground
- ⚖️ **Pitch ratios**: Decks typically balance colors based on strategy

### 📝 Important Notes

- 🛡️ Defending is **free** - you don't pitch to block
- 💰 Only **playing cards** and **activating abilities** cost resources
- 📚 Pitch order matters - cards return to deck bottom in chosen order

---

## 🦸 Heroes and Classes

### ⚔️ Classes

Flesh and Blood features distinct classes, each with unique playstyles:

| Class                | Playstyle                                         | Key Mechanics                     |
| -------------------- | ------------------------------------------------- | --------------------------------- |
| ⚔️ **Warrior**       | Weapon-focused combat; getting past defenses      | Weapons, attack modification      |
| 💪 **Brute**         | Raw power and intimidation; overwhelming attacks  | Intimidate, 6+ power attacks      |
| 🥷 **Ninja**         | Combo-oriented; attack chains and patterns        | Combo, Go Again chains            |
| 🏹 **Ranger**        | Bow and arrow specialist; arsenal manipulation    | Arrows, Aim, arsenal play         |
| ⚡ **Runeblade**     | Hybrid physical and arcane damage                 | Runechants, Arcane damage         |
| 🛡️ **Guardian**      | Defensive tank; outlasting opponents              | High defense, Crush               |
| 🔧 **Mechanologist** | Item and boost synergies; mechanical augmentation | Boost, Items, Mechanologist cards |
| 🧙 **Wizard**        | Pure arcane damage; spell-focused                 | Arcane damage, Kano's instant     |
| 🎭 **Illusionist**   | Deception and phantom attacks                     | Phantasm, Auras                   |
| 🗡️ **Assassin**      | Disruption and incremental advantage              | Stealth, Contract, deck burning   |
| 🏴‍☠️ **Pirate**        | High seas plundering; resource manipulation       | Plunder, Coins                    |
| 💀 **Necromancer**   | Death and undead synergies                        | Corpses, Graveyard interaction    |

### 🌟 Talents

Talents represent regional magical abilities that enhance class identity:

| Talent           | Theme                          | Key Mechanics                  |
| ---------------- | ------------------------------ | ------------------------------ |
| 🌑 **Shadow**    | Darkness and the banished zone | Banish interaction, Blood Debt |
| ☀️ **Light**     | Divine radiance and protection | Soul, charge abilities         |
| ❄️ **Ice**       | Frost control and tempo        | Frostbite, Freeze effects      |
| 🌍 **Earth**     | Steadfast defense and nature   | Seismic Surge, defense bonuses |
| ⚡ **Lightning** | Speed and chain attacks        | Go Again synergy, fast attacks |
| 🌀 **Elemental** | Fusion of natural forces       | Fuse, multi-element synergies  |
| 🐉 **Draconic**  | Draconic power and aggression  | Phoenix Flame, wide attacks    |

### 📊 Hero Statistics

| Stat              | Description                              |
| ----------------- | ---------------------------------------- |
| ❤️ **Life Total** | Starting health (20 Blitz / 40 Classic)  |
| 🧠 **Intellect**  | Cards drawn at end of turn (typically 4) |
| 🎭 **Class**      | Determines which cards can be included   |
| ✨ **Talent**     | Additional card pool access (if any)     |

### 👶 Young vs Adult Heroes

| Type         | Format              | Life Total | Description                     |
| ------------ | ------------------- | ---------- | ------------------------------- |
| 👶 **Young** | Blitz               | 20         | Simpler abilities, faster games |
| 🧔 **Adult** | Classic Constructed | 40         | Complex abilities, full power   |

---

## 🗺️ Game Zones

Flesh and Blood has 15 different zones organized into public and private areas.

### 🏟️ The Arena (Public)

Zones visible to all players where permanents exist:

| Zone             | Contents                                          |
| ---------------- | ------------------------------------------------- |
| 👤 **Hero**      | Your hero card                                    |
| 🎩 **Head**      | Head equipment slot                               |
| 👕 **Chest**     | Chest equipment slot                              |
| 💪 **Arms**      | Arms equipment slot                               |
| 🦵 **Legs**      | Legs equipment slot                               |
| 🗡️ **Weapon**    | Two weapon zones (2x one-handed or 1x two-handed) |
| ✨ **Permanent** | Auras, items, and other permanents (shared zone)  |

### ⚔️ Combat Zone (Public, Shared)

| Zone                | Description                                            |
| ------------------- | ------------------------------------------------------ |
| ⛓️ **Combat Chain** | Where attacks and defenses are played during combat    |
| 📚 **Stack**        | Where triggered abilities and instants wait to resolve |

### 🔒 Private Zones

| Zone           | Visibility | Description                               |
| -------------- | ---------- | ----------------------------------------- |
| ✋ **Hand**    | Owner only | Cards available to play                   |
| 📚 **Deck**    | Hidden     | Draw pile; face-down, ordered             |
| 🎯 **Arsenal** | Owner only | One face-down card saved for future turns |

### 🌐 Other Zones (Public)

| Zone             | Description                                         |
| ---------------- | --------------------------------------------------- |
| 💰 **Pitch**     | Cards pitched for resources this turn               |
| ⚰️ **Graveyard** | Destroyed, discarded, or resolved cards             |
| 🚫 **Banished**  | Removed cards; some effects interact with this zone |

### 📜 Zone Rules

- 🎯 **Arsenal**: Holds one card face-down; can only be played (not pitched or blocked with), except defense reactions
- 💰 **Pitch Zone**: Cards return to bottom of deck at end of turn
- 🚫 **Banished Zone**: Like a second graveyard; some cards have effects when banished

---

## ⏱️ Turn Structure

Each turn follows three phases:

### 1️⃣ Start Phase

- "At the beginning of your turn" effects trigger
- Automatic effects resolve (no cards can be played)
- Any start-of-turn maintenance occurs

### 2️⃣ Action Phase

The main phase where gameplay happens:

1. **Gain 1 Action Point** ⭐
2. **Take Actions** (in any order, while you have action points):
   - Play an action card (costs 1 action point)
   - Activate a weapon or ability
   - Continue combat chain with Go Again
3. **Pass** when out of action points or choosing to end

### 3️⃣ End Phase

1. Pitch zone cards return to **bottom of deck** (you choose order)
2. Optionally place **one card** from hand face-down in arsenal
3. **Draw cards** until you have cards equal to your hero's intellect

### ⭐ Action Points

| Source           | Action Points Gained |
| ---------------- | -------------------- |
| 🏁 Start of turn | 1                    |
| 🔄 Go Again      | 1 (after resolution) |
| 🃏 Card effects  | Varies               |

### 📝 Important Notes

- ❌ Unused action points are **lost** at end of turn
- ✅ You can have **multiple action points** from Go Again
- 🆓 Defending is **free** - no action point required
- 🆓 Attack/Defense reactions don't require action points

---

## ⛓️ Combat Chain

Combat is the core of Flesh and Blood. The combat chain represents the flow of attacks and defenses.

### 📋 Combat Chain Steps

Each attack on the chain goes through these steps:

#### 1️⃣ Layer Step

- Attacker plays an attack action or activates a weapon
- The attack becomes a **chain link** on the combat chain
- If the chain was empty, it **opens**

#### 2️⃣ Attack Step

- Attack's "when this attacks" abilities trigger
- Both players can play instants

#### 3️⃣ Defend Step

- Defender may block with cards from hand (free action)
- Defender may block with equipment (may have costs)
- Defense values are totaled
- Equipment used to block may be destroyed or weakened

#### 4️⃣ Reaction Step

Combat reactions alternate between players:

| Order | Player   | Can Play                  |
| ----- | -------- | ------------------------- |
| 1️⃣    | Attacker | Attack Reactions          |
| 2️⃣    | Defender | Defense Reactions         |
| 3️⃣    | Attacker | Attack Reactions          |
| ...   | ...      | Continues until both pass |

- 💥 Attack reactions boost attack power or add effects
- 🛡️ Defense reactions add defense or disrupt the attack
- 🤝 This cycle continues until **both players pass** in succession

#### 5️⃣ Damage Step

- Compare **total attack power** vs **total defense**
- If attack > defense, excess deals damage to defending hero
- "When this hits" effects trigger if damage was dealt
- "On hit" effects resolve

#### 6️⃣ Resolution Step

- If attacker has **Go Again**, they gain 1 action point
- Chain link resolves and goes to appropriate zones
- If attacker has action points and attacks, continue chain
- Otherwise, combat chain **closes**

### 📝 Chain Link Example

```
Chain Link 1: Attack Action (5 power) ⚔️
    → Defender blocks with 2 cards (3 + 2 = 5 defense) 🛡️
    → Attacker plays Attack Reaction (+2 power = 7 total) 💥
    → Defender plays Defense Reaction (+2 defense = 7 total) 🛡️
    → Both pass ✋
    → 7 attack vs 7 defense = 0 damage
    → Attack has Go Again → Attacker gains action point 🔄

Chain Link 2: Second Attack Action (4 power) ⚔️
    → And so on...
```

### 🔚 Combat Chain Closing

The combat chain closes when:

- ❌ The attacker has no action points remaining
- ✋ The attacker chooses not to continue
- 🃏 A card effect closes the chain

---

## 🏷️ Keywords and Abilities

### ⚔️ Combat Keywords

| Keyword           | Effect                                                        |
| ----------------- | ------------------------------------------------------------- |
| 🔄 **Go Again**   | Gain 1 action point after this resolves                       |
| 👊 **Dominate**   | Defending hero can't defend with more than 1 card from hand   |
| 😱 **Intimidate** | Target banishes a random card from hand; returns at end phase |
| 💥 **Crush**      | If this deals 4+ damage, trigger the Crush effect             |
| 🌊 **Overwhelm**  | Excess damage is dealt as arcane damage (ignores armor)       |
| 🎯 **Piercing**   | This attack cannot be defended by equipment                   |

### 🛡️ Defensive Keywords

| Keyword                 | Effect                                                           |
| ----------------------- | ---------------------------------------------------------------- |
| 🔮 **Arcane Barrier X** | Pay X resources to prevent X arcane damage                       |
| 💔 **Blade Break**      | If you defend with this, destroy it at end of combat chain       |
| 🔨 **Temper**           | Put -1 counter after defending; destroy when counters reach zero |
| ⚠️ **Battleworn**       | Enters play with -1 counter; has Temper                          |

### 💥 Attack Modifiers

| Keyword         | Effect                                                         |
| --------------- | -------------------------------------------------------------- |
| 🔗 **Combo**    | Bonus effect if the previous chain link was a specified attack |
| 🚀 **Boost**    | Banish top of deck; if Mechanologist, this gains Go Again      |
| 👻 **Phantasm** | If defended by a non-Illusionist 6+ power card, destroy this   |

### 📦 Resource Keywords

| Keyword       | Effect                                                    |
| ------------- | --------------------------------------------------------- |
| 👁️ **Opt X**  | Look at top X cards; put any on bottom in any order       |
| 🔃 **Reload** | If arsenal is empty, put top of deck face-down in arsenal |

### 💫 Damage Types

| Type            | Description                                                        |
| --------------- | ------------------------------------------------------------------ |
| 👊 **Physical** | Standard damage; can be blocked by defense values                  |
| 🔮 **Arcane**   | Magical damage; ignores defense values, only Arcane Barrier blocks |

### 🎭 Class-Specific Keywords

| Keyword           | Class     | Effect                                           |
| ----------------- | --------- | ------------------------------------------------ |
| ⚔️ **Reprise**    | Warrior   | Bonus if opponent defended with a card from hand |
| 💢 **Rupture**    | Brute     | Deals additional damage through certain means    |
| 🩸 **Blood Debt** | Shadow    | While banished, lose 1 life at end phase         |
| ⚡ **Charge**     | Light     | Build up soul for powerful abilities             |
| ❄️ **Frostbite**  | Ice       | Token that makes cards cost 1 more to play       |
| ✨ **Runechant**  | Runeblade | Aura that deals 1 arcane when you attack         |

### 🏗️ Deck Building Keywords

| Keyword               | Effect                                    |
| --------------------- | ----------------------------------------- |
| 🌟 **Legendary**      | Only 1 copy allowed in deck               |
| 🎯 **Specialization** | Can only be included if hero name matches |

---

## 🏆 Win and Lose Conditions

### ✅ How to Win

| Condition                         | Description                                  |
| --------------------------------- | -------------------------------------------- |
| ☠️ **Reduce opponent to 0 life**  | Primary win condition                        |
| 📚 **Opponent cannot draw**       | If deck is empty when drawing, they lose     |
| ⏰ **Time limit (timed matches)** | Player with most life wins when time expires |

### ❌ How to Lose

| Condition                        | Description                       |
| -------------------------------- | --------------------------------- |
| 💀 **Life reaches 0**            | Most common loss condition        |
| 📚 **Cannot draw when required** | Empty deck at draw step           |
| 🃏 **Card effects**              | Some cards can cause instant loss |

### ❤️ Life Totals by Format

| Format                     | Starting Life |
| -------------------------- | ------------- |
| ⚡ **Blitz**               | 20            |
| 🏛️ **Classic Constructed** | 40            |
| 👑 **Living Legend**       | 40            |

---

## 🏗️ Deck Construction

### 🏛️ Classic Constructed

The primary competitive format:

| Rule                 | Requirement                                |
| -------------------- | ------------------------------------------ |
| 👤 **Hero**          | 1 Adult (non-young) hero                   |
| 📦 **Card Pool**     | 80 cards total (weapons, equipment, deck)  |
| 📚 **Minimum Deck**  | 60 cards                                   |
| 🔢 **Card Copies**   | Up to 3 of each unique card (name + color) |
| ❤️ **Starting Life** | 40                                         |

### ⚡ Blitz

Fast-paced format with singleton deck building:

| Rule                 | Requirement                               |
| -------------------- | ----------------------------------------- |
| 👤 **Hero**          | 1 Young hero                              |
| 📦 **Card Pool**     | 52 cards total (weapons, equipment, deck) |
| 📚 **Deck Size**     | 40 cards (chosen from pool each game)     |
| 1️⃣ **Card Copies**   | Only 1 of each card                       |
| ❤️ **Starting Life** | 20                                        |

### 🛡️ Equipment Selection

| Slot          | Quantity | Notes                                |
| ------------- | -------- | ------------------------------------ |
| 🎩 **Head**   | 1        | Typically provides Arcane Barrier    |
| 👕 **Chest**  | 1        | Often has defense value and ability  |
| 💪 **Arms**   | 1        | May have on-hit or defensive effects |
| 🦵 **Legs**   | 1        | Often provides Go Again or movement  |
| 🗡️ **Weapon** | 1-2      | 2x one-handed OR 1x two-handed       |

### ✅ Card Legality

- 🎭 Cards must match your hero's **class** (or be Generic)
- ✨ Cards with **Talent** must match your hero's talent
- 🎯 **Specialization** cards require matching hero name
- 📋 Check official banned/restricted lists for each format

### 🎨 Pitch Ratio Guidelines

| Archetype     | 🔴 Red | 🟡 Yellow | 🔵 Blue | Strategy                  |
| ------------- | ------ | --------- | ------- | ------------------------- |
| 🔥 Aggressive | 60-70% | 20-30%    | 10-15%  | High damage, low cost     |
| ⚖️ Midrange   | 40-50% | 30-40%    | 20-30%  | Balanced approach         |
| 🎯 Control    | 20-30% | 30-40%    | 40-50%  | Resource-heavy, big turns |

---

## 🎯 Formats

### 🏛️ Constructed Formats

| Format                     | Deck Size     | Card Pool      | Life | Description                 |
| -------------------------- | ------------- | -------------- | ---- | --------------------------- |
| 🏛️ **Classic Constructed** | 60+ (80 pool) | Standard legal | 40   | Premier competitive format  |
| ⚡ **Blitz**               | 40 (52 pool)  | Standard legal | 20   | Fast games, singleton build |
| 👑 **Living Legend**       | 60+ (80 pool) | All cards      | 40   | Retired heroes legal        |

### 📋 Format Details

#### 🏛️ Classic Constructed

- 🏆 Premier competitive format
- 🧔 Adult heroes only
- 📦 80-card pool, 60-card minimum deck
- 3️⃣ Up to 3 copies of each card
- 🗡️ Weapon and equipment chosen from pool each game

#### ⚡ Blitz

- 🌱 Beginner-friendly, faster games
- 👶 Young heroes only
- 📦 52-card pool, 40-card deck
- 1️⃣ **Singleton**: Only 1 copy of each card
- 🎓 Great for learning and casual play

#### 👑 Living Legend

- 🏆 Heroes that have "retired" from Classic Constructed
- 📚 All cards ever printed are legal
- 🏛️ Same structure as Classic Constructed
- ⭐ Where dominant heroes go after achieving Living Legend status

### 📦 Limited Formats

| Format        | Description                                          |
| ------------- | ---------------------------------------------------- |
| 📦 **Sealed** | Open packs, build 30-card deck + equipment from pool |
| 🔄 **Draft**  | Pick cards from rotating packs, build 30-card deck   |

### 🔄 Rotation and Bans

- 📅 Cards rotate based on Legend Story Studios announcements
- 👑 Living Legend system retires dominant heroes
- 🚫 Banned and restricted lists maintained per format
- 🔍 Check official sources for current legality

---

## 📋 Quick Reference

### ✅ Game Setup Checklist

| Step | Action                                       |
| ---- | -------------------------------------------- |
| 1️⃣   | Place hero card in hero zone                 |
| 2️⃣   | Equip weapon(s) in weapon zone(s)            |
| 3️⃣   | Equip armor in head, chest, arms, legs zones |
| 4️⃣   | Shuffle deck and place face-down             |
| 5️⃣   | Draw cards equal to hero's intellect         |
| 6️⃣   | Determine first player randomly              |

### ⏱️ Turn Summary

| Phase         | Actions                                                 |
| ------------- | ------------------------------------------------------- |
| 🏁 **Start**  | Resolve start-of-turn triggers                          |
| ⚔️ **Action** | Gain 1 AP; play cards, attack, use abilities            |
| 🔚 **End**    | Pitch to deck bottom; arsenal a card; draw to intellect |

### ⚔️ Combat Summary

| Step          | What Happens                                  |
| ------------- | --------------------------------------------- |
| 1️⃣ Layer      | Attacker plays attack or uses weapon          |
| 2️⃣ Attack     | "When attacks" triggers; instants playable    |
| 3️⃣ Defend     | Defender blocks with cards and/or equipment   |
| 4️⃣ Reaction   | Attack reactions → Defense reactions → repeat |
| 5️⃣ Damage     | Compare power vs defense; deal excess to hero |
| 6️⃣ Resolution | Go Again triggers; chain continues or closes  |

### 🎨 Pitch Quick Reference

| Color     | Pitch | Power | Typical Use         |
| --------- | ----- | ----- | ------------------- |
| 🔴 Red    | 1     | High  | Play for damage     |
| 🟡 Yellow | 2     | Mid   | Flexible            |
| 🔵 Blue   | 3     | Low   | Pitch for resources |

### 💰 Common Costs

| Action              | Cost                  |
| ------------------- | --------------------- |
| ⚔️ Play action card | 1 action point + cost |
| 🛡️ Block from hand  | Free                  |
| 💥 Attack reaction  | Resources only        |
| 🛡️ Defense reaction | Resources only        |
| ⚡ Instant          | Resources only        |
| 🗡️ Activate weapon  | Usually resources     |

---

## 📚 Sources

- 🌐 [Official Flesh and Blood Website](https://fabtcg.com/)
- 📜 [FAB Rules and Policy Center](https://rules.fabtcg.com/en/)
- 🎓 [Learn to Play - Official Tutorial](https://fabtcg.com/learn-to-play/)
- 📖 [Comprehensive Rules Document](https://fabtcg.com/rules-and-policy-center/comprehensive-rules/)
- 📝 [Star City Games - How to Play FAB](https://articles.starcitygames.com/flesh-and-blood/how-to-play-flesh-and-blood-2/)
- 🎯 [TCGPlayer - Formats of Flesh and Blood](https://www.tcgplayer.com/content/article/The-Formats-of-Flesh-and-Blood/c8c993bb-fb9f-47b4-8cbe-4d0e3d7a81de/)
- 📰 [The Rathe Times - Player Guides](https://rathetimes.com/pages/player-guides)
- 📚 [Flesh and Blood Wiki](https://flesh-and-blood.fandom.com/)
- 🃏 [Cards Realm - FAB Guides](https://fab.cardsrealm.com/)
