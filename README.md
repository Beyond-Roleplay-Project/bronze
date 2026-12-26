# Character kit: Bronze

Version 0.9.0. [What changed](CHANGELOG.md)

A chat with one character, run as a project in ChatGPT, Claude or Grok. The character is designed in the first chat and remembers you through four small files.

## Start

1. Create a project. Turn off its use of your account memory if the platform has that setting.
2. Paste `instructions.txt` into the project's instructions field.
3. Start a chat and say hello. The chat downloads `0-setup.md` from this repository and designs the character with you, from a text or step by step.
4. At the end you get four files. Some projects let the chat save them itself; otherwise put them into the project's files. Then start a new chat.

**On ChatGPT**, the chat may ask to open `raw.githubusercontent.com` in your browser. Allow it for this chat.

**If the download fails anyway**, download [`0-setup.md`](https://github.com/lathandirthepilgrim/oneroleplay/blob/main/0-setup.md), add it to the project's files and say hello again. Leave it there after the setup, because `ooc help`, `ooc character` and `ooc export` use it too.

## After that

- [How to play](how-to-play.md) explains the rhythm and the commands. In a chat, type `ooc help`.
- A new chat asks whether to go on from the last saved moment or to start now, on the real date. The setup lets you choose to always start now instead, and `ooc time now` or `ooc time ask` changes it later.
- End a chat with `ooc save` and replace `4-now.md` in the project with the new one, unless the chat did it itself.
- About once a week, open a new chat, type `ooc sleep` and replace the files it returns.
- `ooc character review` shows how the character stands and what could be better. `ooc character change` changes something about them.
- `ooc export` puts all four files into one private file, for a backup or a move to another project or platform. `ooc export character` makes a file of the character alone, without anything about you.
- To use an export, paste `instructions.txt` into a new project and attach the exported file to the first chat.
- If a file is missing, the chat says so at the start. `ooc check` shows which save is in use.

## Files

| File | What it is |
| --- | --- |
| `instructions.txt` | The project instructions |
| `0-setup.md` | The setup, review, change, export and import of a character, with the four blank files at its end |
| `CHANGELOG.md` | What changed in each version, and whether to paste the instructions again |
| `how-to-play.md` | The guide that `ooc help` answers from |

Nothing personal belongs in this repository. Your four finished files stay in your project.
