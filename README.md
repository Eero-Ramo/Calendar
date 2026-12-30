# Calendar

A calendar and todo app in Python, where an AI agent writes the todos and calendar entries for you.

> **Status:** early development. There is no runnable code yet.

## How it will work

1. You tell the agent what you need to do or schedule.
2. The agent turns that into todos and calendar entries.
3. The entries are saved to a separate file in `data/`, apart from the application code.

`data/` is ignored by git, so personal entries stay out of the repository.

## Setup

Requires Python 3. Create and activate a virtual environment:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

On macOS or Linux, activate it with `source .venv/bin/activate`.

Keep API keys in a `.env` file, which is also ignored by git.
