# Technology Stack

**Analysis Date:** 2026-07-15

## Languages

**Primary:**
- C++ 20 - Unreal Engine plugin modules (client and server-side gameplay code)
- TypeScript/JavaScript - Web UI (Next.js, separate repository)

**Secondary:**
- AsciiDoc - Documentation source for Antora

## Runtime

**Environment:**
- Unreal Engine 5 (specifically version 491125 and later as per `FicsitRemoteMonitoring.uplugin`)
- Satisfactory game engine (built on UE5)
- Node.js 18+ - Documentation build pipeline

**Package Manager:**
- npm - For documentation generation and web UI dependencies
- Unreal Build Tool - C++ module compilation
- Lockfile: Not present in this repo (web UI source is external)

## Frameworks

**Core:**
- Satisfactory Mod Loader (SML) ^3.12.0 - Required plugin dependency
- Unreal Engine 5 - Game engine framework
- uWebSockets - HTTP/WebSocket server for remote API (`Source/ThirdParty/uWebSockets/`)

**Testing:**
- None detected in codebase (compile-time validation only)

**Build/Dev:**
- Unreal Automation Tool (RunUAT) - Plugin packaging and compilation
- MSBuild - Windows C++ compilation
- Antora 2.3.4 - Documentation site generator

## Key Dependencies

**Critical:**
- SML (Satisfactory Mod Loader) - Provides mod framework and access to Satisfactory game APIs
- uWebSockets - Lightweight WebSocket/HTTP server library (vendored in `Source/ThirdParty/`)
- uv (libuv) 1.x - Async I/O library for uWebSockets
- zlib - Compression library for WebSocket frames

**Infrastructure:**
- Unreal Engine core modules: Core, CoreUObject, Engine, Json, JsonUtilities, HTTP, HTTPServer
- Chaos - Physics engine module (for vehicle and elevator data)
- ChaosVehicles, ChaosVehiclesCore, ChaosSolverEngine - Vehicle physics
- FactoryGame - Satisfactory game API module
- FactoryDedicatedServer - Server-specific functionality for dedicated servers

**Documentation:**
- @antora/cli 2.3.4 - CLI for building Antora documentation
- @antora/site-generator-default 2.3.4 - Default Antora site generator
- local-web-server 4.2.1 - Development server for documentation

## Configuration

**Environment:**
- Configuration manager: `UFRMConfigManager` - File-based configuration system
- Default config location: Game's user settings directory (platform-dependent)
- Configuration keys: See `FicsitRemoteMonitoring.cpp` for `uWS.*` keys

**Build:**
- `.uplugin` file: `FicsitRemoteMonitoring.uplugin` - Plugin manifest and metadata
- Build configuration: `Source/FicsitRemoteMonitoring/FicsitRemoteMonitoring.build.cs` - UE module rules
- Build configuration: `Source/FicsitRemoteMonitoringServer/FicsitRemoteMonitoringServer.build.cs` - Server module rules
- Antora configuration: `docs/antora-playbook.yml` - Documentation build configuration

## Platform Requirements

**Development:**
- Windows: Visual Studio 2019+ (for MSBuild)
- Linux: GCC 11+ (for server builds)
- Unreal Engine 5 source or binary installation
- Satisfactory Mod Loader project setup

**Production:**
- Satisfactory dedicated server (Windows Server or Linux)
- Port 8080 (HTTP/WebSocket, configurable via `uWS.Port`)
- RS232/Serial port (optional, for Arduino integration)

## Platform Support

**Client Platforms:**
- Windows (via Satisfactory game client)
- Linux (partial support, limited to server mode)

**Server Platforms:**
- Windows Server
- Linux Server (community servers)

## Third-Party Libraries (Vendored)

**Location:** `Source/ThirdParty/uWebSockets/`

- uWebSockets - Complete HTTP and WebSocket server implementation
- libuv (`lib/libuv.a`, `lib/uv.lib`) - Async I/O and threading
- zlib (`lib/libz.a`, `lib/zlib.lib`) - Data compression
- Pre-built binaries for Win64 and Linux platforms included

---

*Stack analysis: 2026-07-15*
