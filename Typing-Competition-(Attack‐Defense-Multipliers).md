### 1. Objective

The typing system replaces dice-based combat by determining battle outcomes based on player typing performance.
* Faster and more accurate typing increases chances of winning
* Each battle is resolved through a typing challenge instead of randomness

---

### 2. Core Concepts

#### Typing Challenge
* A short text prompt presented to both players
* Players must type the text as accurately and quickly as possible

#### Performance Metrics

Each player’s result is measured using:
* Speed (WPM) — words per minute
* Accuracy (%) — percentage of correct characters

---

### 3. Battle Trigger

A typing battle is initiated when:
* One player attacks another territory
* Both attacker and defender enter the typing challenge

---

### 4. Battle Flow
1. Typing challenge is generated
2. Both players receive the same text
3. Players type simultaneously (or sequentially, depending on mode)
4. Results are calculated
5. Winner is determined
6. Armies are adjusted based on outcome

---

### 5. Scoring System

Each player receives a score based on performance:

#### Base Formula
* Score = f(speed, mistakes)

Example: 
```score = WPM - mistakes * PenaltyConstant```
#### Rules
* Accuracy directly impacts final score (penalizes mistakes)
* Low accuracy significantly reduces effectiveness
* A minimum accuracy threshold may be enforced

---

### 6. Winner Determination
* Player with higher score wins the battle round
* If scores are equal:
* * Defender wins

---

### 7. Army Impact(Nice to have)

Example mapping:
* Small difference → 1 army lost (Attacker/Defender)
* Large difference → 3 armies lost (Attacker) / 2 armies lost (Defender)

---

### 8. Multi-Round Battles(Nice to have)
* A single attack may consist of multiple rounds
* Each round = one typing challenge
* Battle continues until:
* * Attacker stops
* * Defender loses all armies

---

### 9. Constraints
* Players must complete the typing challenge within a time limit
* Incomplete input results in:
* * automatic loss

---

### 10. Fairness Rules
* Both players receive identical text
* External assistance should be prevented

---

### 11. Victory Impact
#### Attack:
* * Winning a typing battle:
* * * Removes losers troops
* * * May result in territory capture
* * Losing a typing battle:
* * * the attacker loses troop based on "Army Impact"

#### Defend:
* * Winning a typing battle:
* * * Removes losers troops
* * Losing a typing battle:
* * * the defender loses troop based on "Army Impact"
