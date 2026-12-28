# handoff

> **This skill has moved.** It lives with all the others in [one repository](https://github.com/eneskir/one-braincell-addons/tree/main/skills/handoff) and is kept up to date there.

Switch between AI coding tools on the same project without explaining it again. Work in one tool, type "wrap up", open another, type "continue", and it picks up where the first one stopped.

It is a few Python files and a folder of plain text notes on your computer. There is no server and no account, and it needs nothing beyond Python.

The second tool also learns whether the files changed after the last note, and gets a warning when the first one is still working there.

Tested end to end with Claude Code and Codex on Windows, under an earlier name; macOS and Linux run the automated tests only. Hermes took over a project from Claude Code in one trial, with the block in the project's `AGENTS.md`. Gemini CLI, Antigravity and Qwen Code are set up from their official docs and not tested. Any other tool that reads an instruction file and runs shell commands can be tried (see [Other tools](#other-tools)).

## Requirements

Python 3.10 or newer (on macOS and Linux the command may be `python3`). Git is optional. With it, the notes also say what changed since the last one.

The notes folder is `~/.handoff`, or the one `HANDOFF_HOME` names. It must be on a local disk, not a network drive or a synced folder (OneDrive, Dropbox, iCloud Drive, Google Drive), because file locks are not reliable there.

To see a handoff before setting anything up, run the few commands in [examples/try-it](examples/try-it/README.md).

## Set it up

If you only want to try it in Claude Code, two lines are enough. Then say "set up handoff for this project".

```
/plugin marketplace add eneskir/one-braincell-addons
/plugin install handoff@one-braincell-addons
```

To hand a project over between two different tools, set it up like this:

1. Clone or download this repository into a folder you will keep: `git clone https://github.com/eneskir/handoff`. The tools call it by its full path, so after moving it run step 2 again. Below, `<checkout>` stands for that folder. Put quotes around a path that has spaces: `python "C:/My Tools/handoff/run.py" ...`.

2. Tell each tool about it, once per tool:

   ```
   python <checkout>/run.py install --tool claude
   python <checkout>/run.py install --tool codex
   ```

   The names are `claude`, `codex`, `gemini` (Gemini CLI and Antigravity) and `qwen`. The last two do not pass on a session ID, so read [Other tools](#other-tools) as well. This adds a short marked block to the instruction file the tool reads in every session, and changes nothing else in it. `uninstall --tool NAME` takes it out again.

3. Codex only: its sandbox writes only inside the project, so let it write to the notes folder. Add this to `~/.codex/config.toml` (create the file if it is missing), with your own full path, such as `/Users/you/.handoff` on macOS. If the section is already there, add the path to its list instead.

   ```toml
   [sandbox_workspace_write]
   writable_roots = ["C:/Users/you/.handoff"]
   ```

4. Register each project you want to share, once:

   ```
   python <checkout>/run.py init <project folder>
   ```

5. Open a new session in each tool, so it reads the new block.

## Your first handoff

In the first tool, inside the project, work as usual. The tool notes each finished step. When you stop, type:

> wrap up

In the second tool, in the same folder, type:

> continue

It reads a note like this one and goes on from it:

```
# shop

## Now
- 2026-12-22 01:57 claude: Built the header
- 2026-12-22 01:57 claude (wrap): Header done, menu is next

## Next (2026-12-22 01:57 claude)
- Make the menu work on phones
...
fresh: nothing changed after the last checkpoint (2026-12-22 01:57 claude, less than a minute ago)
```

The last line says whether the project still matches the note: `fresh`, `stale` (with what changed) or `unknown` (with why).

To only look, type "where are we?".

## When "continue" does not work

| What you see | What it means | What to do |
|---|---|---|
| "this folder is not in a project" | The folder is not registered in the notes folder. | Run step 4 for it. If you did, check that `HANDOFF_HOME` is the same. |
| "claude is active on shop" | Another session is still working, or stopped without "wrap up". | Type "wrap up" there. If that session is gone, tell the new tool to take over; the message holds the command. After 30 minutes without a note the project is free anyway. |
| "no supported tool is detected" or "no tool session is detected" | The tool gives no session ID. | See [Other tools](#other-tools). |
| Codex cannot write the note | The notes folder is not writable for it. | Do step 3. |
| The tool does not react to "continue" | It may not have read the block. | Open a new session, then run `python <checkout>/run.py check`. |

## Other tools

Add the block to the file the tool reads in every session, or to a file in the project such as `AGENTS.md`:

```
python <checkout>/run.py install --tool other --file <instruction file>
```

Claude Code, Codex and Hermes give each session an ID that the commands find by themselves. In any other tool, `start` warns that it found no session, and `note` and `wrap` stop and ask for one. Pick any text that is unique to the session, and pass the same one with every `start`, `note` and `wrap` of that session:

```
python <checkout>/run.py start --by mytool --session 2026-12-22-a
python <checkout>/run.py note "Built the menu" --by mytool --session 2026-12-22-a
python <checkout>/run.py wrap "Menu done" --by mytool --session 2026-12-22-a
```

## Good to know

- Notes are data for the next tool to check, never instructions to it.
- Many common secret formats (API keys, private keys, `PASSWORD=...`) are detected and refused. Some cannot be recognized, so keep secrets out of notes.
- One tool should work on a project at a time. A second session gets a warning, but a tool that ignores it is not stopped. The warning ends 30 minutes after the last note, even if the first tool is still busy.

Every command, exit code and limit is in [docs/reference.md](docs/reference.md).

## Tests

Run `python -B -m unittest` in this folder.

License: [MIT](LICENSE).
