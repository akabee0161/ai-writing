# ai-writing

Claude Code skills that draft a Japanese novel chapter by chapter from your character settings and chapter notes.

*[日本語の README](README.md)*

You write what happens in each scene. (The skills and the drafts are in Japanese; the English below is a translation.)

```markdown
Start in early March, in the bus office, toward evening. Akari is alone, sorting
through lost items whose storage period has run out: umbrellas, gloves, a single
shoe. At the very back of the shelf she finds an old cassette tape. The
handwritten label says "To Chihiro."
```

From that, you get a draft like this (the opening of a chapter it actually generated):

> Chapter One: The Back of the Shelf
>
> Eleven umbrellas, seven gloves, one shoe.
>
> Yuzuki Akari wrote that in the margin of the ledger and scratched her cheek with the end of her pencil. Of the seven gloves, only two pairs matched. The other three were all right hands.

## What it does

- **Sets up a story:** answer a few questions and you get the files for your characters, the overall plot, and each chapter's notes (`/novel-init`)
- **Writes drafts:** all chapters in one go, or a single chapter (`/novel-write`)
- **Revises in place:** changes only the parts you ask for and keeps the sentences you like (`--revise`)
- **Keeps voices apart:** each character can have their own first-person pronoun, verbal habits, and way of speaking
- **Checks before writing:** before it writes every chapter, it looks for chapter notes that contradict each other and for reveals whose evidence was never set up
- **Reports conflicts:** for each chapter, it tells you where your settings contradict each other and what it had to make up

## Usage

You need [Claude Code](https://claude.ai/code). Clone this repository and open Claude Code in its folder.

```bash
git clone https://github.com/akabee0161/ai-writing.git
cd ai-writing
claude
```

Try it first with the bundled sample, `novel_A`.

```
/novel-write --project novel_A
```

For your own story:

```
/novel-init                                        # answer questions to create the files
/novel-write --project <name>                      # write every chapter
/novel-write --project <name> --file chapter3.md   # write one chapter

# change only what you ask for and keep the rest of the text
/novel-write --project <name> --file chapter3.md --revise "shorten the flashback"
```

Drafts go to `projects/<name>/output/<date-time>/` and never overwrite earlier ones. The newest folder always holds the latest draft of every chapter. Changing one chapter does not update the others, but it tells you which ones may no longer fit.

## How it's built

- **A separate writer for each chapter:** when writing all chapters, each one gets a fresh subagent that does not send the text back, so the main conversation stays short however many chapters there are
- **Continuity through notes:** forms of address and who knows whom are kept in a short memo passed to the next chapter, which takes far less reading than the full text of earlier chapters
- **No silent fixes:** when instructions conflict, it keeps writing but always reports how it handled them, so you can catch mistakes in your settings without rereading everything

## Development

There is no program code, only instructions for Claude Code (skills) and a sample.

| Path | Contents |
|---|---|
| `.claude/skills/novel-init/` | How to set up a new story |
| `.claude/skills/novel-write/` | How to write drafts, the writing rules, and the check before writing |
| `projects/novel_A/` | A sample story |

Your own stories and drafts under `projects/` are ignored by Git, so back up anything you want to keep.

## Documentation (in Japanese)

- [`docs/usage.md`](docs/usage.md): file formats, writing tips, editing the continuity memo, and the draft format

## License and credits

[MIT License](LICENSE)
