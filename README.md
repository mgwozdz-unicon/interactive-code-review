# Interactive Code Review

A skill for [Claude Code](https://claude.com/claude-code) that turns reviewing a pull request into a spoken, step-by-step walkthrough. You still read every changed line. Claude opens each change as a diff in VS Code, explains it aloud in a few plain sentences, answers your questions by checking the code or running the tests, and writes down the notes you decide on.

It was built for long review days: a voice keeps you attentive deep into a large diff, the explanations make code in a less familiar language or framework quicker to follow, and a tracker lets you trust that a finished walkthrough covered every changed line.

The process and its defaults were worked out over more than forty walkthroughs of real pull requests, first rounds and re-reviews, in Python and TypeScript codebases, ranging from under 100 to over 3,700 changed lines.

## What you get

- Each changed block opened as a before/after diff, one block per turn, one file at a time. You say "next", ask a question, or dictate a note.
- A progress file (a checklist of files with a percentage) that updates as you go.
- A notes file, one section per file, that becomes the raw material for your review comment.
- Answers backed by runs where possible. "Is this test needed?" is settled by removing the code it guards and seeing whether the test fails.
- Support for a second round after the author pushes fixes, including after a rebase or squash.

Claude never posts anything. The review comment is yours to write and post.

## Pros and Cons

| Pros | Cons and Risks |
| --- | --- |
| A voice keeps you attentive deep into a long diff, when reading silently has stopped working | It is easy to become complacent and end up just listening, saying "next", and no longer reviewing. The explanation is Claude's reading of the code, and it can be wrong. You are still the reviewer, and the review comment goes out under your name |
| Explanations make code in a less familiar language or framework quicker to follow | Hearing an explanation is not the same as reading the code. Read each line as it is explained, and do not accept a block you have not looked at |
| The tracker shows that every changed line was covered | Covered means presented and acknowledged, not understood. The tracker cannot tell the difference |
| Questions get answers backed by a run of the tests where possible | Answers given from reading alone can be wrong. Ask what an answer was checked against |
| Notes are written down as you go, so nothing is lost by the end of a large PR | It is slower than reading alone when the PR is short and/or your mind is fresh. One block per turn has a cost |

Two habits that keep the cons in check:

- **Pause it and read on your own while you are not tired yet.** You can read ahead at any point and say where you got to ("I've read to line 300", "I finished this file"). Claude marks that part as covered and picks up from there. Use the voice for the stretches where your attention is fading, not as a replacement for reading.
- **Push back.** Ask "is this necessary?", "is this a duplicate?", "what did you check that against?". The walkthrough is most useful when you question it.

## Requirements

| Need | Why |
| --- | --- |
| Claude Code, running in VS Code or in a terminal next to it | It drives the walkthrough |
| VS Code with the `code` command | Changes are shown as diffs there |
| Speech (required) | The [Markdown TTS extension](https://marketplace.visualstudio.com/items?itemName=abhishekshr.markdown-tts) is recommended. On macOS the built-in `say` command is the fallback. Setup steps are in `skills/interactive-code-review/references/speech.md`. Pick your own voice and speed: you will listen to it for hours. I personally prefer using the macOS voice "Evan (Enhanced)" at 1.2x speed |
| macOS, for automatic line jumps | The editor is moved with keystrokes, which needs the Accessibility permission (System Settings, Privacy & Security, Accessibility) for the app Claude Code runs in. On Windows and Linux the diff still opens, and Claude tells you the line number to go to |
| `git`, `python3`, and the `gh` command | Reading the PR and tracking progress. No Python packages are needed |

Automatic line jumps have been used on macOS only. On other systems, expect to move to each line yourself.

## Install

The skill is the `skills/interactive-code-review` folder of this repository. Use either way below.

**With the `skills` installer** ([vercel-labs/skills](https://github.com/vercel-labs/skills), needs Node.js):

```
npx skills add mgwozdz-unicon/interactive-code-review
```

Run it from a project folder to install the skill for that project, or add `-g` to install it for all your projects.

**By hand**, for all your projects:

```
git clone https://github.com/mgwozdz-unicon/interactive-code-review.git
cp -R interactive-code-review/skills/interactive-code-review ~/.claude/skills/
```

To share it with a team instead, copy the same folder into the project's `.claude/skills/` folder.

Then ask Claude Code to list its skills. `interactive-code-review` should be among them.

## Use

In Claude Code, from the folder that holds your checkout:

> Let's do interactive code review of this PR: <PR link>

The first time, Claude checks that speech works and asks where to keep review folders.

## The files it creates

Each PR gets a review folder. Claude's first reply links the files in it, so you can open them with a click. None of them is required reading, but two are worth keeping open while you review:

| File | What it is |
| --- | --- |
| `review-progress.md` | The checklist of changed files with a percentage done. It updates after every block you acknowledge. Claude keeps it open on the left side of VS Code, with the diff on the right |
| `review-notes.md` | Your notes, one section per file. Open it if you like to watch a note appear as you dictate it. It becomes the raw material for your review comment |
| `pr-body.md`, `prior-reviews.md`, a ticket extract | The PR description, earlier reviews and comments, and the ticket's acceptance criteria, saved when the review was set up |
| `before/` and `walkthrough/` | The "before" side of each diff and the tracker's own state. You do not need to open these |

On macOS, Claude opens `review-progress.md` in the left editor group and each diff in the right one. On other systems, or when that step is skipped, do it by hand: VS Code opens a file in whichever editor group has your cursor, so split the editor, click into the left group, and open `review-progress.md` from the link.

## Make it yours

`skills/interactive-code-review/preferences.md` holds the default style: how long an explanation is, how tests are presented, the editor layout. To change a default for yourself, create `~/.claude/interactive-code-review-preferences.md` and write your own version of the line there. During a walkthrough you can also say "note for next time" and Claude will offer to add it.

A team can add a `project.md` next to `SKILL.md` for project-wide additions: where review folders live, which AI review command to run after the walkthrough, how to find a ticket's acceptance criteria.

## Layout

```
skills/interactive-code-review/
├── SKILL.md              the walkthrough's instructions
├── preferences.md        default style
├── references/
│   ├── before-side.md    choosing the base commit (stacked PRs, rebases, second rounds)
│   └── speech.md         speech setup
└── scripts/
    ├── common.py         helpers shared by the scripts below
    ├── setup_review.py   creates a review folder
    ├── progress.py       tracks changed blocks and writes the progress file
    └── nav.py            opens a diff in VS Code and jumps to a line
```
