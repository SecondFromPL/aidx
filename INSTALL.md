# Installing aidx (instructions for an AI agent)

You are installing aidx for the user: a local search index over their Claude Code and Codex sessions, folders on disk and saved facts. Follow the steps in order. Everything stays on the user's machine.

1. Check Python: `python --version` (or `python3`). It must be 3.9 or newer. If it is missing, stop and tell the user.
2. Clone into the user's home folder. If `~/.ai-index` already exists, run `git -C ~/.ai-index pull` instead.
   ```sh
   git clone https://github.com/SecondFromPL/aidx ~/.ai-index
   ```
3. Run the self-test. It must print `selftest OK`. If it fails, stop and show the user the error.
   ```sh
   python ~/.ai-index/aidx.py selftest
   ```
4. Ask the user which folders hold their assets (dumps, firmware, downloads, project folders on other drives). The default is Desktop, Documents and Downloads in their home folder. If they name others, write them to `~/.ai-index/config.json`:
   ```json
   { "roots": ["D:\\", "C:\\Users\\me\\Downloads"], "depth": 4 }
   ```
5. Run the installer. It appends a short instruction block to `~/.claude/CLAUDE.md` and `~/.codex/AGENTS.md`, adds a `UserPromptSubmit` hook to `~/.claude/settings.json` and `~/.codex/hooks.json`, and indexes the full history. It only adds what is missing, skips a tool that is not installed, and never overwrites a settings file. Tell the user it edits these files before you run it. Indexing takes a few minutes per gigabyte of session files, so run it in the background if you can.
   ```sh
   python ~/.ai-index/aidx.py install
   ```
6. Verify: `python ~/.ai-index/aidx.py projects` must list the user's projects.
7. Tell the user: what was changed (the files from step 5), that a new agent session is needed for the hook to load, and that Codex may ask them to trust the new hook.

Do not commit or upload `index.db`, `notes.jsonl` or `config.json`. They hold the user's conversations and paths.
