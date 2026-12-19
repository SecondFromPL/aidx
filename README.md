# aidx

One local search index over everything you have done with AI coding agents:

- **Sessions**: every Claude Code and Codex conversation on the machine (your messages, the agent's replies, the commands it ran).
- **Folders**: names of files in the folders you choose (dumps, firmware, projects), so the agent can find an asset you never mentioned in a chat.
- **Facts**: short notes the agent saves when it establishes something worth keeping ("this exploit works on firmware X, scripts are in folder Y").

The point: the agent searches the index before it asks you for a file you already have, or before it researches from scratch something a previous session already solved.

Single Python file, no dependencies. SQLite full-text search. Everything stays on your machine.

## Install

Needs Python 3.9+ (3.14+ to read Codex's `.zst` archives).

```sh
git clone https://github.com/SecondFromPL/aidx ~/.ai-index
python ~/.ai-index/aidx.py install
```

`install` wires aidx into Claude Code and Codex (see below) and indexes your full history. Expect a few minutes per gigabyte of session files. Later runs only read files that changed.

Or let your agent do it. Tell it:

```text
Install aidx by following https://raw.githubusercontent.com/SecondFromPL/aidx/main/INSTALL.md
```

## Use

```sh
python ~/.ai-index/aidx.py search "rndis dump"        # notes, folders, sessions
python ~/.ai-index/aidx.py show "<ref>" --grep rndis  # read a session from the results
python ~/.ai-index/aidx.py note "RNDIS CVE-2022-25375 works on kernel 5.4.123, scripts in D:\work" --path "D:\work"
python ~/.ai-index/aidx.py projects                   # all projects by last activity
```

`search` re-indexes changed sessions first, so there is nothing to schedule. Folders are rescanned once a day, or on `index --files`.

## How the agent is made to use it

`install` adds two things. Run it again any time; it only adds what is missing.

**1. Instructions** in `~/.claude/CLAUDE.md` and `~/.codex/AGENTS.md`: search the index before asking you for a file or researching from scratch, and save a note after establishing a durable fact.

**2. A `UserPromptSubmit` hook** in `~/.claude/settings.json` and `~/.codex/hooks.json`. Instructions get forgotten in long sessions. The hook runs on every prompt, repeats a one-line reminder, and prints saved notes that match the prompt.

The hook makes the reminder and matching notes certain to reach the agent. Whether the agent then runs a search is still its decision.

To undo this, run `python ~/.ai-index/aidx.py uninstall`. It removes the instructions and the hook, then asks whether to delete the `~/.ai-index` folder with your index and notes. Run without a terminal (by an agent, say) it keeps the folder unless you pass `--purge`.

## Configure

Create `config.json` next to `aidx.py` to choose the scanned folders:

```json
{ "roots": ["D:\\", "C:\\Users\\me\\Downloads"], "depth": 4 }
```

Default roots: `Desktop`, `Documents`, `Downloads` in your home folder.

## Limits

- Folder scan reads names only, 4 levels deep by default. It does not open files.
- Tool output is not indexed, only the commands and the conversation text.
- Keyword search, no embeddings. Search for the exact words that would have appeared (device model, tool name, CVE).
- Facts from old sessions are not extracted into notes. They are found through session search.

## Privacy

`index.db` and `notes.jsonl` hold the text of your conversations. They are in `.gitignore`. Do not commit them.

## Test

```sh
python aidx.py selftest
```

## License

MIT
