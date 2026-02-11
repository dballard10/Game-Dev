# Backend Architecture

## Core System Requirements

### 6v6 Team Structure

**From Core Design:**
**"6v6"** - 12 players per match

**Server Requirements:**
- Support 12 concurrent players per match
- Potential for spectators (13-16 connections?)
- Team assignment and balancing
- Character selection coordination
- Round state synchronization

### Team-Based Reward System

**From Economy Notes:**
**"Team rewards - spread across a team"**

**Implementation:**
- Server tracks team-wide resources (jungle camps, objective progress)
- Individual actions benefit entire team
- Shared ultimate charge pools? (TBD)
- Team score and statistics

### No Mirror Matching

**From Game Modes:**
**"No mirror matching"**

**Server Validation:**
- Character lock-in system
- Prevent duplicate character selection
- First-come-first-serve or draft system
- Handle disconnects during character select

## Match Architecture

### Lobby and Matchmaking

**Matchmaking Service:**
- Skill-based matchmaking (SBMR - MMR system)
- Role queue or open queue?
- Party support (groups of 2-6)
- Region selection and ping limits

**Lobby System:**
- Character selection phase
- Team formation
- Map/mode selection or rotation
- Ready-up system

### Game Server Types

**Dedicated Servers (Recommended):**
- Authoritative server architecture
- Prevents cheating
- Fair for all players
- Industry standard for competitive games

**Advantages:**
- Consistent performance
- No host advantage
- Better anti-cheat
- Professional experience

**Considerations:**
- Server hosting costs
- Regional server locations
- Scaling for player population

**Listen Server (Not Recommended for Competitive):**
- One player hosts match
- Cost-effective but unfair
- Host has latency advantage
- Used only for custom/private games

### Round-Based Architecture

**From Game Modes:**
- Best of 5 rounds
- Clean reset between rounds
- State synchronization critical

**Server Responsibilities:**
- Track round score (first to 3 wins)
- Reset game state between rounds
- Handle character switching between rounds
- Persist match statistics across rounds
- Vote to forfeit system

**State Management:**
- Round states: Waiting, Character Select, Active, Round End, Match End
- Transition synchronization
- Timeout handling
- Reconnection support

## Data Persistence

### Player Profiles

**User Data:**
- Account information
- Match history and statistics
- Rank/MMR rating
- Character unlock status (if applicable)
- Cosmetic items and customization
- Settings and preferences

**Storage:**
- Cloud database (PostgreSQL, MongoDB, etc.)
- Sharded by region
- Backup and recovery systems
- GDPR compliance considerations

### Match Data

**Session Data:**
- Live match state (in-memory on game server)
- Player connections and status
- Game state (score, objective, etc.)

**Post-Match Data:**
- Statistics and scoreboard
- Replay data (if replay system)
- Player performance metrics
- Anti-cheat evidence

### Leaderboards and Rankings

**Competitive Data:**
- Global leaderboards
- Regional rankings
- Seasonal ratings
- Character-specific statistics

**Implementation:**
- Redis for real-time leaderboards
- Periodic database persistence
- Caching layer for performance

## Network Architecture

### Client-Server Model

**Authoritative Server:**
- Server is source of truth
- Clients send inputs
- Server validates and processes
- Server broadcasts results

**Client-Side Prediction:**
- Local input prediction for responsiveness
- Server reconciliation when desynced
- Lag compensation for shooting
- See [Netcode-Approach.md](Netcode-Approach.md)

### Regional Servers

**Server Locations:**
- North America (East, West)
- Europe (West, East)
- Asia (East Asia, Southeast Asia)
- South America
- Oceania

**Considerations:**
- Player population distribution
- Cost vs coverage
- Ping targets (sub-50ms ideal, sub-100ms acceptable)

### Scalability

**Horizontal Scaling:**
- Multiple game server instances
- Load balancing across servers
- Spin up/down based on demand
- Container orchestration (Kubernetes?)

**Cloud Providers:**
- AWS, Google Cloud, Azure
- Dedicated game server hosting (GameLift, Multiplay)
- Cost optimization
- Global distribution

## Anti-Cheat

**Server-Side Validation:**
- Validate all player actions
- Impossible action detection (teleporting, speed hacks)
- Statistical anomaly detection (aimbot patterns)
- Replay system for review

**Client-Side Protection:**
- Memory protection
- Code signing
- Injection detection
- Third-party anti-cheat (Easy Anti-Cheat, BattlEye?)

**Manual Review:**
- Report system
- Admin tools for reviewing matches
- Ban system with appeals process
- Transparency in enforcement

## Services Architecture

### Authentication Service

**User Authentication:**
- Account creation and login
- Session management
- Password recovery
- Two-factor authentication
- OAuth integration (Steam, Epic, etc.)

### Matchmaking Service

**Queue System:**
- Skill-based matchmaking
- Role queue management
- Party handling
- Queue time optimization

**Match Formation:**
- Team balancing
- Ping-based region selection
- Character availability check
- Server allocation

### Game Server Service

**Server Management:**
- Spawn game servers on demand
- Monitor server health
- Handle crashes and restarts
- Collect server logs and metrics

### Statistics and Analytics Service

**Data Collection:**
- Match results
- Player performance
- Balance metrics (character win rates, pick rates)
- System health (server performance, crashes)

**Analysis:**
- Balance insights
- Player behavior patterns
- Retention metrics
- Performance bottlenecks

### Social Service

**Features:**
- Friends list
- Party formation
- In-game chat
- Voice communication
- Report system

## Monetization Backend (If Applicable)

**Avoid Pay-to-Win:**
From Brawl Stars criticism - ensure monetization doesn't affect competitive balance

**Acceptable Monetization:**
- Cosmetic items (skins, emotes, etc.)
- Battle pass (cosmetic rewards)
- Character unlocks (if all characters available in ranked)

**Infrastructure:**
- Payment processing (Stripe, PayPal)
- Virtual currency system
- Inventory management
- Transaction history and receipts

## Development and Operations

### Development Environment

**Local Development:**
- Local game server for testing
- Mock services for development
- Hot reload for iteration
- Debug tools and logging

**Staging Environment:**
- Pre-production testing
- Load testing
- Integration testing
- Performance profiling

### Production Operations

**Monitoring:**
- Server health metrics
- Player count and CCU (concurrent users)
- Error rates and crash reports
- Performance metrics (FPS, ping, tick rate)

**Logging:**
- Centralized logging (ELK stack, CloudWatch)
- Error tracking (Sentry)
- Audit logs
- Compliance logging

**Deployment:**
- Blue-green deployments
- Gradual rollouts
- Rollback capability
- Downtime minimization

### Live Operations

**Content Updates:**
- Patch deployment system
- Character balance updates
- New content releases (maps, modes, characters)
- Seasonal content

**Maintenance:**
- Scheduled maintenance windows
- Emergency hotfixes
- Database migrations
- Server updates

## Open Questions

1. **Hosting Strategy:**
   - Self-hosted dedicated servers?
   - Cloud provider game server hosting?
   - Hybrid approach?
   - Cost vs performance trade-off?

2. **Replay System:**
   - Include replay functionality?
   - Server-side recording vs client-side?
   - Storage requirements?
   - Playback infrastructure?

3. **Voice Chat:**
   - Integrated voice chat?
   - Third-party solution (Discord)?
   - Team-only vs proximity chat?
   - Moderation challenges?

4. **Character Unlocks:**
   - All characters free from start?
   - Unlock system (avoid pay-to-win)?
   - How to monetize without affecting balance?

5. **Reconnection:**
   - Allow mid-match reconnection?
   - Round-based rejoining?
   - Penalty for disconnects?
   - Backfill with bots or players?

6. **Cross-Play:**
   - PC only?
   - PC and console cross-play?
   - Input-based matchmaking (controller vs keyboard)?

7. **Private Servers:**
   - Allow community-hosted servers?
   - Official servers only?
   - Custom game modes on private servers?

## Related Documents
- [Netcode-Approach.md](Netcode-Approach.md) - Network implementation details
- [Engine.md](Engine.md) - Engine choice affects backend integration
- [Repo-Structure.md](Repo-Structure.md) - Code organization for backend systems
- [Game Modes.md](../Core-Systems/Game Modes.md) - Round-based structure requirements
- [Economy.md](../Core-Systems/Economy.md) - Team reward system implementation
