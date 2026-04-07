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
```score = WPM - mistakes```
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
* Small difference → 1 army lost
* Medium difference → 2 armies lost
* Large difference → 3 armies lost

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
* * Reduced score
* * Or automatic loss (configurable)

---

### 10. Fairness Rules
* Both players receive identical text
* Text difficulty is normalized
* External assistance should be prevented (if competitive mode)

---

### 11. Game Modes (Optional)

Real-Time Mode
* Both players type simultaneously

Turn-Based Mode
* Players type one after another
* Results compared after both complete

⸻

### 12. Victory Impact
* Winning a typing battle:
* * Removes defender armies
* * May result in territory capture
* Losing:
* * Attacker loses armies
