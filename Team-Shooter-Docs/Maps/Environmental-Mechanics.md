# Environmental Mechanics

## Reconnaissance Systems

### Vision and Information Warfare

**From Rainbow Six Siege Inspiration:**
**"Cameras/drones allow for better recon to make camping somewhat more difficult"**

**Purpose:**
- Gather information about enemy positions
- Counter defensive camping strategies
- Reward proactive information gathering
- Create team coordination opportunities

**Potential Systems:**

1. **Camera System:**
   - Fixed cameras at key positions
   - Teams can hack/use enemy cameras?
   - Provide vision on minimap
   - Destructible by enemies

2. **Drone/Scout System:**
   - Deployable reconnaissance tools
   - Remote controlled or autonomous?
   - Limited duration or permanent?
   - Character ability or universal tool?

3. **Vision Abilities:**
   - Character abilities that reveal enemies
   - Support role utility
   - Wallhacks, sonar, tracking
   - Limited duration, cooldown-based

**Integration with Minimap:**
- Revealed enemies shown on minimap
- Duration of revelation
- Team-wide information sharing
- Counter-play: Destroying recon tools

### Fog of War Consideration

**"Perma vision?"** - Open question

**With Fog of War:**
- Recon systems are crucial
- Vision control becomes strategic layer
- Supports have vision utility value
- More complex, higher skill ceiling

**With Permanent Vision:**
- Recon systems less important
- Focus on execution over information
- Simpler, more accessible
- Less strategic depth

**Decision Impact:**
- Affects support character design
- Affects jungle camp contest strategies
- Affects flanking viability
- Complexity vs accessibility trade-off

## Environmental Hazards

### Potential Hazards

**Damage Zones:**
- Areas that damage players over time
- Forces movement and positioning
- Creates dynamic objective zones
- Can shift during match?

**Falling/Pitfall Areas:**
- Instant elimination if fallen
- Encourages positioning awareness
- Knockback abilities gain value
- Map edge boundaries

**Environmental Triggers:**
- Doors, gates, barriers
- Activated by players or automatically
- Create dynamic pathing
- Potential for griefing?

**Balance Consideration:**
- Hazards should enhance gameplay, not frustrate
- Clear visual warnings
- Counterplay and avoidance possible
- Test for feels-bad moments

### Dynamic Map Elements

**Moving Platforms:**
- Create timing challenges
- Change map flow over time
- Add variety to repeated matches
- Complexity vs simplicity trade-off

**Destructible Cover:**
- Cover can be destroyed by damage
- Creates evolving battlefield
- Rewards focus fire
- Technical complexity

**Weather/Time of Day:**
- Visual variety
- Potential gameplay effects (visibility?)
- Cosmetic vs mechanical changes

**Status:** Mostly open questions - need design exploration

## Map Design Impact on Combat Pacing

### From Overwatch Criticism

**Problem Identified:**
**"Map design + healing power causes fights to be 10 second bursts instead of drawn out team fights"**

**Root Causes:**
- Tight chokepoints create burst scenarios
- Limited engagement space
- Healing creates binary win/loss (team wipe or full heal)
- Objective zones too small

**Our Solutions:**

1. **Larger Objective Zones:**
   - More space for extended fights
   - Room for flanking and repositioning
   - Avoid single chokepoint dependencies

2. **Multiple Approach Angles:**
   - Prevent single chokepoint dominance
   - Allow teams to spread out
   - Create sustained combat scenarios

3. **Balanced Healing:**
   - See [Supports.md](../Characters/Supports.md)
   - Don't over-tune healing
   - Allow eliminations without instant team wipes

4. **Cover Distribution:**
   - Cover within objective zones
   - Enables sustained fights with repositioning
   - Prevents instant team wipes

**Goal:** 15-30 second team fights with clear victors, not 10-second bursts

## Interactive Map Elements

### Objective-Specific Elements

**Boss Entity:**
- Visible on map?
- Can be targeted/damaged directly?
- Or abstract health bar?
- Visual feedback for damage

**Jungle Camps:**
- Visible camp locations
- Clear visual states (available, captured, depleted)
- AI camp behavior when captured
- Pathing and positioning

**Capture Zones:**
- Clear boundaries
- Visual feedback for control progress
- Contested state indicators
- Team color coding

### Utility Elements

**Health Packs:**
- Fixed locations for healing?
- Or no health packs (rely on supports)?
- Respawn timing if they exist
- Contestable resources

**Ammo Resupply:**
- Infinite ammo or limited?
- Resupply stations?
- Or ability cooldown-based combat only?

**Buff Zones:**
- Temporary power-ups
- Damage boost, speed boost, shield
- Contestable mini-objectives
- Respawn timing

**Decision Needed:** Which elements to include?
- Balance strategic depth vs simplicity
- Support role value affected
- Match pacing affected

## Sound Design and Audio Cues

### Environmental Audio

**Footsteps:**
- Audible to enemies?
- Different surfaces = different sounds?
- Crouching quieter?
- Information warfare element

**Objective Audio:**
- Clear sounds for objective capture
- Directional audio for jungle camps
- Audio cues for important events
- Team communication via sound

**Ability Audio:**
- Ultimate voice lines (Overwatch style)
- Ability cast sounds
- Directional audio for enemy abilities
- Counterplay through sound

### Accessibility

- Visual indicators for hearing-impaired
- Audio sliders for different categories
- Subtitle/caption systems
- Colorblind modes

## Accessibility Features

### Visual Clarity

**Team Distinction:**
- Clear color coding
- Outline systems for allies/enemies
- Colorblind-friendly options
- Customizable UI

**Ability Telegraphs:**
- Clear visual indicators for dangerous abilities
- Area of effect previews
- Obvious danger zones
- Consistent visual language

**Environmental Readability:**
- Clear paths and boundaries
- Obvious interactive elements
- Distinct objective zones
- Unambiguous layouts

### Quality of Life

**Ping System:**
- Communication without voice chat
- Objective pings
- Enemy pings
- Strategy pings

**Tutorial Areas:**
- Practice range
- Tutorial modes
- Character try-outs
- Learning resources

## Open Questions

1. **Reconnaissance System:**
   - Which system to implement (cameras, drones, abilities)?
   - Universal tool or character-specific?
   - How much vision utility should exist?

2. **Fog of War:**
   - Implement or use permanent vision?
   - Test both and iterate?
   - Impact on game complexity?

3. **Environmental Hazards:**
   - Include hazards or keep maps simple?
   - Which types enhance gameplay?
   - Potential for frustration?

4. **Dynamic Elements:**
   - Static maps only or moving elements?
   - Complexity vs polish trade-off?
   - Technical feasibility?

5. **Health Packs:**
   - Include health packs or rely purely on support characters?
   - Affects support value and balance
   - Match pacing implications

6. **Interactive Elements Count:**
   - How many systems to include?
   - Risk of overcomplexity
   - Accessibility considerations

## Related Documents
- [Layout.md](Layout.md) - Map structure and design
- [Objective-Type.md](Objective-Type.md) - Objective-specific mechanics
- [Supports.md](../Characters/Supports.md) - Healing balance affecting map design
- [Combat.md](../Core-Systems/Combat.md) - Combat pacing goals
- [Overwatch.md](../Vision/Inspirations/Overwatch.md) - Map design lessons
- [Rainbow-Six-Siege.md](../Vision/Inspirations/Rainbow-Six-Siege.md) - Reconnaissance inspiration
