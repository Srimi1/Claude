# Exploration: lil-agents

**Repository:** https://github.com/ryanstephen/lil-agents  
**Explored:** 2026-04-04

## What It Is

lil-agents is a macOS dock application written in Swift. It renders animated characters (Bruce and Jazz) that walk above the macOS Dock. Clicking a character opens a themed terminal popover for chatting with an AI CLI tool.

## Architecture Overview

```
LilAgentsApp.swift
    └── LilAgentsController          ← Central coordinator
            ├── CVDisplayLink tick   ← ~60fps animation loop
            ├── WalkerCharacter[]    ← One per character (Bruce, Jazz)
            │       ├── AVPlayerLayer   ← Transparent HEVC walk cycle
            │       ├── NSWindow        ← Borderless, status-bar level
            │       ├── TerminalView    ← Chat UI with Markdown rendering
            │       └── AgentSession    ← AI provider backend
            └── Dock geometry logic  ← Reads NSUserDefaults for tile size
```

### Key Files

| File | Role |
|------|------|
| `LilAgentsController.swift` | Starts display link, creates characters, calculates dock geometry, handles multi-monitor |
| `WalkerCharacter.swift` | Character state machine: walking ↔ paused, popover open/close, thinking bubbles, collision avoidance |
| `AgentSession.swift` | `AgentSession` protocol + `AgentProvider` enum (factory for session objects) |
| `ClaudeSession.swift` | Spawns `claude` CLI with `--output-format stream-json --input-format stream-json`; parses NDJSON |
| `GeminiSession.swift` | Spawns `gemini` CLI; handles JSONL or plain-text fallback; filters spinner noise from stderr |
| `CodexSession.swift` | OpenAI Codex CLI integration |
| `CopilotSession.swift` | GitHub Copilot CLI integration |
| `OpenCodeSession.swift` | OpenCode CLI integration |
| `ShellEnvironment.swift` | Spawns `zsh -l -i` to capture login PATH; finds binaries; strips `CLAUDECODE` env vars |
| `TerminalView.swift` | NSView chat terminal; Markdown renderer (headers, code blocks, bold, links); slash commands |
| `PopoverTheme.swift` | Four themes: Peach (default), Midnight, Cloud, Moss; persisted via UserDefaults |

## AgentSession Protocol

All AI backends conform to a single protocol:

```swift
protocol AgentSession {
    var isRunning: Bool { get }
    var isBusy: Bool { get }
    var history: [AgentMessage] { get }

    // Callbacks
    var onText: ((String) -> Void)? { get set }
    var onError: ((String) -> Void)? { get set }
    var onToolUse: ((String) -> Void)? { get set }
    var onToolResult: ((String) -> Void)? { get set }
    var onSessionReady: (() -> Void)? { get set }
    var onTurnComplete: (() -> Void)? { get set }
    var onProcessExit: (() -> Void)? { get set }

    func start()
    func send(message: String)
    func terminate()
}
```

`AgentProvider` is an enum with a `createSession()` factory method, making it trivial to add new providers.

## Claude Integration Detail

`ClaudeSession` communicates with the `claude` CLI using structured JSON streams:

- **Launch args:** `--output-format stream-json --input-format stream-json`
- **Send:** serialises `{"type":"user","message":"..."}` to stdin
- **Receive:** parses NDJSON line-by-line, handling `system`, `assistant`, `user`, and `result` message types
- **Tool calls:** extracts command/file/pattern params into a human-readable summary shown in the terminal

## Walking Animation

Each character moves left↔right above the dock using an easing model with three phases:
1. **Acceleration** — ease in from rest
2. **Constant speed** — steady walk
3. **Deceleration** — ease out before stopping

Progress is tracked in pixels (not fractions) for consistent visual speed regardless of dock width changes. Sibling collision avoidance keeps Bruce and Jazz from overlapping.

## Shell Environment Handling

`ShellEnvironment.resolve()` spawns `zsh -l -i` and captures the complete login environment once, then caches it. This ensures CLI binaries installed via Homebrew or `~/.local/bin` are discoverable even when the app is launched from Finder rather than a terminal.

A notable detail: `CLAUDECODE` and `CLAUDE_CODE_ENTRYPOINT` environment variables are stripped before spawning child processes to prevent the Claude CLI from detecting itself as already running inside Claude Code.

## Themes

| Theme | Inspiration |
|-------|-------------|
| Peach | Default, playful |
| Midnight | Teenage Engineering aesthetic |
| Cloud | Wii-inspired |
| Moss | Classic iPod styling |

Each theme defines ~17 color properties. The Peach theme additionally supports a `withCharacterColor()` modifier for per-character accent colors.

## Terminal Slash Commands

| Command | Effect |
|---------|--------|
| `/clear` | Clears chat history |
| `/copy` | Copies conversation to clipboard |
| `/help` | Shows available commands |

## Build & Requirements

- **Language:** Swift (AppKit, AVFoundation)
- **Minimum macOS:** Sonoma 14.0
- **Architecture:** Universal binary (Apple Silicon + Intel)
- **Build:** Open `lil-agents.xcodeproj` in Xcode, run the `LilAgents` scheme
- **Runtime deps:** At least one supported CLI (`claude`, `codex`, `copilot`, `gemini`, or `opencode`)
- **Auto-update:** Sparkle framework via `appcast.xml`

## Notable Design Decisions

1. **No network calls from the app** — all AI traffic flows through locally-installed CLI subprocesses. The app itself only phones home for Sparkle update checks.
2. **CVDisplayLink for animation** — gives display-sync timing at native refresh rate rather than a fixed timer.
3. **Per-character UserDefaults keys** — each character persists its own provider and size settings independently using name-prefixed keys.
4. **Graceful binary discovery** — checks shell PATH first, then a set of well-known fallback directories, so users with non-standard installs still work.
