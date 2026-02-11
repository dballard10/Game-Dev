# Combat

## Core Combat Philosophy

### No One-Shots
**Primary Design Principle:** Avoid one-shot mechanics that instantly eliminate players.

**Reasoning:**
- One-shots remove counterplay opportunities
- Reduces team coordination requirements
- Creates frustrating "first to shoot, first to win" scenarios (CSGO problem)
- Eliminates comeback potential in fights

**Implementation:**
- Health pools should withstand burst damage
- Time-to-kill (TTK) should allow for reaction and team support
- Burst damage combos should require ability combinations, not single shots
- Even high damage abilities should require follow-up

### Combat Pacing

**Goal:** Extended team fights with clear winners, not instant bursts.

**Avoid:**
- ❌ "10-second burst fights" (Overwatch problem)
- ❌ "First shot wins" instant deaths (CSGO problem)
- ❌ Unkillable healing-fests (Overwatch/Marvel Rivals problem)

**Target:**
- ✅ 15-30 second team fights around objectives
- ✅ Clear momentum shifts during fights
- ✅ Counterplay and ability to turn fights
- ✅ Rewards for positioning, coordination, and ability usage

### Melee Combat Considerations

**Open Question:** Should melee attacks/melee characters exist?

**Considerations:**
- Melee characters create interesting close-range dynamics
- Tanks might benefit from melee options
- Risk vs reward: close range = high damage?
- How does melee interact with ranged characters?
- Overwatch has successful melee characters (Reinhardt, Brigitte)
- Need clear counterplay for ranged characters

**If Implemented:**
- Melee should not one-shot (see core philosophy)
- Melee characters need gap closers or durability
- Clear visual telegraphs for melee attacks
- Counterplay through positioning and team support

## Combat Systems

### Damage Types
To be determined based on character design:
- Physical vs Special damage?
- Damage over time vs burst?
- True damage (ignores defenses)?

### Crowd Control
**Importance:** CC creates team fight coordination opportunities

**Types to Consider:**
- Stuns (full lockdown)
- Slows (movement impairment)
- Knockbacks (repositioning)
- Silences (ability denial)
- Roots (movement stop, can still attack)

**Balance Concern:** Too much CC = frustrating. Too little = less coordination.

### Defense and Mitigation

**Health:**
- Base health pools per role (tanks > DPS > supports?)
- Regeneration out of combat?

**Armor/Shields:**
- Armor reduces incoming damage
- Shields block damage completely but temporary
- Different durability for different roles

**Healing:**
- See [Supports.md](../Characters/Supports.md) for detailed healing philosophy
- Critical balance: Enable survival without preventing deaths

## Gunplay and Shooting Mechanics

### Aim Requirements
**Balance:** Skill expression without pure aim-focus

**From Inspirations:**
- CSGO: Too aim-focused, "might as well be an aim trainer"
- Rainbow Six Siege: Good, rewarding gunplay
- Overwatch: Varied aiming requirements across characters

**Our Approach:**
- Multiple aiming profiles across characters:
  - Precision hitcan (rewards aim)
  - Projectile (rewards prediction)
  - Area of effect (rewards positioning)
  - Lock-on (accessible, strategic target selection)
- Not all characters should require perfect aim
- Gunplay should feel satisfying but not be the sole skill factor

### Feedback
- Clear hit confirmation (sound, visual effects)
- Damage numbers?
- Kill feed
- Audio cues for damage taken

## Combat Flow in Matches

### Round Start
- Teams spawn → Navigate to positions
- Early jungle camp contests?
- Positioning around objective

### Mid-Round
- Objective contests
- Team fights around objectives
- Jungle camp captures
- Ability and ultimate usage

### Round End
- Boss damage phase (if objective controlled)
- Final pushes to damage/defend boss
- Clear victory condition reached

## Related Documents
- [Abilities.md](Abilities.md) - Ability design and ultimate mechanics
- [Movement.md](Movement.md) - Movement system and mobility
- [Supports.md](../Characters/Supports.md) - Healing balance
- [Game Modes.md](Game Modes.md) - How combat fits into game modes