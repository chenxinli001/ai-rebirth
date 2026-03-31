# AI Rebirth

> Let your new session inherit memories from past lives.

An AI agent skill that loads conversation history from a previous session into your current one. Useful for resuming interrupted work or importing context across sessions.

## Features

- **List sessions** for any project directory
- **Summary mode** (default): structured overview with stats, topics, user requests, and last conversation state
- **Full mode**: complete message chain
- **Tail mode**: last N conversation turns
- Read-only: never modifies source session data
- No external dependencies, pure Python 3

## Usage

```bash
# List sessions for a project
python3 scripts/load_session.py --project /path/to/project

# Load a session summary
python3 scripts/load_session.py --id <SESSION_UUID>

# Full message chain
python3 scripts/load_session.py --id <SESSION_UUID> --mode full

# Last 5 turns
python3 scripts/load_session.py --id <SESSION_UUID> --mode "tail 5"
```

## Install from ClawHub

```bash
clawhub install ai-rebirth
```

## How It Works

Session data is stored as JSONL files under `~/.codebuddy/projects/<project-name>/` (the default session storage path). Each line is a JSON record with a `type` field (`message`, `function_call`, `topic`, etc.).

This tool:
1. Locates session JSONL files by UUID or project path
2. Extracts `type=message` records (user and assistant messages)
3. Extracts `type=topic` records for conversation topic tracking
4. Outputs structured Markdown for easy consumption

## File Structure

```
ai-rebirth/
├── SKILL.md              # Skill definition (frontmatter + docs)
├── scripts/
│   └── load_session.py   # Core script
├── README.md
└── LICENSE
```

## License

MIT
