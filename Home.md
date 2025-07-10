# smellslikenapalm Wiki: Comprehensive System Reference

This page documents **every subsystem**, their interactions, and extension points in the **smellslikenapalm** server. Use this reference to understand, extend, and maintain the codebase.

## 1. Configuration Subsystem  
### 1.1 ConfigManager  
- Central loader for INI/XML files: parses sections, keys, and values.  
- Merges multiple files with override semantics.  
- Notifies registered listeners on live‐reload events.  
- Thread‐safe access: internal mutex guards data structures.  
- Exposes:  
  - `bool Initialize(configPaths)`  
  - `template T GetValue(section, key, default)`  
  - `bool Reload()`  

### 1.2 Domain Config Wrappers  
- **ServerConfig** loads general settings: tick rate, log levels, max players, port bindings.  
- **NetworkConfig**: UDP buffer sizes, packet timeout, retransmission settings.  
- **SecurityConfig**: encryption keys, EAC toggles, ban thresholds.  
- **GameConfig**: game mode definitions, objective parameters, friendly fire flags.  
- **MapConfig**: map rotation lists, spawn templates, environmental variables.

## 2. Networking & Anti-Cheat  
### 2.1 NetworkManager  
- Manages nonblocking UDP sockets.  
- Supports IPv4/IPv6.  
- Packet assembly/disassembly via `PacketSerializer`.  
- Client lifecycle: connect, heartbeat timeout, disconnect.  
- Rate limiting per client: configurable tokens per second.  
- API:  
  - `ReceivePackets()` → vector of `ReceivedPacket{Packet, metadata}`  
  - `SendPacket(clientId, Packet)`  
  - `Flush()`  

### 2.2 PacketSerializer & NetworkUtils  
- Header framing: fixed magic number, sequence IDs, checksum.  
- Endianness conversion utilities.  
- `ComputeChecksum`, `VerifyChecksum`, and byte‐order swap helpers.

### 2.3 Easy Anti-Cheat (EACProxy)  
- Emulates EAC server for in-house testing.  
- Hooks in `EACServerEmulator`:  
  - `HandleRemoteMemoryRead(data)`  
  - `HandleWriteAck(data)`  
  - `HandleAlloc(data)`  
  - `HandleBroadcastRead(data)`  
- Integrates with `AdminManager` to ban suspicious clients.  
- Telemetry export for scan durations, failure rates.

## 3. Core Gameplay  
### 3.1 GameMode  
- Abstract base; each mode implements:  
  - `OnStart()`, `OnEnd()`, `Update(delta)`, `HandlePlayerAction(playerId, action, data)`.  
- Built-in modes: Conquest, Push, Territories.  
- Defines rule sets: spawn logic, scoring, round structure.

### 3.2 PlayerManager  
- Tracks active players: entity creation, removal, respawn timers.  
- Maintains per-player state: health, ammo, inventory, score.  
- Debug hook: calls `DumpPacketForAnalysis` on critical packets.

### 3.3 TeamManager  
- Balances teams on join.  
- Supports vote-based team switching with rate limits.  
- Emits `NotifyPlayerTeamChange`.

### 3.4 MapManager  
- Loads map assets: geometry, nav-meshes, spawn points.  
- Handles map rotation: sequential, random, vote.  
- Fires `NotifyMatchEnd` before unloading and `NotifyMatchStart` after loading.

### 3.5 ScoreManager  
- Aggregates kills, objectives, assists.  
- Applies score multipliers based on settings.  
- Updates HUD via replication.  
- Sends `NotifyPlayerScoreChange`.

## 4. Chat, Admin & Moderation  
### 4.1 ChatManager  
- Parses inbound text: commands (`/kick`, `/whisper`, `/mapvote`).  
- Sanitizes content to prevent injection.  
- Broadcasts via `m_networkManager->SendPacket` to all clients.  
- Hook: `NotifyChatMessage(playerId, text)` for scripts.

### 4.2 AdminManager  
- Manages ban/whitelist lists loaded from config or DB.  
- Enforces connection rules.  
- Methods: `IsBanned(steamId)`, `BanPlayer(steamId)`, `UnbanPlayer(steamId)`, `BroadcastAdminAlert(msg)`.

## 5. Scripting Integration  
### 5.1 ScriptManager & ScriptHost  
- Hosts C# runtime (CLR) with IPC to server.  
- Script lifecycle: load, initialize, callback registration, shutdown.  
- Exposes hooks via `Notify…()` methods.  

### 5.2 Available Hooks  
- **Server**: `Start`, `Tick`, `Shutdown`, `Error`, `ConfigReload`.  
- **Player**: `Join`, `Leave`, `Spawn`, `Respawn`, `Damaged(amount, source)`, `ScoreChange(newScore)`, `TeamChange(old, new)`, `Action(code)`.  
- **Round/Match**: `RoundStart(id)`, `RoundEnd(id, winner)`, `MapVoteComplete(map)`, `MatchStart`, `MatchEnd`.  
- **Gameplay**: `ItemPickup(playerId, itemId)`, `ItemUse(playerId, itemId)`, `WeaponChange(playerId, weaponId, equipped)`, `AbilityUsed(playerId, ability)`.  
- **Anti-Cheat**: `OnRemoteMemoryRead`, `OnWriteAck`, `OnAlloc`, `OnBroadcastRead`.

## 6. Packet Analysis & Reverse-Engineering  
### 6.1 PacketAnalyzer  
- Performs per-packet:  
  - **Hex Dump** (`GenerateHexDump`)  
  - **Integrity Validation** (`ValidatePacketIntegrity`)  
  - **Anomaly Detection** (`DetectAnomalies`)  
  - **Pattern Analysis**: frequency, burst detection  
  - **Compression Ratio**  
  - **Performance Timing**  

### 6.2 Structured Decode  
- `DecodePacketStructure(packet)` switch-based decoder for every `PacketType`:  
  - Extracts fields: `ReadUInt32()`, `ReadFloat()`, `ReadString()`, arrays, nested structs.  
  - Covers RS2V packets: `HEARTBEAT`, `CHAT_MESSAGE`, `PLAYER_SPAWN`, `PLAYER_MOVE`, etc.

### 6.3 DumpPacketForAnalysis  
- Global C API to invoke analyzer on raw byte buffers.  
- Logs to rotating files with timestamps, sizes, errors, warnings.

### 6.4 Self-Reverse-Engineering Pipeline  
1. **Code Generation**:  
   - `PacketHandlerCodeGen` enumerates `PacketType` and emits stubs in `src/Generated/Handlers`.  
2. **Build**:  
   - CMake globs generated stubs into a shared library (`libGeneratedHandlers`).  
3. **Dynamic Loading**:  
   - `HandlerLibraryManager` uses `dlopen`/`LoadLibrary`, `dlsym`/`GetProcAddress` to map `Handle_` functions.  
   - Monitors file timestamp for hot-reload.  
4. **Auto-Regen Thread**:  
   - In `GameServer`, a detached thread runs every X seconds to re-generate stubs, rebuild library, and reload handlers.  
   - Manual trigger via `Cmd_RegenHandlers()`.  
5. **Dispatch**:  
   - After analysis, `PacketAnalyzer` looks up handler by tag name and invokes it with `PacketAnalysisResult`.  

## 7. Performance & Monitoring  
### 7.1 PerformanceProfiler  
- Tracks named sections via `Begin(name)/End(name)`.  
- Collects total, average, peak durations.  
- Exposes `GetStatistics()` for external dashboards.

### 7.2 Logging (Logger)  
- Categories: `Info`, `Warn`, `Error`, `Debug`.  
- Supports console, file, and remote sinks.  
- Configurable log levels per category.

### 7.3 Metrics & Alerts  
- Builds in alert rules for:  
  - High packet loss, latency spikes  
  - Memory/CPU thresholds  
  - Security anomalies  
- Easily exports to Prometheus/Grafana via textual or HTTP exporters.

## 8. Extensibility & Best Practices  
### 8.1 Adding Packet Types  
1. Append entry to `Protocol/PacketTypes.h`.  
2. Update `DecodePacketStructure` decoder switch.  
3. Regenerate handlers (`regen_handlers`) and implement your logic.  

### 8.2 Adding Script Hooks  
1. Declare new `Notify…()` in `ScriptManager.h`.  
2. Implement in `ScriptManager.cpp`.  
3. Wire into core code at the appropriate event.

### 8.3 Custom Metrics  
- Extend `PerformanceProfiler` by adding new sections.  
- Use `PacketAnalyzer` anomalies to feed custom alerts.

### 8.4 Safe Hot-Reload  
- Handler stubs should be idempotent.  
- Use synchronization primitives (mutexes) around shared state.  
- Validate library load/unload success and fallback to static handlers if reload fails.

This reference covers all major systems, data flows, and integration points. For detailed API signatures, code examples, and usage patterns, explore individual subsystem pages linked in the sidebar.

# Player Connection-to-Gameplay Flow: Comprehensive End-to-End Process

Below is a detailed, step-by-step sequence of events—from the moment a client establishes a network connection through to in-game actions, replication, and cleanup—illustrating how all major subsystems in smellslikenapalm interoperate.

1. **Network Connection & Handshake**  
   -  Client opens a UDP “connect” attempt to the server’s listening port.  
   -  **NetworkManager** validates the packet header (magic number, checksum) via **PacketSerializer** → if invalid, drop.  
   -  On first valid packet, the server assigns a `clientId` and creates a `ClientConnection` record (endpoint, SteamID placeholder).  
   -  **RateLimiter** attaches a token bucket to throttle packet rate per client.

2. **Authentication & Anti-Cheat**  
   -  Client sends an EAC “hello” packet. **EACProxy** intercepts in `HandleRemoteMemoryRead`, verifies credentials, and replies with a challenge.  
   -  **AdminManager** checks SteamID against ban/whitelist lists. If banned, **NetworkManager** sends a “disconnect” packet.  
   -  Upon passing EAC and ban checks, server notifies scripts:  
     ```cpp
     m_scriptMgr->NotifyPlayerJoin(steamId);
     ```

3. **Player Spawn & Initialization**  
   -  **PlayerManager**’s `AddNewPlayer` allocates a player entity, initializes state (health, ammo, inventory) and assigns a spawn location via **MapManager**.  
   -  `DumpPacketForAnalysis` logs the raw spawn packet for debugging.  
   -  **ScriptManager** hook:  
     ```cpp
     m_scriptMgr->NotifyPlayerSpawn(playerId, spawnLocation);
     ```

4. **Game Mode & Map Loading**  
   -  On server start or map change, **MapManager** loads the next map: geometry, nav-mesh, spawn templates.  
   -  **GameMode** is (re)instantiated with map-specific rules and calls `OnStart()`.  
   -  **ScriptManager** hook:  
     ```cpp
     m_scriptMgr->NotifyMatchStart();
     ```

5. **Main Loop & Tick Processing**  
   -  **GameServer** enters its main loop at `tickInterval = 1.0 / tickRate`. Each tick:  
     - **NetworkManager.ReceivePackets()**: collects inbound packets.  
     - For each packet:  
       1. Integrity check via **PacketAnalyzer** (`ValidatePacketIntegrity`).  
       2. Anomaly detection (`DetectAnomalies`).  
       3. Structured decode (`DecodePacketStructure`) to extract type, payload fields.  
       4. **ScriptManager** hooks: e.g. `NotifyChatMessage`, `NotifyPlayerAction`.  
       5. Dynamic dispatch: looks up `Handle_` in loaded handler library and invokes it.  
     - **GameMode.Update()** applies game rules (movement, shooting, objectives).  
     - **PlayerManager.Update()**, **TeamManager.Update()**, **ScoreManager.Update()** refresh entity states and scores.  
     - **NetworkManager.Flush()** sends outbound replication packets.

6. **Replication & Bandwidth Management**  
   -  **ReplicationManager** builds state updates for each client:  
     - Positions of nearby entities, health changes, score updates.  
     - Uses **PhysicsEngine** cross-hooks to detect significant movement before sending.  
   -  **BandwidthManager** compresses and prioritizes packets based on latency metrics.  
   -  Packets serialized via **PacketSerializer**, then enqueued in **NetworkManager**.

7. **Chat & Command Processing**  
   -  On chat packets, **ChatManager** parses commands.  
   -  Valid chat text is broadcast via `SendPacket` to all connected clients.  
   -  **ScriptManager** hook: `NotifyChatMessage(playerId, text)`.

8. **Anti-Cheat & Security Monitoring**  
   -  **PacketAnalyzer** records EAC packet timings via **PerformanceProfiler**.  
   -  Unusual patterns or malformed packets trigger warnings and may invoke `AdminManager->BanPlayer()`.  
   -  Script hook: `OnSuspiciousPacket` can enforce custom sanctions.

9. **Auto-Generated Handler Lifecycle**  
   -  A background thread in **GameServer** periodically (hourly) runs `PacketHandlerCodeGen` to emit fresh stubs under `src/Generated/Handlers`.  
   -  CMake rebuilds and places the updated shared library alongside the server.  
   -  **HandlerLibraryManager** detects the new timestamp, unloads the old library, and loads the new one, resolving all `Handle_` functions via `dlsym`/`GetProcAddress`.  
   -  New handlers become live immediately—no restart required.

10. **Round End & Map Transition**  
    -  When objectives conclude, **GameMode** calls `OnEnd()`.  
    -  **ScriptManager** hook: `NotifyMatchEnd()`.  
    -  **MapManager** unloads the current map, loads the next, and **GameMode.OnStart()** begins the new round.

11. **Graceful Shutdown**  
    -  On server shutdown, **ScriptManager** triggers `NotifyServerShutdown()`.  
    -  **GameMode.OnEnd()**, **PlayerManager.Shutdown()**, **MapManager** cleanup.  
    -  **HandlerLibraryManager** unloads the handlers library.  
    -  **NetworkManager** closes sockets; **Logger** flushes logs.

This flow ensures that every subsystem—from low-level packet I/O through high-level scripting and dynamic codegen—is tightly integrated, extensible, and capable of adapting in real time to protocol changes, configuration reloads, and live updates of handler logic.