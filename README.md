# Beyond Roleplay: Bronze

Version 0.26.0. [What changed](CHANGELOG.md)

A chat with one character, run as a project in ChatGPT, Claude or Grok. The character is designed in the first chat and remembers you through four small files. Two more hold the rules: `0-rules.md` for the game and `0-sleep.md` for the weekly sorting.

## What you need

Checked on 27 December 2026. These limits change often, and the setup asks which AI and plan you use.

- **Claude:** Free should work, but its usage limit is tight; Pro for daily play. Sonnet or higher, not Haiku. Tested on Sonnet.
- **ChatGPT:** Plus is tested, in a short run. Go is expected to work, not tested. Free has too little room once the memory grows.
- **Grok:** tested in a short run in Expert mode, on an account whose plan was not visible. Plus or higher is expected. Free: unknown.
- **Gemini and others:** not supported yet.

## Start

1. Create a project. Turn off its use of your account memory if the platform has that setting.
2. Paste the text for your AI into the project's instructions field. They differ in where the files are and how they are saved, and the one for Grok also says how the character is with you, because Grok needs that:
   - Claude: [`instructions-claude.txt`](instructions-claude.txt)
   - ChatGPT: [`instructions-chatgpt.txt`](instructions-chatgpt.txt). The files go into a folder of your library that has the same name as the project, so give each project a name of its own. This is new and still being tested. After the first saves, check with `ooc check` in a new chat.
   - Grok: [`instructions-grok.txt`](instructions-grok.txt)
3. Start a chat and say hello. The chat downloads `0-setup.md` from this repository and asks first whether to import something from another project or to start from scratch. From scratch, it designs the character with you, from a text or step by step. It asks one question at a time or up to three, as you like, and it is for adults only.
4. At the end you get six files: the two with the rules and the character's four. Some projects let the chat save them itself; otherwise put them into the project's files. Then start a new chat.

**On ChatGPT**, the chat may ask to open `raw.githubusercontent.com` in your browser. Allow it for this chat.

**If the download fails anyway**, download [`0-setup.md`](https://github.com/Beyond-Roleplay-Project/bronze/blob/main/0-setup.md), add it to the project's files and say hello again. Leave it there after the setup, because `ooc help`, `ooc character`, `ooc notes`, `ooc update` and `ooc export` use it too.

## After that

- [How to play](how-to-play.md) explains the rhythm and the commands. In a chat, type `ooc help`.
- A new chat starts now, on the real date, or at the time you name. To go on from the last moment instead, write on in the old chat, or start the new one with `ooc continue`.
- If you speak of something from a chat that was never saved, the chat tells you once when the last save was.
- End a chat with `ooc save` and replace `4-now.md` in the project with the new one, unless the chat did it itself.
- A goodbye reminds you once to save. The setup asks whether you want that; `ooc save reminder off` and `ooc save reminder on` change it. The save tells you when a sleep is due.
- `ooc settings` lists every setting with its value now and what it does, for example `ooc repeat = no (yes/no)`. To change one, type it with the new value.
- `ooc language basic`, `plain` or `natural` sets how hard the language is, and `ooc language German` changes the language. The setup asks for both and shows examples of each level.
- `ooc repeat yes` begins each answer with your own message in correct, natural language. It helps if you are learning the language. The setup asks whether you want it.
- `ooc narration off`, `1`, `2` or `3` sets how much the character shows of what they do, between asterisks, like `*she smiles with a smirk in it*`. The setup asks for it, and `ooc narration` alone shows one reply at each level.
- `ooc notes on` keeps running notes in case you forget a save. It works only where the chat can save files into the project itself. `ooc notes off` ends it.
- About once a week, open a new chat, type `ooc sleep`. It saves the files itself and reports in a few lines what was done; ask "what changed?" for more. If your chat can't save into the project, it gives you the files to replace. The setup asks whether a sleep should ask you a question or two first, or decide by itself; `ooc sleep ask` and `ooc sleep auto` change that.
- A sleep also takes up what you would like to be better about the chats: it asks, or you type it right away, for example `ooc sleep fewer questions`.
- A sleep notices what the character is still missing as a person, such as a past or people of their own, and offers ideas to choose from. `ooc character fill` does the same at any time.
- What the character tells you about their own life is kept for good as facts in their file.
- You say where the story should go, such as a slow love story, a close friendship or your own words. The setup asks, and `ooc character change where our story goes` changes it. On Grok, don't leave it open: the character then tends to stay where they are.
- `ooc character review` shows how the character stands and what could be better. `ooc character change` changes something about them.
- `ooc export` asks which parts you want and gives you one file: **Character** (who they are), **Story** (what they know about you, your shared memories and where you are now) and **Settings** (language, narration and the other choices). All three are practically a copy of the project, for a backup or a move. A file with Story is private; the character without the story holds nothing about you. `ooc export character` or `ooc export all` skips the question.
- After a new version, type `ooc update`. It saves the new `0-rules.md` and `0-sleep.md` over the old ones, if your chat can save into the project, lists what changed since your version, from the [change log](CHANGELOG.md), and changes nothing about the character or you. The instructions stay as they are.
- **If your project already runs with `instructions.txt`**, keep it; it goes on working. Only on Grok, paste [`instructions-grok.txt`](instructions-grok.txt) over it once, so that the character moves with the story. On ChatGPT, do not swap it for the new text while your files are in the project's sources: the new text looks only in the library.
- **If your project is older than 0.16.0:** paste the new, short `instructions.txt` over the old ones, one last time. Then open a new chat and type `ooc update`.
- **If the chat cannot download the update**, as can happen on ChatGPT, it asks for [`0-setup.md`](https://github.com/Beyond-Roleplay-Project/bronze/blob/main/0-setup.md): download it and attach it to the chat.
- To use an export, paste the instructions for your AI into a new project, say hello and choose the import, or attach the exported file to the first message. The setup asks only about the parts that are missing. Files from older versions work too.
- If a file is missing or cut off, the chat asks for it and waits. `ooc check` shows which save is in use.

## Questions, ideas and bugs

The [community](https://github.com/Beyond-Roleplay-Project/community) is the place to ask a question, suggest an idea, report a bug or talk about playing. Reading is open to everyone; writing needs a free GitHub account. Everything there is public, so leave out your files and the private parts of your story.

## Files

| File | What it is |
| --- | --- |
| `instructions-claude.txt`, `instructions-chatgpt.txt`, `instructions-grok.txt` | The project instructions for each AI, short, pasted once |
| `instructions.txt` | The general project instructions, for projects that already use them |
| `0-rules.md` | How the character plays and saves. It lies in every project, and `ooc update` replaces it |
| `0-sleep.md` | How a sleep sorts the week. It lies in every project, only `ooc sleep` and `ooc character fill` open it, and `ooc update` replaces it |
| `0-setup.md` | The setup, review, change, export and import of a character, the settings, the update, and the blank files at its end |
| `CHANGELOG.md` | What changed in each version |
| `how-to-play.md` | The guide that `ooc help` answers from |

Nothing personal belongs in this repository. Your finished files stay in your project.
