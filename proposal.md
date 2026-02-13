# Lantern Hub - Project Proposal

## Overview

**Lantern Hub** is a cross-platform desktop dashboard for network monitoring, IP management, and system utilities. Built with Rust and egui, it provides a lightweight, modular interface for monitoring various system resources and network information in a unified application.

The vision is to create a personal monitoring station—similar in concept to YaST's unified control center approach, but focused on monitoring and utilities rather than system configuration. Lantern Hub serves as a central hub where users can access network tools, productivity utilities, and future expansions like charting, email checking, file indexing, and AI assistant integration.

## Project Identity

**Name:** Lantern Hub  
**Tagline:** 🦀 Cross-platform monitoring dashboard: network scanner, IP tracker, hosts manager, and utilities (Rust + egui)  
**License:** MIT  
**Repository:** <https://github.com/dominikj111/lantern-hub>

### GitHub Topics

`rust`, `egui`, `network-monitoring`, `network-scanner`, `system-utilities`, `cross-platform`, `desktop-application`, `ip-scanner`, `lan-scanner`, `hosts-manager`, `egui-gui`, `network-tools`, `system-monitor`, `dashboard`, `productivity-tools`, `linux`, `macos`, `raspberry-pi`, `tokio`

## Vision & Philosophy

### Core Principles

1. **Modular Widget Architecture** - Each feature is a self-contained, composable widget/panel
2. **Cross-Platform First** - Single codebase runs identically on Linux, macOS, Raspberry Pi OS, and future Windows support
3. **Lightweight & Fast** - Native performance with minimal resource footprint
4. **No Privilege Escalation** - Core features work without sudo/admin privileges
5. **Extensible by Design** - Easy to add new monitoring widgets and utilities
6. **Pure Rust Preferred** - Use Rust crates over external commands when possible
7. **Platform Abstraction** - Clean separation between business logic and OS-specific operations

### Inspiration & Use Cases

**Dashboard & Hub Concept:**

Lantern Hub is a unified dashboard - a common entry point for monitoring and utilities:

- **Like YaST or GNOME Settings** - unified interface for multiple tools, but for monitoring instead of configuration
- **Like Raycast or Alfred** - quick access hub, but with persistent monitoring panels instead of just quick actions
- **Like Conky or GeekTool** - desktop monitoring, but interactive and modular instead of static widgets
- **Like Grafana or Netdata** - monitoring dashboards, but lightweight, offline-first, and personal-scale
- **Similar to AI assistant apps (ChatGPT, Siri)** - single place to access multiple capabilities

**The Core Idea:** One native application where you compose the monitoring and utility widgets you need, instead of running separate apps for each task.

**Primary Use Cases:**

- Network administrators monitoring local networks
- Developers testing applications across different IPs/hostnames
- Self-hosted service operators managing local infrastructure
- Testing PWAs with self-signed certificates via custom hosts entries
- System tinkerers wanting a consolidated monitoring hub
- Raspberry Pi operators needing lightweight system monitoring
- Anyone wanting a personal dashboard for common tasks

**Future Expansion Possibilities:**

- Personal productivity hub (timers, countdowns, task tracking)
- Email monitoring dashboard
- File indexing and quick launcher
- System resource charting and historical data
- AI assistant integration for intelligent monitoring
- Custom widget development by users

## Technology Stack

### Core Technologies (Mandatory)

- **Language:** Rust (stable channel)
- **GUI Framework:** [egui-desktop](https://github.com/PxlSyl/egui-desktop) - Desktop application framework built on egui
- **Service Architecture:** [singleton-registry](https://github.com/dominikj111/singleton-registry) - Dependency injection pattern for service management
- **Async Runtime:** tokio

### Implementation Approach

**Business Logic:**

- Pure Rust implementation for cross-platform compatibility
- Platform abstraction layer for OS-specific operations
- Prefer Rust crates over external commands when available

**System Integration:**

- Use Rust crates for networking, file I/O, and system operations
- Bash/Python scripts as fallback for platform-specific tasks (easier to maintain/manage)
- No sudo/admin privileges required for core features (deferred to later iterations)

### Planned Crates

**Networking (as needed):**

- `local-ip-address` - Local network interface IP detection
- `reqwest` - HTTP client for public IP detection  
- `surge-ping` or `fastping-rs` - ICMP ping for LAN scanning
- `trust-dns-resolver` - DNS resolution for hostname lookup

**Data & Utilities:**

- `serde`, `serde_json`, `toml` - Serialization and configuration
- `anyhow` or `thiserror` - Error handling
- `chrono` - Date/time handling
- `log` + `env_logger` - Logging
- `dirs` - Cross-platform paths

**Future Possibilities:**

- `notify` - Filesystem watching (hosts file changes)
- `lettre` - Email client (SMTP/IMAP/POP3)
- `tray-icon` - System tray integration
- `rfd` - Native file dialogs
- `plotters` or `egui_plot` - Data visualization and charting
- `tantivy` - Full-text search engine (file indexing)
- `ollama-rs` - Local LLM integration (AI assistant)

**Platform Specific:**

- `winapi` - Windows-specific operations
- `cocoa` - macOS-specific operations  
- `x11` or `wayland-client` - Linux-specific operations

## Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────┐
│                  Presentation Layer                      │
│                    (egui GUI)                            │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌─────────┐ │
│  │IP Panel  │  │Scanner   │  │Hosts     │  │Timer    │ │
│  │Widget    │  │Widget    │  │Widget    │  │Widget   │ │
│  └──────────┘  └──────────┘  └──────────┘  └─────────┘ │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐              │
│  │Email     │  │Chart     │  │Launcher  │   [Future]   │
│  │Widget    │  │Widget    │  │Widget    │              │
│  └──────────┘  └──────────┘  └──────────┘              │
└─────────────────────────────────────────────────────────┘
                         ↕
┌─────────────────────────────────────────────────────────┐
│              Service Layer (Business Logic)              │
│         Managed via singleton-registry                   │
│  ┌────────────────┐  ┌────────────────┐                │
│  │NetworkService  │  │HostsService    │                │
│  │- IP detection  │  │- File reading  │                │
│  │- LAN scanning  │  │- Entry parsing │                │
│  │- Host discovery│  │- Search/filter │                │
│  └────────────────┘  └────────────────┘                │
│  ┌────────────────┐  ┌────────────────┐                │
│  │TimerService    │  │ConfigService   │                │
│  │- Countdown     │  │- Persistence   │                │
│  │- Stopwatch     │  │- Settings mgmt │                │
│  │- Notifications │  │- Theme support │                │
│  └────────────────┘  └────────────────┘                │
└─────────────────────────────────────────────────────────┘
                         ↕
┌─────────────────────────────────────────────────────────┐
│           Platform Abstraction Layer                     │
│                                                           │
│  ┌──────────────────────────────────────────────────┐  │
│  │         CommandExecutor Trait                     │  │
│  │  - execute(cmd) -> Result                        │  │
│  │  - requires_elevation(cmd) -> bool               │  │
│  │  - platform() -> Platform                        │  │
│  └──────────────────────────────────────────────────┘  │
│           ↕                ↕              ↕              │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐   │
│  │LinuxExecutor │ │MacOSExecutor │ │GenericExecutor│   │
│  └──────────────┘ └──────────────┘ └──────────────┘   │
└─────────────────────────────────────────────────────────┘
                         ↕
┌─────────────────────────────────────────────────────────┐
│              System Integration Layer                    │
│                                                           │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │Rust Crates   │  │Bash Scripts  │  │Python Scripts│  │
│  │(preferred)   │  │(fallback)    │  │(optional)    │  │
│  └──────────────┘  └──────────────┘  └──────────────┘  │
└─────────────────────────────────────────────────────────┘
```

### Widget Architecture

Each widget follows a consistent pattern:

```rust
pub trait Widget {
    /// Unique identifier for this widget
    fn id(&self) -> &str;
    
    /// Display name shown in UI
    fn title(&self) -> &str;
    
    /// Render the widget's UI
    fn ui(&mut self, ui: &mut egui::Ui, ctx: &egui::Context);
    
    /// Update widget state (called on background thread)
    fn update(&mut self);
    
    /// Whether this widget should auto-refresh
    fn auto_refresh(&self) -> bool;
    
    /// Refresh interval in seconds
    fn refresh_interval(&self) -> u64;
    
    /// Cleanup resources
    fn cleanup(&mut self);
}
```

**Widget Lifecycle:**

1. **Initialization** - Widget created and registered
2. **Update Loop** - Background async updates via tokio
3. **Render Loop** - UI rendered in main thread via egui
4. **Cleanup** - Resources released on widget close

### Platform Abstraction Design

```rust
/// Platform abstraction for system commands
pub trait CommandExecutor: Send + Sync {
    /// Execute a platform-specific command
    fn execute(&self, cmd: &SystemCommand) -> Result<CommandOutput>;
    
    /// Check if command requires elevation (sudo/admin)
    fn requires_elevation(&self, cmd: &SystemCommand) -> bool;
    
    /// Get current platform identifier
    fn platform(&self) -> Platform;
}

/// System commands abstraction
pub enum SystemCommand {
    GetLocalIP,
    GetPublicIP,
    ScanNetwork { subnet: String, timeout_ms: u64 },
    ReadHostsFile,
    PingHost { ip: String, count: u32 },
    ResolveHostname { hostname: String },
    // Future: WriteHostsFile, RestartService, etc.
}

/// Platform identifiers
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum Platform {
    Linux,
    MacOS,
    RaspberryPi,  // Detected via ARM + Linux
    Windows,      // Future support
    Unknown,
}

/// Command execution result
pub struct CommandOutput {
    pub stdout: String,
    pub stderr: String,
    pub exit_code: i32,
    pub duration: Duration,
}
```

**Implementation Strategy:**

1. **Prefer Pure Rust** - Use Rust crates (local-ip-address, surge-ping) for maximum portability
2. **Abstract OS Commands** - When Rust solutions insufficient, abstract via CommandExecutor
3. **Fallback Chain** - Try Rust crate → platform command → generic fallback
4. **Script Helpers** - Maintain bash/python scripts in `scripts/` for complex operations
5. **Runtime Detection** - Detect OS at startup, instantiate appropriate executor
6. **Zero Elevation** - Core features never require sudo/admin privileges

## Project Structure

**Current (Initial Development):**

```
lantern-hub/
├── Cargo.toml
├── README.md
├── LICENSE
├── CLAUDE.md           # AI assistant context prompts
├── proposal.md         # This document
├── .gitignore
└── src/                # Source code (to be developed)
    ├── main.rs
    ├── lib.rs
    └── ...
```

**Planned Structure (As Development Progresses):**

```
lantern-hub/
├── Cargo.toml
├── README.md
├── LICENSE
├── proposal.md
├── CLAUDE.md
├── .gitignore
├── .github/            # CI/CD workflows (when ready for releases)
├── src/
│   ├── main.rs         # Application entry point
│   ├── lib.rs
│   ├── ui/             # Widget implementations
│   ├── services/       # Business logic (via singleton-registry)
│   ├── platform/       # OS abstraction layer
│   ├── models/         # Data structures
│   └── utils/          # Helper functions
├── scripts/            # Platform-specific bash/python helpers
├── assets/             # Icons, fonts, resources
├── config/             # Default configuration templates
└── tests/              # Unit and integration tests
```

**Note:** Structure will evolve as development progresses. Focus is on establishing clean separation of concerns through the modular architecture.

## Feature Ideas (Evolving)

These are the feature areas the project is oriented around. Details are intentionally flexible and will adapt during implementation.

**Core Monitoring Widgets:**

- IP Information Panel (local/public IPs, interfaces)
- LAN Network Scanner (discover active hosts, hostname resolution)
- Hosts File Viewer (read-only initially, optional edit later with elevation)

**Productivity Widgets:**

- Timers, countdowns, stopwatch, clocks
- Personal management utilities (e.g., tasks, notes)

**Future Possibilities:**

- System resource charts (CPU/memory/disk)
- Email checking
- App launcher and quick actions
- File indexing and search
- AI assistant integration
- Plugin/extension system

## Development Approach

### Current Phase: MVP Foundation

**Status:** Initial project structure established, building core functionality

**Immediate Focus:**

- ✅ Project setup and architecture
- 🔄 Building first working widgets
- 🔄 Establishing widget patterns and service layer

**MVP Goals:**

- Working UI with basic widget framework
- Demonstration of core monitoring capabilities (IP info, network scanning, hosts viewer)
- Simple productivity widgets (timers, clocks)
- Clean separation between business logic and platform-specific code

### Evolution Path

The project will evolve organically based on needs and feedback. General direction:

**Near-term (Post-MVP):**

- Release definitions and versioning strategy
- Contribution guidelines establishment
- Additional widget development (email monitoring, system resources, etc.)
- Configuration persistence
- Platform testing (Linux, macOS, Raspberry Pi)

**Mid-term Possibilities:**

- Advanced networking features (service detection, continuous monitoring)
- Data visualization and charting
- Enhanced productivity tools (task tracking, notes)
- File indexing and quick launcher
- System tray integration

**Long-term Vision:**

- AI assistant integration (local LLM via Ollama)
- Plugin/extension system for custom widgets
- Community-contributed widgets
- Package manager distribution (Homebrew, AUR, etc.)
- Cross-platform releases (including Windows)

**Note:** Specific timelines and features will be determined as the project matures. The roadmap remains flexible to adapt to user needs and technical discoveries.

## Engineering Notes (High Level)

This section intentionally stays non-prescriptive. It captures constraints and intent rather than fixed targets.

**Performance & Footprint:**

- Keep the app lightweight and responsive (especially on Raspberry Pi)
- Avoid unnecessary dependencies and background work

**Platforms:**

- Linux + macOS + Raspberry Pi first; Windows later

**Security & Permissions:**

- Core functionality should work without sudo/admin privileges
- Treat user input as untrusted (IP ranges, hostnames, paths)
- Avoid shell injection in any command execution paths
- Explicitly avoid offensive/pen-test style features

**Error Handling:**

- Prefer clear, actionable user-facing errors
- Log details for debugging; avoid panics for recoverable cases

**Testing:**

- Unit tests for parsing/utility logic
- Manual cross-platform smoke testing while the UI is young

**Distribution:**

- Define releases and packaging after a working MVP exists

## Documentation Approach

**Current Stage:**

- **README.md** - Project overview, status, vision, building instructions
- **proposal.md** - This document - vision, architecture, technical planning
- **CLAUDE.md** - AI assistant context prompts for consistent development assistance

**As Project Matures:**

- Inline code documentation (rustdoc)
- Architecture documentation (as patterns solidify)
- Widget development guide (when widget API stabilizes)
- Contributing guidelines (when ready for community contributions)
- User guides and tutorials (post-MVP)

Documentation will evolve organically based on project needs rather than following a rigid plan.

## Non-Goals & Explicit Exclusions

### Out of Scope

1. **System Configuration** - Lantern Hub monitors, doesn't configure (use YaST, etc.)
2. **VPN/Proxy Management** - Complex networking beyond monitoring scope
3. **Firewall Management** - Security critical, use OS tools
4. **Packet Capture** - Use Wireshark, tcpdump (requires privileges)
5. **Wireless Configuration** - Use NetworkManager, system preferences
6. **Database Administration** - Different problem domain
7. **Web Server** - Not a server application
8. **Remote Desktop** - Screen sharing out of scope
9. **Password Management** - Use dedicated password managers
10. **Antivirus/Malware Scanning** - Security tools domain

### Intentional Limitations

- **No Cloud Sync** - All data stored locally (privacy first)
- **No Telemetry** - No usage tracking, metrics collection
- **No Automatic Updates** - User-initiated updates only (security)
- **No Sudo by Default** - Core features don't require elevation
- **No Network Attacks** - Ethical tool only (no pen-testing features)

## Success Indicators

### MVP Validation

**Core Functionality:**

- Application builds and runs on target platforms (Linux, macOS, Raspberry Pi)
- Widget framework allows easy addition of new monitoring panels
- Service layer cleanly separates business logic from platform concerns
- Basic monitoring widgets operational (IP info, network scan, hosts viewer)

**Code Quality:**

- Clean compilation with minimal warnings
- Core patterns established and documented
- Platform abstraction working as designed
- Maintainable codebase structure

**User Experience:**

- Intuitive widget-based interface
- Responsive UI during background operations
- Graceful error handling
- Natural workflow for common tasks

### Long-Term Health Indicators

**Project Maturity:**

- Stable API for widget development
- Active development and maintenance
- Growing feature set based on real needs
- Community interest and engagement

**Distribution:**

- Available through multiple channels (source, releases, package managers)
- Cross-platform compatibility maintained
- Regular updates and bug fixes
- Clear documentation and examples

**Note:** Specific metrics (star counts, user numbers, etc.) are not primary goals. Focus remains on building a useful, maintainable tool that serves real monitoring needs.

## Risk Analysis & Mitigation

### Technical Risks

**Risk: Platform-Specific Bugs**

- *Likelihood:* High
- *Impact:* Medium
- *Mitigation:* Automated testing on all platforms via CI/CD, beta testing program

**Risk: Dependency Breakage**

- *Likelihood:* Medium
- *Impact:* Medium
- *Mitigation:* Lock dependencies, monitor advisories, maintain fallback implementations

**Risk: Performance Issues on Raspberry Pi**

- *Likelihood:* Medium
- *Impact:* Medium
- *Mitigation:* Performance profiling, optimize critical paths, reduced feature set if needed

**Risk: egui Breaking Changes**

- *Likelihood:* Low
- *Impact:* High
- *Mitigation:* Pin to stable egui version, monitor release notes, gradual upgrades

### Security Risks

**Risk: Command Injection in Platform Layer**

- *Likelihood:* Low
- *Impact:* Critical
- *Mitigation:* Strict input validation, avoid shell execution, use Rust crates

**Risk: Malicious Hosts File Content**

- *Likelihood:* Low
- *Impact:* Low (read-only)
- *Mitigation:* Sanitize display output, warn on unusual entries

**Risk: Network Scanning Abuse**

- *Likelihood:* Low
- *Impact:* Medium
- *Mitigation:* Rate limiting, user warnings, responsible disclosure

### Project Risks

**Risk: Scope Creep**

- *Likelihood:* High
- *Impact:* High
- *Mitigation:* Strict phase planning, clear non-goals, community feedback

**Risk: Maintainer Burnout**

- *Likelihood:* Medium
- *Impact:* High
- *Mitigation:* Phased development, community contributions, clear roadmap

**Risk: Low Adoption**

- *Likelihood:* Medium
- *Impact:* Medium
- *Mitigation:* Marketing (Show HN, Reddit), quality documentation, solve real problems

## Future Vision (2-5 years)

### Ecosystem Growth

**Plugin Marketplace:**

- Curated collection of community widgets
- Easy installation/management from UI
- Sandboxed execution for safety
- Revenue sharing for plugin authors (optional)

**Enterprise Features:**

- Multi-workstation monitoring
- Centralized configuration management
- LDAP/SSO integration
- Audit logging
- Compliance reporting

**Cloud Integration (Optional):**

- Sync settings across devices (opt-in)
- Remote monitoring (self-hosted backend)
- Team collaboration features
- Mobile companion app (view-only)

### Platform Expansion

**Windows Support:**

- Full feature parity with Linux/macOS
- Windows-specific widgets (Registry viewer, etc.)
- MSIX installer for Microsoft Store

**Mobile Platforms:**

- iOS/Android companion apps (view-only)
- SSH tunnel for secure remote access
- Push notifications for alerts
- Touch-optimized UI

### Advanced Features

**AI-Powered Insights:**

- Anomaly detection in network traffic
- Predictive alerts ("Host X usually down at this time")
- Natural language queries
- Automated troubleshooting suggestions

**Integration Ecosystem:**

- Home Assistant integration
- Prometheus/Grafana exporters
- Slack/Discord webhooks
- IFTTT/Zapier connectors

**Professional Tools:**

- Network documentation generator
- Compliance checker (CIS benchmarks)
- Change tracking and audit logs
- SLA monitoring and reporting

## Conclusion

**Lantern Hub** is a cross-platform monitoring dashboard built with Rust and egui, inspired by YaST's unified control center approach but focused on monitoring rather than system configuration.

The project emphasizes:

- **Modular widget architecture** for composable monitoring panels
- **Lightweight native performance** without Electron overhead
- **Cross-platform compatibility** (Linux, macOS, Raspberry Pi)
- **Pure Rust business logic** with clean platform abstraction
- **Flexible evolution** based on real needs rather than rigid planning

**Current Status:** Early development phase - establishing core architecture and widget patterns.

The roadmap will evolve organically as the project matures. Initial focus is on a working MVP that demonstrates the widget framework and core monitoring capabilities.

---

**Document Version:** 1.0  
**Created:** 2026-02-13  
**Status:** Living Document - Evolving with Project  

**Maintainer Notes:**

- This proposal captures the vision and technical approach
- Specific features and timelines will adapt based on development progress
- Architecture decisions and patterns documented as they solidify
- Community input welcomed as project develops
