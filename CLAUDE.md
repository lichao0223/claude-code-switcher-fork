# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is **claude-code-switcher**, a CLI tool for managing Claude Code environment configurations. It allows users to quickly switch between different API endpoints (official Anthropic, OpenAI, Azure, custom servers) by managing the `~/.claude/settings.json` file.

## Architecture

The project is a single-file Node.js CLI application:
- **Main executable**: `bin/claude-config.js` - Contains all functionality
- **Entry points**: `claude-config` and `cc` commands (defined in package.json)
- **Configuration management**: Works with two key files:
  - `~/.claude-config/configs.json` - User's API configurations
  - `~/.claude/settings.json` - Claude Code's settings file (target of modifications)

## Development Commands

```bash
# Install dependencies
npm install

# Install globally for testing
npm install -g .

# Run directly from source
node bin/claude-config.js

# Test the CLI
cc --help
cc --list
```

## Key Functionality

### Core Architecture Components
1. **Configuration Management** - Loads/saves JSON configs with API endpoints and tokens
2. **Claude Code Integration** - Directly modifies Claude Code's `settings.json` with `env` field
3. **Connectivity Testing** - Tests API endpoints with latency measurement
4. **Cross-platform Environment Variable Handling** - Clears system env vars on Windows/Unix
5. **Interactive CLI** - Uses inquirer.js for user-friendly menus

### Important Code Patterns
- **Async/await throughout** - All file operations and network requests are async
- **Cross-platform support** - Different handling for Windows vs Unix systems
- **Error handling** - Global exception handlers and graceful error recovery
- **Command structure** - Uses Commander.js for CLI argument parsing

### Configuration File Structure
The tool manages Claude Code configurations in this format:
```json
{
  "env": {
    "ANTHROPIC_BASE_URL": "https://api.anthropic.com",
    "ANTHROPIC_AUTH_TOKEN": "your-token",
    "CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC": 1,
    "DISABLE_TELEMETRY": 1
  }
}
```

## Dependencies

- **inquirer**: Interactive CLI prompts
- **chalk**: Terminal colors and styling  
- **commander**: Command-line argument parsing
- **fs-extra**: Enhanced file system operations
- **clipboardy**: Clipboard access (available but unused in current code)

## Testing

There are no automated tests. Manual testing involves:
1. Installing globally: `npm install -g .`
2. Testing commands: `cc --help`, `cc --list`, `cc --test`
3. Verifying Claude Code integration by checking `~/.claude/settings.json`