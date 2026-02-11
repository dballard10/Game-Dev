# Netcode Approach

## Core Networking Model

### Authoritative Server Architecture

**Industry Standard for Competitive Games:**
- Server is the source of truth
- Clients send player inputs to server
- Server validates and processes inputs
- Server broadcasts game state to clients
- Prevents most forms of cheating

**Benefits:**
- Fair for all players (no host advantage)
- Cheat prevention
- Consistent game state
- Professional competitive viability

**Challenges:**
- Latency between client and server
- Network prediction required for responsiveness
- More complex than peer-to-peer
- Server hosting costs

## Client-Side Prediction

### Input Prediction

**How It Works:**
1. Player presses button (move, shoot, ability)
2. Client immediately shows predicted result
3. Client sends input to server
4. Server validates and processes input
5. Server sends back authoritative result
6. Client reconciles if prediction was wrong

**Benefits:**
- Game feels responsive despite network latency
- Players don't feel input delay
- Essential for competitive FPS feel

**Implementation:**
- Predict movement locally
- Predict shooting/abilities locally
- Reconcile when server correction arrives
- Smooth interpolation to hide corrections

### Lag Compensation

**Server-Side Rewind:**
- When player shoots, server "rewinds" time to account for latency
- Server checks where enemies were from shooter's perspective
- Determines if shot hit based on rewound positions
- Prevents "shoot where they're going to be" scenarios

**From Inspirations:**
- CSGO and Rainbow Six Siege have good lag compensation
- Critical for competitive shooter feel
- Balance between shooter and target perspective

**Challenges:**
- "Getting shot around corners" perception
- Balance between fairness and feel
- Higher ping players have slight advantage in peeking

## Network Tick Rate

### Server Tick Rate

**Definition:** How many times per second the server updates game state

**Options:**
- **30 tick:** Basic, less responsive, lower server cost
- **60 tick:** Good balance, industry standard for competitive games
- **128 tick:** Professional standard (CSGO competitive servers)

**Trade-offs:**
- Higher tick = more responsive, more accurate
- Higher tick = more server CPU, more bandwidth
- Higher tick = requires good client performance

**Recommendation:**
- Start with 60 tick for development
- Test 128 tick for competitive viability
- Potentially offer both (casual 60, ranked 128)

### Client Update Rate

**How often clients send updates to server:**
- Match server tick rate
- Or higher (client sends multiple updates per server tick)

**How often server sends updates to clients:**
- Match server tick rate
- Interpolation between updates for smoothness

## Network Optimizations

### Bandwidth Optimization

**Data Compression:**
- Compress position data (quantization)
- Delta compression (only send what changed)
- Bit packing for boolean states
- Efficient data structures

**Prioritization:**
- Critical data (player positions, shots) sent every tick
- Less critical data (cosmetics, effects) sent less frequently
- Distant players sent at lower rate
- Out-of-sight players minimal updates

### Interpolation

**Client-Side Interpolation:**
- Clients slightly behind "real time"
- Smooth between server snapshots
- Hides network jitter
- Typical: 1-2 ticks behind

**Benefits:**
- Smooth movement for all players
- Hides packet loss
- Consistent visual experience

**Trade-off:**
- Slight delay seeing enemy actions
- Balance with prediction

## Round-Based Considerations

### State Synchronization

**Round Transitions:**
- All clients must acknowledge round end
- Server enforces synchronized round start
- Handle slow clients or packet loss gracefully

**Character Switching:**
From Game Modes: "Switch characters between rounds but not during rounds"
- Server locks characters during rounds
- Unlocks during round intermission
- Validates new character selections
- Resynchronizes before round start

### Vote to Forfeit

**From Game Modes:** "Can vote to FF"

**Implementation:**
- Server tracks votes from team members
- Majority or unanimous required?
- Cooldown on vote attempts
- Prevent griefing with vote spam

## Quality of Service (QoS)

### Ping and Latency

**Target Latency:**
- Ideal: <30ms
- Good: 30-50ms
- Acceptable: 50-80ms
- Playable: 80-120ms
- Problematic: >120ms

**Ping Display:**
- Show player's current ping
- Display in scoreboard
- Warn when ping is high
- Potentially limit max ping in ranked

### Packet Loss Handling

**Redundancy:**
- Resend critical packets if lost
- Acknowledge system for important events
- Client-side prediction smooths over loss

**Jitter Buffering:**
- Buffer to handle variable latency
- Smooth delivery of packets
- Balance latency vs smoothness

## Anti-Cheat Networking

### Server Validation

**Validate All Inputs:**
- Check movement is physically possible
- Verify shot hits with lag compensation
- Detect impossible actions (teleporting, instant turns)
- Rate limit inputs (prevent speedhacks)

**Statistical Detection:**
- Track hit rates (aimbot detection)
- Monitor movement patterns (movement hacks)
- Flag anomalies for review

### Network Cheating Prevention

**Prevent:**
- Packet manipulation
- Man-in-the-middle attacks
- Network lag switching
- DDoS attacks

**Methods:**
- Encrypted connections (TLS/SSL)
- Packet signing
- Timeout detection
- Server-side rate limiting

## Platform-Specific Considerations

### PC Networking

**Advantages:**
- Generally better internet connections
- Lower latency
- Stable connections

**Considerations:**
- Wide variety of network conditions
- VPN users
- Geographic distribution

### Console Networking (If Supported)

**Challenges:**
- WiFi connections common (less stable)
- Platform-specific networking APIs
- Console certification requirements

**Considerations:**
- May need separate matchmaking pools
- Or input-based matchmaking (controller vs keyboard)
- Cross-play latency considerations

## Inspiration from Other Games

### CSGO

**Lessons:**
- 128 tick is gold standard for competitive
- Lag compensation critical for shooter feel
- Round synchronization well-executed
- Good netcode enables tactical gameplay

**Concerns:**
- Complex for players to understand
- Requires good servers

### Overwatch

**Lessons:**
- 6v6 netcode is well-proven
- "Favor the shooter" lag compensation
- Ability prediction and reconciliation
- Smooth, responsive feel

**Concerns:**
- "Dying behind walls" complaints
- Balance lag compensation fairness

### Rainbow Six Siege

**Lessons:**
- Round-based synchronization
- Good hit registration
- Tactical shooter netcode viable

**Concerns:**
- Occasionally controversial hit detection
- Peeker's advantage discussions

## Testing and Profiling

### Network Simulation

**Test Conditions:**
- Artificial latency (50ms, 100ms, 150ms)
- Packet loss simulation (1%, 5%, 10%)
- Jitter simulation
- Bandwidth throttling

**Tools:**
- Clumsy (Windows)
- Network Link Conditioner (Mac)
- Built-in engine tools (Unreal/Unity)

### Metrics to Track

**Performance:**
- Round-trip time (RTT)
- Server tick performance
- Bandwidth usage (up/down)
- Packet loss rates

**Gameplay:**
- Hit registration accuracy
- Player position desync
- Ability activation delays
- Movement smoothness

## Development Phases

### Prototype Phase

**Basic Networking:**
- Simple client-server
- Basic movement replication
- Shooting and hit detection
- Proof of concept

**Target:**
- Playable locally
- Basic internet play
- 60 tick minimum

### Alpha Phase

**Improved Networking:**
- Client prediction polished
- Lag compensation implemented
- Round synchronization solid
- Ability replication

**Target:**
- Feels responsive up to 100ms ping
- Minimal desync issues
- Competitive-ready netcode

### Beta Phase

**Optimization:**
- Bandwidth optimization
- Server performance tuning
- Anti-cheat integration
- Load testing

**Target:**
- Scales to player population
- 128 tick viable
- Professional tournament ready

## Open Questions

1. **Tick Rate:**
   - 60 tick or 128 tick?
   - Different rates for casual vs ranked?
   - Performance implications?

2. **Lag Compensation Amount:**
   - How much server rewind?
   - Balance shooter vs target fairness?
   - Maximum ping to compensate for?

3. **Reconnection:**
   - Allow mid-round reconnection?
   - Rejoin between rounds only?
   - How to handle game state sync?

4. **Spectating:**
   - Live spectating networking?
   - Delay for anti-cheat (prevent ghosting)?
   - Replay vs live spectate?

5. **Voice Chat:**
   - Integrated or third-party?
   - Voice quality vs bandwidth?
   - Proximity chat or team-only?

6. **Regional Servers:**
   - How many regions?
   - Cross-region play allowed?
   - Ping limits per queue type?

7. **Custom Games:**
   - Player-hosted servers?
   - Custom tick rates allowed?
   - Mod support networking?

## Related Documents
- [Backend-Architecture.md](Backend-Architecture.md) - Server infrastructure
- [Engine.md](Engine.md) - Engine networking capabilities
- [Combat.md](../Core-Systems/Combat.md) - Combat feel depends on netcode
- [Game Modes.md](../Core-Systems/Game Modes.md) - Round synchronization requirements
