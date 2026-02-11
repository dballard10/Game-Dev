# Engine

## Engine Choice

**From Tech Stack Notes:**
**"Unity or Unreal"**

### Unreal Engine

**Advantages:**
- Industry-standard for competitive shooters
- Excellent graphics and visual fidelity
- Built-in networking (dedicated server support)
- Blueprint visual scripting + C++ programming
- Proven for team-based shooters (Valorant uses modified Unreal)
- Strong animation and character systems
- Free until revenue threshold

**Disadvantages:**
- Steeper learning curve
- Larger build sizes
- Longer iteration times
- More resource-intensive
- C++ can be complex for rapid prototyping

**Best For:**
- High-fidelity graphics
- Complex character systems
- Professional release quality
- Team with C++ experience

### Unity

**Advantages:**
- Faster prototyping and iteration
- Easier learning curve
- Large asset store
- Good 2D and 3D support
- C# is more accessible than C++
- Lighter builds
- Strong community support

**Disadvantages:**
- Less out-of-box polish for shooters
- Networking requires more custom work
- Less industry-standard for competitive FPS
- Performance optimization can be challenging
- Visual quality ceiling lower than Unreal

**Best For:**
- Rapid prototyping
- Indie development
- Faster iteration cycles
- Team with C# experience

### Decision Criteria

**Consider:**
1. **Team Skill Set:**
   - Experience with C++ vs C#?
   - Previous engine experience?
   - Learning curve acceptable?

2. **Project Scope:**
   - AAA quality or indie polish?
   - Timeline constraints?
   - Budget for tools and assets?

3. **Technical Requirements:**
   - First person vs third person?
   - Graphics fidelity targets?
   - Platform targets (PC, console)?

4. **Prototyping Needs:**
   - Rapid iteration important?
   - Quick playable builds needed?
   - Proof of concept first?

**Recommendation:** Start with prototyping in BOTH engines
- Build simple 6v6 objective contest in each
- Test feel, performance, workflow
- Make decision based on actual experience

## Programming Language

**From Tech Stack Notes:**
**"C++ or C Sharp"**

### C++

**Use Cases:**
- Unreal Engine (primary language)
- Maximum performance
- Low-level control
- Industry-standard for AAA shooters

**Advantages:**
- Better performance
- More control over optimization
- Industry-standard
- Unreal Engine integration

**Disadvantages:**
- Steeper learning curve
- Longer compile times
- More complex debugging
- Slower iteration

### C#

**Use Cases:**
- Unity Engine (primary language)
- Faster development
- Easier prototyping
- More accessible to team

**Advantages:**
- Faster iteration
- Easier debugging
- Better tooling (in Unity)
- More accessible
- Garbage collection (pro and con)

**Disadvantages:**
- Slight performance overhead
- Less fine-grained control
- Garbage collection pauses (can be mitigated)

**Decision:** Dictated by engine choice
- Unreal → C++ (with Blueprint support)
- Unity → C# (with native plugins if needed)

## Development Tools

### AI-Assisted Coding

**From Tech Stack Notes:**
**"Code using Cursor/Claude"**

**Tools to Use:**
- **Cursor:** AI-powered code editor
- **Claude:** AI assistant for architecture and problem-solving
- **GitHub Copilot:** Code completion and suggestions

**Workflow:**
- Use AI for boilerplate and repetitive code
- Human review for game design and balance code
- AI assistance for debugging and optimization
- Leverage AI for documentation and comments

**Caution:**
- Always review AI-generated code
- Test thoroughly
- Maintain code quality standards
- Don't blindly trust AI outputs

### Version Control

**Recommendation: Git with LFS (Large File Support)**
- Handles large binary files (models, textures, audio)
- Industry standard
- Good branching and merging
- Integration with GitHub/GitLab

**Structure:**
- Main branch for stable builds
- Development branch for active work
- Feature branches for new systems
- See [Repo-Structure.md](Repo-Structure.md)

### Asset Management

**Considerations:**
- 3D models, textures, animations
- Audio files
- VFX and particle effects
- UI assets

**Tools:**
- Blender (3D modeling - free)
- Substance Painter (texturing)
- Audacity (audio editing - free)
- Version control for source files

## Platform Targets

### Primary Platform: PC

**Reasons:**
- Tactical shooters thrive on PC
- Mouse + keyboard optimal for aim
- Competitive scene primarily PC
- Easier development and testing

**Specifications:**
- Target 60+ FPS minimum
- 144 FPS for competitive players
- Scalable graphics settings
- Steam as distribution platform

### Secondary Platforms: Consoles

**Considerations:**
- Controller support required
- Aim assist balancing needed
- Performance targets (60 FPS on console)
- Certification processes

**Decision:**
- Focus on PC first
- Console ports if successful
- Controller support even on PC (accessibility)

### Not Targeting: Mobile

**Reasons:**
- Tactical shooter gameplay doesn't translate to mobile
- Controls too complex for touch
- Competitive balance issues
- Focus resources on core platforms

## Technical Priorities

### Performance Targets

**Frame Rate:**
- Minimum: 60 FPS (competitive requirement)
- Target: 144 FPS for high-end PCs
- Stable frame times (avoid stuttering)

**Network Performance:**
- Low latency (sub-50ms optimal)
- Stable tick rate (60-128 tick?)
- Minimal packet loss
- See [Netcode-Approach.md](Netcode-Approach.md)

**Load Times:**
- Map loading under 30 seconds
- Character select quick and responsive
- Minimal waiting between rounds

### Scalability

**Graphics Settings:**
- Low/Medium/High/Ultra presets
- Individual setting control
- Maintain 60 FPS on Low settings
- Visual parity maintained (no pay-to-win graphics)

**Player Count:**
- 6v6 is core (12 players total)
- Test servers handle 20+ for buffer
- Spectators for competitive matches
- Replay system capacity

## Development Phases

### Phase 1: Prototype (3-6 months?)

**Goals:**
- Prove core gameplay loop
- Test engine choice
- Basic networking
- Simple art (placeholder assets)

**Deliverable:**
- Playable 6v6 match
- One map, few characters
- Core objective system
- Network functional

### Phase 2: Vertical Slice (6-12 months?)

**Goals:**
- Polished single map
- 6-8 characters across roles
- Full game mode implementation
- Quality art and audio

**Deliverable:**
- Representative of final quality
- All core systems implemented
- Playtest-ready build
- Marketing material quality

### Phase 3: Alpha (12-18 months?)

**Goals:**
- Multiple maps and modes
- Full character roster (15-20 characters?)
- Balance iteration
- Closed playtesting

**Deliverable:**
- Feature-complete game
- Needs balance and polish
- Community feedback incorporated
- Infrastructure for live service

### Phase 4: Beta & Launch

**Goals:**
- Public testing
- Final balance
- Marketing push
- Launch preparation

**Timeline:** TBD based on progress

## Open Questions

1. **Engine Final Decision:**
   - Unity or Unreal?
   - Prototype both first?
   - Timeline for decision?

2. **Team Size:**
   - Solo developer?
   - Small team (2-5)?
   - Larger team (5+)?
   - Affects scope and timeline

3. **Art Style:**
   - Realistic (Unreal strength)?
   - Stylized (Unity strength)?
   - Technical limitations?

4. **Perspective:**
   - First person or third person?
   - Affects animation requirements
   - Camera system complexity

5. **Budget:**
   - Self-funded?
   - External funding?
   - Asset budget for marketplace vs custom?

6. **Timeline:**
   - What's the target launch window?
   - Prototype deadline?
   - MVP (Minimum Viable Product) scope?

## Related Documents
- [Netcode-Approach.md](Netcode-Approach.md) - Networking technical details
- [Backend-Architecture.md](Backend-Architecture.md) - Server and backend systems
- [Repo-Structure.md](Repo-Structure.md) - Code organization
- [Movement.md](../Core-Systems/Movement.md) - First vs third person decision
