# Idea Capture

A Claude skill that saves a passing idea to your private GitHub repository without breaking your flow.

Type `/idea` followed by the thought, or say "capture this idea" in the middle of other work. Claude saves your exact words as a GitHub issue, confirms in one line, and carries on with what it was doing.

```text
You     Fix the bug in cart.py. Oh and capture this idea: what if checkout
        said "you saved $5" next to the total?

Claude  Saved: Show savings at checkout (#7)
        Now the bug. total() was overwriting the running total...
```

## What it does

- **Keeps your words.** The issue body is what you typed, in the language you typed it. Only the title is a summary.
- **Stays private.** It checks that the repository is private before every save, and refuses to write to a public one.
- **Follows you.** Ideas live on GitHub, so they outlast a cloud session and you can read them on any device.
- **Tells you when it fails.** If GitHub can't be reached, Claude says the idea is not saved and gives you the text back.

## Install

**Claude Code**

```bash
git clone https://github.com/Blu3524/idea-capture.git ~/.claude/skills/idea
```

Keep the folder name `idea`: it becomes the `/idea` command.

**Claude app**

Download `SKILL.md`, put it in a folder named `idea`, zip the folder, and upload the zip on the skills page in settings. Whether you can upload skills depends on your account or organization.

## Set up

1. Give Claude access to GitHub. Either sign in to the [GitHub CLI](https://cli.github.com) with `gh auth login`, or connect a GitHub connector that can create issues.
2. Create a private repository named `ideas`. If you skip this step, Claude offers to create it the first time you save an idea.

To use a different repository, set `IDEAS_REPO`:

```bash
export IDEAS_REPO="your-name/your-private-repo"
```

## Use

| To do this | Say |
|---|---|
| Save an idea | `/idea a quiet hours mode for parents` |
| Save one while Claude is working | "Capture this idea: ..." |
| See recent ideas | "What ideas have I saved?" |
| Find an idea | "Find my ideas about checkout" |
| Archive an idea | "Archive idea 12" |

Each idea gets the label `idea` and up to two topic labels, so you can also browse and filter on the Issues page of your repository. Archiving closes the issue. Nothing is deleted.

## Limits

- Saving needs a network connection. There is no offline queue.
- Your ideas are readable by anyone you give access to the private repository.
- Claude picks the title and topic labels. Edit them on GitHub if they miss the point.

## License

[MIT](LICENSE)
