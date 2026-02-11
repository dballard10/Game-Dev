# Objective Type

## Primary Objective: Boss Damage System

**From Design Description:**
**"Capture the objective, you can deal damage to the boss when you own the objective. The other team is trying to take the objective so you have to defend them while taking out the boss."**

### Core Mechanic

**Objective Control → Boss Damage:**
1. Teams fight for control of central objective
2. Controlling team gains ability to damage enemy Boss
3. Non-controlling team tries to reclaim objective
4. **"Rewards are given based on percentage done to the boss"**

**Win Condition:**
- Reduce enemy Boss health to zero
- Or deal more Boss damage than enemy team by round end

### Offense & Defense Simultaneously

**From Overwatch Inspiration:**
**"Offense & Defense in one are the best"**

**Implementation:**
- Both teams attack (enemy Boss) AND defend (their own Boss) simultaneously
- Controlling objective = attacking
- Reclaiming objective = defending
- No separate attack/defense phases
- Constant action and meaningful decisions

## Jungle Camps as Secondary Objectives

**"Jungle camps - when you defeat them they become part of your team"**

### Camp Types

**"Different types of camps: tank, healer, damage, mage, and objective"**

1. **Tank Camps:**
   - AI tank ally joins team
   - Provides frontline presence
   - Helps control space during objectives

2. **Healer Camps:**
   - AI healer ally
   - Sustains team during extended fights
   - Enables longer objective contests

3. **Damage Camps:**
   - AI DPS ally
   - Adds damage pressure
   - Helps secure eliminations

4. **Mage Camps:**
   - AI caster ally
   - Area damage and control
   - Zone control around objectives

5. **Objective Camps:**
   - Specifically helps with objective capture/control
   - Perhaps increases Boss damage rate?
   - Accelerates objective progress

### Strategic Value

**Jungle Camp Decision-Making:**
- Contest objective directly OR secure jungle camps first?
- Risk vs reward: Camps provide advantage but take time
- Teams must split focus between objective and camps
- Camps create dynamic team fight scenarios (6v6 becomes 6+camps vs 6+camps)

**Balance Consideration:**
- Camps should be impactful but not overwhelming
- Clearing enemy camps should be viable
- Duration: Persist until killed or round ends?

## Mini Objectives

**"Mini Objectives"**

**Potential Examples:**
- Control points that provide buffs
- Destructible barriers blocking paths
- Vision control points (if fog of war system)
- Power-up spawns
- Shield generators

**Purpose:**
- Create additional strategic decisions
- Prevent single-focus gameplay
- Reward map control
- Add variety within game modes

**Balance:**
- Don't distract from primary objective
- Should enhance rather than replace main gameplay
- Quick to contest (10-30 seconds?)

## Objective Contest Mechanics

### Capture/Control System

**Capture Method Options:**

1. **King of the Hill Style:**
   - Stand in zone to capture
   - Contested when both teams present
   - Captured when one team controls

2. **Progress-Based:**
   - Capture percentage increases over time
   - Can be reversed by enemy team
   - Encourages sustained control

3. **Instant Flip:**
   - Eliminating all enemies captures
   - Fast-paced, elimination-focused
   - Rewards aggressive play

**Decision needed:** Which system fits our game best?

### Boss Damage Rate

**When Objective Controlled:**
- Automatic Boss damage over time?
- Team must actively damage Boss?
- Percentage-based progress

**Balancing Factors:**
- Damage rate determines round length
- Too fast = objective control decides everything
- Too slow = objective feels low-impact
- Target: 2-3 objective captures to win round?

### Rewards and Progression

**"Rewards are given based on percentage done to the boss"**

**Percentage-Based Rewards:**
- Incremental rewards for partial Boss damage
- Teams get something even if they lose objective
- Encourages fighting even when behind
- Potential: Buffs, advantages for next round?

**Comeback Mechanics:**
- Losing team should have comeback potential
- But winning team should feel advantage
- Balance momentum vs fairness

## Objective Variety Across Game Modes

### RIFT
- Central objective: Boss damage point
- Jungle camps: Strategic resource gathering
- 3-lane control affects objective access

### PAYLOAD
- Moving objective: Payload damages Boss while progressing
- Jungle camps: Support payload push/defense
- Linear progression with side objectives

### ASSAULT
- Sequential objectives: Multiple capture points
- Each point allows Boss damage when held
- Jungle camps: Support point captures
- Progression through map

### DOMINATION
- Multiple control points: Each generates Boss damage
- Majority control = faster Boss damage
- Jungle camps: Help maintain point control
- Distributed objectives prevent single-point stalemates

## Design Principles

### Encourage Team Fighting

**Primary Goal:** Objectives should pull teams together

**How:**
- Central, visible objective locations
- Rewards require team coordination
- Solo play cannot capture objectives efficiently
- Team fights are the primary interaction

**Avoid:**
- Split pushing (League problem)
- Backcapping without fighting
- Stealth captures
- Solo carry potential

### Clear Win Conditions

**Players Should Always Know:**
- Which team is winning
- How much Boss damage dealt/remaining
- Objective control status
- What they need to do to win

**Visual Feedback:**
- Boss health bars (both teams)
- Objective control indicators
- Progress meters
- Score/percentage displays

### Multiple Paths to Victory

**Viable Strategies:**
- Aggressive objective rush
- Jungle camp accumulation first
- Defensive counter-play
- Ultimate timing for objective pushes

**Avoid:**
- Single optimal strategy
- Repetitive approaches (Rainbow Six Siege problem)
- Forced playstyles
- Meta-dominance

## Integration with Core Systems

### Round-Based Structure

**Between Rounds:**
- Boss health resets
- Objective state resets
- Jungle camps respawn
- Fresh start each round

**Within Rounds:**
- Objective state persists
- Boss damage accumulates
- Jungle camps can be recaptured
- Victory when Boss defeated or round timer expires

### Team Coordination

**Objective Play Requires:**
- Tank to create space on objective
- DPS to pressure enemies and deal damage
- Support to sustain team during contest
- All roles have clear function

**Ultimate Economy:**
- Saving ults for objective pushes
- Counter-ulting enemy objective attempts
- Coordinated ultimate combos on objective

## Open Questions

1. **Boss Damage Method:**
   - Automatic over time when holding objective?
   - Active damage requirement (team shoots Boss)?
   - Hybrid system?

2. **Jungle Camp Duration:**
   - Permanent until killed?
   - Timed duration?
   - Until objective lost?

3. **Objective Count:**
   - Single central objective (KOTH style)?
   - Multiple objectives (variety per mode)?
   - How many per map?

4. **Capture Speed:**
   - How long to capture objective (5-15 seconds)?
   - Number of players affects speed?
   - Instant capture or progress-based?

5. **Objective Spawn Timing:**
   - Available from round start?
   - Spawns after delay?
   - Multiple objective phases per round?

6. **Respawn and Objectives:**
   - Can eliminated players respawn during objective contests?
   - Wave-based respawns?
   - No respawns (round elimination)?

## Related Documents
- [Game Modes.md](../Core-Systems/Game Modes.md) - Mode-specific objective implementations
- [Layout.md](Layout.md) - Objective placement on maps
- [Combat.md](../Core-Systems/Combat.md) - Team fights around objectives
- [Economy.md](../Core-Systems/Economy.md) - Jungle camps as economy
- [Core-Fantasy.md](../Vision/Core-Fantasy.md) - Objective-focused gameplay vision