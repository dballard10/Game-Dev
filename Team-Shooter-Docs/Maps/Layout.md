# Layout

## Core Map Structure

### 3-Lane Design

**"3 lane structure"** - Core map layout philosophy

**Inspiration from League of Legends:**
- Three parallel paths (lanes) across the map
- Creates strategic variety and split decision-making
- Multiple fronts for team to manage
- Allows for flanking and rotation strategies

**Lanes:**
1. **Top Lane** - Upper path
2. **Middle Lane** - Central path, typically shortest
3. **Bottom Lane** - Lower path

**Benefits:**
- Prevents single chokepoint stalemates
- Creates strategic depth (which lane to pressure?)
- Allows different team members to impact different areas
- Forces map awareness and rotation decisions

**Caution:**
- Must avoid split pushing (League problem)
- Design to encourage team grouping
- Objectives should pull teams together, not apart

### Jungle Areas

**"Jungle" area between lanes**

**Purpose:**
- Contains jungle camps (strategic resources)
- Provides rotation paths between lanes
- Creates ambush opportunities
- Adds vertical/horizontal complexity

**Design Considerations:**
- Accessible from all three lanes
- Contains multiple jungle camp locations
- Provides sightline breaks (avoid open fields)
- Balance safety vs risk

### Spawn Points

**"Spawn points"** - Team starting locations

**Considerations:**
- Symmetrical or asymmetrical spawns?
- Distance to first objectives
- Safety zones near spawn
- Exit paths from spawn (avoid spawn camping)

**Round-Based:**
- Do spawn locations change between rounds?
- Attack vs defense spawn positions?
- Equal travel time to neutral objectives?

## Map Size and Pacing

### Fast Rotations

**From Deadlock Inspiration:** "Map size with fast rotations"

**Design Goals:**
- Maps large enough for strategic depth
- Small enough to prevent isolation
- Quick rotations between lanes (10-20 seconds?)
- Players stay engaged, not running forever

**Implementation:**
- Movement speed tuning (see [Movement.md](../Core-Systems/Movement.md))
- Rotation corridors in jungle
- Potential teleporters or speed zones
- Map dimensions balanced for 6v6

### Action Density

**Balance:**
- Too small = chaotic, constant fighting
- Too large = isolated players, running simulator
- Target: Frequent meaningful engagements

**Avoid:**
- Long periods of no action (boring)
- Constant action with no decision-making (exhausting)
- Stale positional standoffs

## Vertical Design

### Height Variation

**High Ground Advantages:**
- Better sightlines
- Cover from low ground
- Easier to hit enemies below
- Harder for ground enemies to hit

**Accessibility:**
- Stairs, ramps for all characters
- Special access for mobile characters?
- Balance advantage vs accessibility

**Flying Character Consideration:**
- If flying characters exist, need vertical space
- Ceilings vs open air
- Cover from aerial attacks
- Ground-to-air counterplay

### Platforms and Levels

**Multi-Level Design:**
- Elevated positions around objectives
- Defensive high ground
- Flanking routes at different heights
- Vertical gameplay depth without flight

## Strategic Elements

### Minimap

**"Mini map"**

**Information Displayed:**
- Teammate positions (always visible?)
- Enemy positions (when spotted?)
- Objective status
- Jungle camp availability

**Vision System:**
**"Perma vision?"** - Open question

**Options:**
1. **Permanent Vision:**
   - All areas always visible on minimap
   - Focus on execution, not information warfare
   - Simpler, more action-focused

2. **Fog of War:**
   - Unknown areas are dark
   - Vision through teammates and wards
   - Adds strategic depth
   - Inspiration from League of Legends, Deadlock

**Decision Impact:**
- Affects jungle camp contests
- Affects flanking viability
- Affects support utility (vision control)
- Complexity vs accessibility

### Chokepoints and Open Areas

**Variety in Space:**
- **Chokepoints:** Narrow passages, easier to defend, force teamwork
- **Open Areas:** Wide spaces, rewards positioning, harder to defend
- **Objective Zones:** Medium-sized areas for team fights

**Balance:**
- Too many chokepoints = stalemates
- Too open = hard to establish positions
- Mix of both creates strategic variety

### Cover and Line of Sight

**Cover Types:**
- Full cover (blocks all attacks)
- Half cover (blocks some angles)
- Destructible cover?
- Dynamic cover (abilities create it)?

**Sightlines:**
- Long sightlines favor ranged characters
- Short sightlines favor close-range characters
- Variety across map areas
- Clear line-of-sight design for fairness

## Map Design Philosophy

### Encourage Team Fighting

**Primary Goal:** All map design should encourage team grouping and coordinated fights

**How:**
- Central objectives pull teams together
- Jungle camps positioned to encourage team movement
- Avoid side objectives that reward solo play
- Rotation paths facilitate regrouping

**Avoid:**
- Split pushing (League problem)
- Isolated farming
- Solo carry strategies
- Stalling tactics

### Multiple Viable Strategies

**From Rainbow Six Siege Lesson:** "Strategies become very repetitive for each map"

**Goal:** Prevent optimal strategy dominance

**How:**
- Multiple approach paths to objectives
- Varied high ground positions
- Multiple viable team compositions
- Game mode modifiers add variety

**Avoid:**
- Single optimal approach to objectives
- Must-control positions that dictate matches
- Repetitive positional gameplay

### Readability and Clarity

**Visual Design:**
- Clear distinction between lanes and jungle
- Obvious paths and routes
- Objective locations visually prominent
- Team colors clear and distinct

**Avoid:**
- Confusing layouts
- Unclear boundaries
- Hard-to-read team fights (visual clutter)
- Misleading environmental design

## Map Types by Game Mode

### RIFT Maps
- Full 3-lane structure
- Extensive jungle areas
- Central boss objective
- Symmetrical design for fairness

### PAYLOAD Maps
- Linear progression path
- Side routes for flanking
- Jungle areas parallel to payload path
- Attack/defense spawn positioning

### ASSAULT Maps
- Multiple capture points
- Varied terrain between points
- Defensive positions at each point
- Progression through map

### DOMINATION Maps
- Multiple control points spread across map
- 3-lane structure
- Rotation emphasis
- No single "best" position

## Open Questions

1. **Map Count at Launch:**
   - How many maps to start with?
   - 3-5 polished maps vs more variety?

2. **Fog of War vs Permanent Vision:**
   - Strategic depth vs accessibility?
   - Test both and iterate?

3. **Vertical Gameplay Extent:**
   - How much vertical space?
   - Depends on flying character decision
   - Simpler vs more complex?

4. **Symmetry:**
   - Perfectly symmetrical maps (competitive balance)?
   - Asymmetrical maps (visual variety)?
   - Both types?

5. **Dynamic Elements:**
   - Static maps only?
   - Moving platforms, doors, environmental hazards?
   - Complexity vs simplicity?

6. **Respawn Locations:**
   - Fixed spawn points?
   - Multiple spawn choices?
   - Wave-based respawns affect positioning?

## Related Documents
- [Movement.md](../Core-Systems/Movement.md) - Fast rotation requirements
- [Objective-Type.md](Objective-Type.md) - Objective placement on maps
- [Environmental-Mechanics.md](Environmental-Mechanics.md) - Additional map systems
- [Game Modes.md](../Core-Systems/Game Modes.md) - Map requirements per mode
- [Deadlock.md](../Vision/Inspirations/Deadlock.md) - Fast rotation inspiration
- [League-Of-Legends.md](../Vision/Inspirations/League-Of-Legends.md) - 3-lane structure inspiration