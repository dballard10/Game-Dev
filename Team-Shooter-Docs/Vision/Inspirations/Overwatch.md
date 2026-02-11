# Overwatch

## What We Like

### Team Format
- **6v6 Team Based** - Perfect team size for coordination without chaos
- Each player's contribution matters
- Team composition is crucial
- Small enough to feel individual impact, large enough for role diversity

### Balanced Competition
- **No Items** - Always an equal playing field
- **Ults are the only way to gain an advantage** - Skill-based progression within match
- Fair matchups from start to finish
- Victory determined by execution, not gear

### Ability Design
- **Combining Ults and Abilities** - Creates satisfying, coordinated plays
- Team synergy is rewarding
- Outplay potential through ability usage
- Strategic depth beyond shooting

### Objective Variety
- **Multiple objectives:** Control, Hybrid, Capture the flag
- **Best modes were game modes that were both offense and defense in one**
- **Offense & Defense in one are the best** - Constant action, no waiting
- Clear win conditions

### Art and Design
- **Character Models & Design** - Visually distinct, recognizable characters
- **Map Models & Design** - Beautiful, readable environments
- Strong art direction

## What We Don't Like

### Balance Issues
- **Too much healing** - Made securing eliminations frustrating
- **Poorly designed abilities** - Some abilities felt cheap or unfun to play against
- **Not well balanced** - Meta dominated by specific heroes
- **Annoying characters that are too gimmicky** - Some designs prioritized novelty over fun gameplay

### Game Pacing
- **Map design + healing power causes fights to be 10 second bursts instead of drawn out team fights**
- Fights are too short and bursty
- Healing makes it hard to secure eliminations
- Then entire team dies instantly in ult combos
- Unsatisfying combat flow

### Other Issues
- Role queue can create long wait times
- Some heroes feel mandatory in certain situations
- Ultimate economy can dominate match flow
- Solo queue experience varies wildly

## Key Takeaways for Our Game

### What to Adopt
✅ 6v6 team-based format
✅ No items - equal playing field
✅ Combining abilities and ults
✅ Multiple objective types
✅ Offense + Defense in one game mode
✅ Clear visual design and character distinction

### What to Avoid
❌ Over-tuned healing that prevents eliminations
❌ 10-second burst fights with instant team wipes
❌ Gimmicky character designs
❌ Poorly balanced meta that forces specific picks
❌ Abilities that feel cheap or unfun

### Design Goals
- Maintain 6v6 format as core team size
- Keep equal competitive footing (no items/equipment)
- Design team fight pacing carefully:
  - Not too bursty (10-second fights bad)
  - Not too drawn out (healing preventing deaths bad)
  - Find sweet spot: Extended fights with clear winner
- Carefully balance healing power (see [Supports.md](../../Characters/Supports.md))
- Ensure all abilities have clear counterplay
- Test gimmicks thoroughly before including

## Critical Lesson: Healing Balance

The most frequently mentioned issue with Overwatch is healing. This is a critical design constraint for our game:

**The Problem:**
- Too much healing → can't secure kills → frustrating
- Combined with map design → fights too short and bursty
- Healing ultimates can completely negate successful plays

**Our Approach:**
- Limit healing throughput carefully
- Consider healing reduction during combat
- Ensure supports have value beyond pure healing (utility, damage amplification)
- Test healing vs damage balance extensively

See [Supports.md](../../Characters/Supports.md) for detailed support design philosophy.

## Related Concerns
- See [Marvel-Rivals.md](Marvel-Rivals.md) for similar healing issues
- See [Combat.md](../../Core-Systems/Combat.md) for team fight pacing goals
