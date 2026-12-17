# Multi-Account Claude Profile Setup Guide (macOS)

This guide provides both a human-readable instruction manual and an agent-optimized JSON specification for managing completely independent, sandboxed instances of Claude Code (CLI) and Claude Desktop side-by-side for multiple accounts (e.g., `main` and `projectx`) without cross-contamination.

---

## Part 1: Human-Readable Guide

### Prerequisites & Directory Structure
Claude profiles rely on isolated storage paths. Create a dedicated directory structure to hold your configurations:
```bash
mkdir -p "$HOME/.claude-profiles"
mkdir -p "$HOME/Library/Application Support/Claude-Profiles"
```

### 1. Setting Up CLI Profile Isolation (`ccode`)
To manage multiple CLI accounts, add a dynamic shell wrapper function to your `~/.zshrc` (or `~/.bashrc`). This maps each profile to its own `CLAUDE_CONFIG_DIR`:

```bash
ccode() {
    local profile="$1"
    if [ -z "$profile" ]; then
        echo "Error: Please specify an account profile name (e.g., ccode main, ccode projectx)"
        return 1
    fi
    export CLAUDE_CONFIG_DIR="$HOME/.claude-profiles/$profile"
    shift
    claude "$@"
}
```
* **Reload terminal:** Run `source ~/.zshrc` to apply.
* **Usage:** Run `ccode main` or `ccode projectx` to log in and operate within separate terminal configurations.

### 2. Setting Up Desktop Profile Launchers (`cdesk`)
Because the Electron-based Claude Desktop app uses a default global directory, isolate each window using the `--user-data-dir` flag. Add this companion function to your `~/.zshrc`:

```bash
cdesk() {
    local profile="$1"
    if [ -z "$profile" ]; then
        echo "Error: Please specify a desktop profile name (e.g., cdesk main, cdesk projectx)"
        return 1
    fi
    
    local profile_dir="$HOME/Library/Application Support/Claude-Profiles/$profile"
    mkdir -p "$profile_dir"
    
    open -n -a "Claude" --args --user-data-dir="$profile_dir"
}
```
* **Reload terminal:** Run `source ~/.zshrc` to apply.
* **Usage:** Run `cdesk main` or `cdesk projectx` to launch concurrent, fully sandboxed desktop app windows.

### 3. Migrating Existing Session History & Data
To preserve past local history when switching to isolated profiles, copy your existing local databases and session logs over:

* **For CLI Profiles:**
  ```bash
  cp -r ~/.claude/history* ~/.claude-profiles/[profile_name]/ 2>/dev/null
  cp -r ~/.claude/*.db ~/.claude-profiles/[profile_name]/ 2>/dev/null
  ```
* **For Desktop Profiles:**
  ```bash
  cp -R "$HOME/Library/Application Support/Claude/"* "$HOME/Library/Application Support/Claude-Profiles/[profile_name]/"
  ```
  *(Note: If permission errors occur, grant Full Disk Access to your terminal app in macOS System Settings or prefix the copy command with `sudo`).*

---

## Part 2: Agent-Optimized Specification

```json
{
  "system": "macOS",
  "target_application": "Claude Code CLI & Claude Desktop",
  "objective": "Establish strict multi-account profile isolation to prevent cross-contamination of session tokens, config files, and local history databases.",
  "directories": {
    "cli_base": "~/.claude-profiles/",
    "desktop_base": "~/Library/Application Support/Claude-Profiles/"
  },
  "shell_integration": {
    "file": "~/.zshrc",
    "functions": [
      {
        "name": "ccode",
        "description": "Dynamic CLI profile isolation wrapper",
        "script": "ccode() { local profile=\"$1\"; if [ -z \"$profile\" ]; then echo \"Usage: ccode [profile]\"; return 1; fi; export CLAUDE_CONFIG_DIR=\"$HOME/.claude-profiles/$profile\"; shift; claude \"$@\"; }"
      },
      {
        "name": "cdesk",
        "description": "Dynamic Desktop Electron app isolation wrapper using --user-data-dir",
        "script": "cdesk() { local profile=\"$1\"; if [ -z \"$profile\" ]; then echo \"Usage: cdesk [profile]\"; return 1; fi; local profile_dir=\"$HOME/Library/Application Support/Claude-Profiles/$profile\"; mkdir -p \"$profile_dir\"; open -n -a \"Claude\" --args --user-data-dir=\"$profile_dir\"; }"
      }
    ]
  },
  "migration_routines": {
    "cli_migration": "cp -r ~/.claude/history* ~/.claude-profiles/{profile}/ 2>/dev/null && cp -r ~/.claude/*.db ~/.claude-profiles/{profile}/ 2>/dev/null",
    "desktop_migration": "cp -R \"$HOME/Library/Application Support/Claude/\"* \"$HOME/Library/Application Support/Claude-Profiles/{profile}/\""
  }
}
```
