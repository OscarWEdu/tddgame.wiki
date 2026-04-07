Setup consists of determining order of play, issuing armies to players, and allocating the territories on the board among players, who place one or more armies on each one they own. At the beginning of a player's turn, they receive reinforcement armies proportional to the number of territories held, bonus armies for holding whole continents, and additional armies for turning in matched sets of territory cards obtained by conquering new territories. The player may then attack, move their armies, or pass.

On a player's turn, after they have placed their reinforcements, they may choose to attack territories adjacent to theirs which are occupied by enemy armies. A territory is adjacent if it is connected visibly by land, or by a "[sea-lane](https://en.wikipedia.org/wiki/Sea-lane)". Attacks are decided by dice rolls, with the attacker or defender losing a specified number of armies per roll. When attacking, a battle may continue until the attacker decides to stop attacking, the attacker has no more armies with which to attack, or the defender has lost their last army at the defending territory, at which point the attacker takes over the territory by moving armies onto it and draws a territory card for that turn.

At the end of a player's turn, they may move armies from one of their territories to another "connected" territory. A player is eliminated from the game when they have lost their last territory. The player that defeated them receive the defeated player's territory cards, if any. The victor is the last player remaining when all other players have been eliminated. There are special rules for two-player games: the territories are divided between the two players and a neutral army during setup. In play, the neutral army only plays defense when attacked, never attacks or moves armies, and does not have a turn like an active player. If the neutral army is eliminated, the game continues under normal rules.

Some editions have rules variants regarding how armies or territories are allocated during setup or how armies may be moved at the end of a turn. There are also variations in the tokens representing armies that do not affect play. European editions assign each player a secret mission, and the game goes until one player completes their mission rather than conquers the world. Different editions have differing numbers of such missions. The Italian edition uses a different number of dice in battle. Themed variants have different map configurations and substantially different rules.

### 1. Game Objective
The objective of the game is to eliminate all other players by conquering all territories on the map.

---

### 2. Game Entities

#### Players
* 2–6 players
* Each player controls:
* * A set of territories
* * A pool of armies
* * A set of cards(depricated)
* * Gold system(need to be implemented)

#### Missions
* Each player gets their own random mission at the very beginning.
* The mission is a condition for the player's victory
* Example:
* * Eliminate Blue player
* * Concur North America and Africa

#### Territories
* The map is divided into connected territories
* Each territory:
* * Has exactly one owner
* * Contains a number of armies (≥1)
* * Is connected to specific neighboring territories
#### Adjacency
* Adjacency defines valid movement and attacks
* Two territories are adjacent if they are directly connected on the map

#### Types of Connections
* Connections may be:
* * Land connections (shared borders)
* * Sea connections (across water)

#### 👉 Important:
* There is no gameplay difference between land and sea connections
* Both are treated identically for:
* * Attacking
* * Movement (fortification)
* Example:
* * Alaska <-> Kamchatka (connected across ocean)

#### Continents
Territories are grouped into continents
Controlling all territories in a continent grants bonus armies

---

### 3. Game Setup
* All territories are distributed among players
* Each territory starts with 1 army
* Remaining armies are distributed among players based on player count
* Turn order is determined

---

### 4. Turn Structure

Each turn consists of three phases:
1. Reinforcement
2. Attack (optional)
3. Fortification (optional)


---


### 5. Reinforcement Phase

At the start of a turn, a player receives armies based on:

#### Territory Control
* Reinforcements = floor(number_of_territories / 3)
* Minimum reinforcement = 3 armies

#### Continent Bonus
* Additional armies are granted for each fully controlled continent

#### Card Trade (optional)
* Players may trade valid card sets for bonus armies
* Bonus value increases progressively with each trade

---

### 6. Attack Phase

A player may attack zero or more times during their turn.

#### Attack Conditions
* Attacking territory must have at least 2 armies
* Target must be an adjacent enemy territory

#### Combat Rules
* Attacker rolls 1–3 dice (max = armies - 1)
* Defender rolls 1–2 dice (max = armies)
* Dice are compared from highest to lowest:
* * For each comparison:
* * * Lower value loses 1 army

#### Territory Capture
* If defender loses all armies:
* * Attacker captures the territory
* * Attacker must move at least 1 army into it

---

### 7. Card System (deprecated)

#### Gaining Cards
* If a player captures at least one territory during their turn:
* They receive 1 card at end of turn

#### Card Types
* Cards correspond to territory types (e.g., infantry, cavalry, artillery)

#### Trading Cards
* Valid sets (e.g., 3 of a kind or mixed set) can be traded for armies
* Trade values increase over time

---

### 8. Fortification Phase
* A player may move armies between two connected territories
* Rules:
* * Must be owned by the same player
* * Must be connected via owned territories
* * At least 1 army must remain in the source
* * Only one fortification move per turn

---

### 9. Player Elimination
* A player is eliminated when they lose all territories
* The attacker:
* * Takes all cards from the eliminated player

---

### 10. Missions

////

---

### 11. Victory Condition
* The game ends when any of the players completes their mission, or when one player controls all territories
* That player is the winner