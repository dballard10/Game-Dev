# Repo Structure

## Repository Organization

### Monorepo vs Multiple Repos

**Monorepo (Recommended for Small Team):**
- Single repository for all code
- Client, server, shared code together
- Easier dependency management
- Simpler for small teams

**Multiple Repos (For Larger Teams):**
- Separate repos for client, server, tools
- Independent versioning
- Team specialization
- More complex coordination

**Recommendation:** Start with monorepo, split later if needed

## Project Structure

### Root Directory Layout

```
team-shooter/
├── .git/                       # Git version control
├── .gitignore                  # Git ignore rules
├── README.md                   # Project overview
├── LICENSE                     # License information
├── CONTRIBUTING.md             # Contribution guidelines
│
├── docs/                       # Documentation
│   ├── Team-Shooter-Docs/      # Design documentation (current structure)
│   ├── technical/              # Technical documentation
│   ├── api/                    # API documentation
│   └── guides/                 # Development guides
│
├── src/                        # Source code
│   ├── client/                 # Client-side code
│   ├── server/                 # Server-side code
│   ├── shared/                 # Shared code (client + server)
│   └── tools/                  # Development tools
│
├── assets/                     # Game assets
│   ├── models/                 # 3D models
│   ├── textures/               # Textures and materials
│   ├── audio/                  # Sound effects and music
│   ├── animations/             # Character animations
│   └── ui/                     # UI assets
│
├── config/                     # Configuration files
│   ├── development.json        # Dev environment config
│   ├── staging.json            # Staging config
│   └── production.json         # Production config
│
├── tests/                      # Test code
│   ├── unit/                   # Unit tests
│   ├── integration/            # Integration tests
│   └── performance/            # Performance tests
│
├── scripts/                    # Build and utility scripts
│   ├── build.sh                # Build script
│   ├── deploy.sh               # Deployment script
│   └── test.sh                 # Test runner
│
└── .github/                    # GitHub-specific files
    ├── workflows/              # CI/CD workflows
    └── ISSUE_TEMPLATE/         # Issue templates
```

## Source Code Organization

### Client Code Structure

```
src/client/
├── core/                       # Core client systems
│   ├── GameClient.cs/cpp       # Main game client
│   ├── NetworkClient.cs/cpp    # Networking
│   └── InputManager.cs/cpp     # Input handling
│
├── gameplay/                   # Gameplay systems
│   ├── characters/             # Character implementations
│   │   ├── Character.cs/cpp    # Base character class
│   │   ├── Tank.cs/cpp         # Tank character types
│   │   ├── DPS.cs/cpp          # DPS character types
│   │   └── Support.cs/cpp      # Support character types
│   │
│   ├── abilities/              # Ability system
│   ├── combat/                 # Combat system
│   ├── movement/               # Movement system
│   └── objectives/             # Objective interaction
│
├── rendering/                  # Graphics and rendering
│   ├── Camera.cs/cpp           # Camera system
│   ├── Renderer.cs/cpp         # Rendering pipeline
│   └── VFX.cs/cpp              # Visual effects
│
├── ui/                         # User interface
│   ├── hud/                    # Heads-up display
│   ├── menus/                  # Menu screens
│   └── scoreboard/             # Scoreboard and stats
│
├── audio/                      # Audio systems
│   ├── AudioManager.cs/cpp     # Audio management
│   └── SoundEffects.cs/cpp     # Sound effect playback
│
└── utils/                      # Client utilities
    ├── Config.cs/cpp           # Configuration
    └── Logger.cs/cpp           # Logging
```

### Server Code Structure

```
src/server/
├── core/                       # Core server systems
│   ├── GameServer.cs/cpp       # Main game server
│   ├── NetworkServer.cs/cpp    # Server networking
│   └── MatchManager.cs/cpp     # Match orchestration
│
├── gameplay/                   # Server-side gameplay
│   ├── GameState.cs/cpp        # Authoritative game state
│   ├── RoundManager.cs/cpp     # Round progression
│   ├── ObjectiveManager.cs/cpp # Objective logic
│   └── JungleCampManager.cs/cpp# Jungle camp spawning
│
├── matchmaking/                # Matchmaking service
│   ├── Queue.cs/cpp            # Queue management
│   ├── TeamBuilder.cs/cpp      # Team formation
│   └── MMR.cs/cpp              # Skill rating
│
├── persistence/                # Data persistence
│   ├── Database.cs/cpp         # Database interface
│   ├── PlayerData.cs/cpp       # Player data models
│   └── MatchData.cs/cpp        # Match data models
│
├── anticheat/                  # Anti-cheat systems
│   ├── Validator.cs/cpp        # Input validation
│   └── Detector.cs/cpp         # Cheat detection
│
└── utils/                      # Server utilities
    ├── Config.cs/cpp           # Configuration
    └── Logger.cs/cpp           # Logging
```

### Shared Code Structure

```
src/shared/
├── constants/                  # Game constants
│   ├── CharacterStats.cs/cpp   # Character stats
│   ├── AbilityData.cs/cpp      # Ability definitions
│   └── GameSettings.cs/cpp     # Game settings
│
├── data/                       # Data structures
│   ├── PlayerInput.cs/cpp      # Input data
│   ├── GameStateSnapshot.cs/cpp# State snapshots
│   └── NetworkMessages.cs/cpp  # Network message definitions
│
├── math/                       # Math utilities
│   ├── Vector.cs/cpp           # Vector math
│   └── Collision.cs/cpp        # Collision detection
│
└── utils/                      # Shared utilities
    ├── Serialization.cs/cpp    # Data serialization
    └── Compression.cs/cpp      # Data compression
```

## Asset Organization

### Asset Directory Structure

```
assets/
├── characters/
│   ├── tank-01/
│   │   ├── model.fbx
│   │   ├── textures/
│   │   ├── animations/
│   │   └── vfx/
│   ├── dps-01/
│   └── support-01/
│
├── maps/
│   ├── rift-01/
│   │   ├── level.fbx
│   │   ├── textures/
│   │   └── lighting/
│   └── payload-01/
│
├── ui/
│   ├── hud/
│   ├── menus/
│   └── icons/
│
├── audio/
│   ├── sfx/
│   │   ├── weapons/
│   │   ├── abilities/
│   │   └── ui/
│   └── music/
│       ├── menu/
│       └── gameplay/
│
└── vfx/
    ├── abilities/
    ├── impacts/
    └── environment/
```

## Branching Strategy

### Git Flow (Recommended)

**Main Branches:**
- `main` - Production-ready code
- `develop` - Integration branch for features

**Supporting Branches:**
- `feature/*` - New features (e.g., `feature/tank-character`)
- `bugfix/*` - Bug fixes (e.g., `bugfix/objective-sync`)
- `hotfix/*` - Emergency production fixes
- `release/*` - Release preparation

**Workflow:**
1. Create feature branch from `develop`
2. Develop and test feature
3. Merge back to `develop` via pull request
4. Create release branch when ready
5. Merge release to `main` and tag version

### Commit Message Convention

**Format:**
```
type(scope): subject

body (optional)

footer (optional)
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting)
- `refactor`: Code refactoring
- `test`: Test additions or changes
- `chore`: Build process or auxiliary tool changes

**Example:**
```
feat(combat): add no-oneshot damage system

Implemented maximum damage cap to prevent one-shot kills.
Characters now survive burst damage and can be supported by team.

Closes #42
```

## Code Organization Principles

### Separation of Concerns

**Client:**
- Rendering and presentation
- Input handling
- Prediction and interpolation
- UI and UX

**Server:**
- Authoritative game state
- Validation and security
- Matchmaking and persistence
- Anti-cheat

**Shared:**
- Game rules and constants
- Data structures
- Network messages
- Math and utilities

### Modularity

**Each System Should:**
- Have single, clear responsibility
- Minimize dependencies on other systems
- Use interfaces for loose coupling
- Be testable in isolation

**Example:**
- Movement system doesn't directly know about abilities
- Combat system doesn't directly know about networking
- Use events/messages for system communication

### Naming Conventions

**C# (if using Unity):**
- PascalCase for classes, methods, properties
- camelCase for private fields
- UPPER_CASE for constants
- Descriptive names (avoid abbreviations)

**C++ (if using Unreal):**
- PascalCase for classes, functions
- camelCase for variables
- Prefix classes with type (UComponent, ACharacter, etc.)
- Follow Unreal coding standards

## Documentation in Code

### Code Comments

**When to Comment:**
- Complex algorithms or logic
- Non-obvious design decisions
- Workarounds or temporary solutions
- Public APIs

**When NOT to Comment:**
- Obvious code (let code be self-documenting)
- Redundant descriptions
- Outdated comments (worse than no comment)

**Example:**
```csharp
// Good: Explains WHY
// Using interpolation delay to smooth network jitter
float interpolationDelay = 0.1f;

// Bad: Explains WHAT (obvious)
// Set interpolation delay to 0.1
float interpolationDelay = 0.1f;
```

### API Documentation

**Document Public APIs:**
- Purpose of class/method
- Parameters and return values
- Usage examples
- Exceptions or edge cases

**Use XML/Doxygen Comments:**
```csharp
/// <summary>
/// Calculates damage after armor reduction
/// </summary>
/// <param name="rawDamage">Base damage before mitigation</param>
/// <param name="armor">Target's armor value</param>
/// <returns>Reduced damage amount</returns>
public float CalculateDamage(float rawDamage, float armor)
{
    // Implementation
}
```

## Parallel Structure with Design Docs

### Mirror Documentation Structure

**Code organization should reflect design structure:**

**Design Docs:**
- `/Team-Shooter-Docs/Characters/`
- `/Team-Shooter-Docs/Core-Systems/`
- `/Team-Shooter-Docs/Maps/`

**Code:**
- `/src/shared/characters/`
- `/src/shared/core-systems/`
- `/src/server/maps/`

**Benefits:**
- Easier to find related code and docs
- Clear mapping between design and implementation
- Onboarding new developers is easier

## Build and Deployment

### Build Scripts

**Automated Build:**
- One-command build process
- Build both client and server
- Run tests automatically
- Generate artifacts for deployment

**Example Script:**
```bash
#!/bin/bash
# Build script

echo "Building client..."
./build-client.sh

echo "Building server..."
./build-server.sh

echo "Running tests..."
./run-tests.sh

echo "Build complete!"
```

### CI/CD Integration

**GitHub Actions / GitLab CI:**
- Automated testing on push
- Build verification
- Deployment to staging
- Release automation

**Workflow:**
1. Developer pushes to branch
2. CI runs tests
3. CI builds project
4. If passing, merge allowed
5. Merge to main triggers staging deployment

## Open Questions

1. **Engine Specifics:**
   - Unity project structure differs from Unreal
   - Finalize engine before finalizing repo structure

2. **Asset Management:**
   - Git LFS for all assets?
   - Separate asset repository?
   - External asset hosting?

3. **Team Size:**
   - Current structure assumes small team (1-5 people)
   - Scale up if team grows

4. **Licensing:**
   - Open source or proprietary?
   - Affects file headers and licensing files

5. **Localization:**
   - Multi-language support?
   - Where to store translations?

## Related Documents
- [Engine.md](Engine.md) - Engine choice affects project structure
- [Backend-Architecture.md](Backend-Architecture.md) - Server code organization
- Current documentation in `/Team-Shooter-Docs/` provides design foundation
