# Changelog

## [0.3.0] - 2026-05-29

First release of the `utrumsit/openclaw-vscode` fork, picking up upstream
(`xiaoyaner-home/openclaw-vscode`) where 0.2.x left it.

### Fixed
- **Gateway protocol v4 support (refs #2)**: `gateway-client` now advertises
  a `minProtocol: 3, maxProtocol: 4` range, so the extension connects to
  gateways on either protocol. The flapping reconnect loop against current
  OpenClaw gateways (`server.version >= 2026.5.12`) is resolved.
- **Richer connect-error diagnostics**: rejected `connect` requests now log
  `err.code` and the full `err.details` payload (e.g. `expectedProtocol: 4`),
  instead of the bare `err.message`. Diagnosing future schema bumps takes
  seconds, not hours.
- **`terminal.run` array crash (refs #1)**: clients sending `command` as an
  argv-style array (`["echo", "hello"]`) no longer crash `spawn()` with
  `file argument must be of type string`. The command is coerced to a
  shell string once at the entry point and used uniformly thereafter.
- **`agent.run` undefined-prompt crash (refs #1)**: a missing
  `params.prompt` no longer throws on `.slice()`. The CLI argv always
  receives a string.
- **Two pre-existing typecheck errors in `commands/lang.ts`**: workspace
  symbol search now compiles cleanly under `tsc --noEmit`.

### Internal
- `package.json` gains a `repository` field so `vsce package` resolves
  relative README links when building VSIX artifacts.

## [0.2.0] - 2026-02-14

### Added
- **Activity Panel**: Bottom panel showing all AI operations with intent descriptions
- **Setup Wizard**: Guided 4-step configuration (Gateway, Security, Terminal, Agent)
- **Cursor Agent CLI integration**: `vscode.agent.run` with plan/agent/ask modes
- **Model dropdown**: Load available models from Cursor CLI in Settings
- Settings Panel with full configuration UI

### Fixed
- Shell escaping for prompts with special characters (parentheses, quotes)
- Auto-connect 3-second delay for Cursor's async settings loading

## [0.1.0] - 2026-02-14

### Added
- Initial release
- 37 IDE commands: file ops, editor, language intelligence, git, testing, debug
- WebSocket Gateway connection with auto-reconnect
- Ed25519 device identity for secure pairing
- Path traversal prevention and workspace sandboxing
- Terminal command whitelist
- Status bar indicator
