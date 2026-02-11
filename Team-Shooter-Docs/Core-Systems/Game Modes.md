# Game Modes

## Core Structure

### Round-Based Format

**Incremental Round System:**
- **Best of 5** rounds (first to 3 wins)
- Clean reset between rounds
- Teams switch between attack/defense roles
- Winner of each round goes on attack for the next round

**Between Rounds:**
- Teams can switch characters
- Brief strategy/planning phase
- Full reset of map state
- Ultimate charge resets (TBD)

**During Rounds:**
- No character switching
- Committed to current team composition
- Must adapt with current tools

### Win Conditions

**Can vote to forfeit (FF)** - If team agrees match is unwinnable

**Round Victory:**
- Determined by objective completion
- Boss damage percentage (if applicable)
- Time limits per mode

**Match Victory:**
- First team to win 3 rounds wins the match
- No draws - sudden death/overtime if needed?

### Core Gameplay Loop

1. **Start Neutral** - Both teams begin on equal footing
2. **Compete for Objective** - Fight for control of central objective
3. **Leverage Advantage** - Use objective control to progress win condition
4. **Enemy Counterplay** - Opposing team tries to reclaim objective
5. **Victory/Defeat** - Round ends with clear winner

## Planned Game Modes

### RIFT

**Status:** Concept phase

**Potential Concept:**
- 3-lane MOBA-style structure
- Jungle camps between lanes
- Central objective control
- Team fights around objective to damage boss

**Design Goals:**
- Encourage team fights, not split pushing
- Fast rotations between lanes
- Clear victory conditions

### PAYLOAD

**Status:** Concept phase

**Inspiration:** Overwatch Payload, but adapted to our round system

**Potential Concept:**
- Moving objective that teams push/defend
- Offense pushes payload forward
- Defense prevents payload progress
- Distance pushed determines round winner

**Adaptations for Our Game:**
- How does jungle camp system integrate?
- Boss damage instead of checkpoint capture?
- Round-based: Reset payload position each round?

### ASSAULT

**Status:** Concept phase

**Potential Concept:**
- Attack/Defense mode
- Attacking team must capture points
- Defending team prevents capture
- Multiple objectives in sequence

**Key Feature:**
- Offense AND defense happen simultaneously (not separate phases)
- Both teams have offensive and defensive objectives?

### DOMINATION

**Status:** Concept phase

**Inspiration:** Control-point modes from various games

**Potential Concept:**
- Multiple control points on map
- Teams fight to hold majority of points
- Points accumulate score over time
- First to threshold wins

**Adaptations for Our Game:**
- How do jungle camps affect point control?
- Integration with boss damage system?
- 3-lane structure compatibility?

## Shared Game Mode Features

### 6v6 Team Format
All modes built around 6v6 team composition

### Objective-Focused
All modes emphasize objective control over pure elimination

**"Offense & Defense in One"** - Best modes from Overwatch
- Both teams have things to attack AND defend simultaneously
- No waiting for your turn to be on offense
- Constant action and meaningful decisions

### Jungle Camps

**Integration:** All modes include jungle camp mechanics
- Camps spawn at specific intervals
- Defeating camps grants team AI allies
- Camp types: Tank, Healer, Damage, Mage, Objective
- Creates strategic side objectives during matches

### Variable Modifiers

**"Different game modes (1-3) with different modifiers that slightly change decision making/game flow (every game different)"**

**Potential Modifiers:**
- Faster/slower jungle camp spawns
- Different objective layouts
- Modified ability cooldowns
- Environmental changes
- Buff/debuff zones on map

**Goal:** Keep each match feeling fresh and require strategic adaptation

### No Mirror Matching
Teams cannot select the same character
- Encourages diverse team compositions
- Ensures visual clarity (no two identical characters)
- Forces strategic adaptation

## Design Priorities

### From Inspirations

**What to Include:**
- ✅ Round-based structure (CSGO)
- ✅ Clean reset at the half (CSGO)
- ✅ Offense + Defense in one (Overwatch)
- ✅ Multiple objective types (Overwatch)
- ✅ Strategic objectives and jungle control (League of Legends)

**What to Avoid:**
- ❌ Split pushing (League of Legends)
- ❌ Modes that separate offense and defense into different phases
- ❌ Overly long matches (keep rounds concise)
- ❌ Repetitive strategies that dominate specific modes (Rainbow Six Siege)

## Open Questions

1. **Mode Count:** How many modes at launch?
   - Start with 1-2 polished modes vs 4 unpolished?

2. **Mode Selection:** Rotation, choice, or both?
   - Ranked: Fixed rotation or banning system?
   - Casual: Player choice?

3. **Boss System Integration:**
   - Does every mode use boss damage as win condition?
   - Or do different modes have different victory conditions?

4. **Respawn Mechanics:**
   - Do players respawn during rounds?
   - Wave-based respawns?
   - Eliminated for the round (Rainbow Six Siege style)?

5. **Round Length:**
   - Target round duration: 3-5 minutes?
   - Total match time: 15-25 minutes?

## Related Documents
- [Combat.md](Combat.md) - Combat pacing within modes
- [Layout.md](../Maps/Layout.md) - Map structure for modes
- [Objective-Type.md](../Maps/Objective-Type.md) - Objective mechanics
- [Core-Fantasy.md](../Vision/Core-Fantasy.md) - Overall game vision
