# CLAUDE.md

Reference notes for Claude when working in this repository.

## Project

**OTH** is the manuscript repository for **"On The Horizon"**, an original story
featuring a fictional organization called **The Focus Network**.

This is a writing project, not a software project. There is no build, test, or
lint step. Work here is drafting, revising, organizing, and keeping the story
consistent.

## Repository layout

```
OTH/
├── CLAUDE.md      # This file: guidance for Claude
└── Chapteres/     # Story chapters, one file per chapter
```

The folder name `Chapteres` is intentional; keep it as-is so paths stay stable.

## Chapter conventions

- One Markdown file per chapter inside `Chapteres/`.
- Name files with a zero-padded number so they sort in reading order:
  `01-chapter-title.md`, `02-chapter-title.md`, ... (lowercase, hyphens, no spaces).
- Start each file with a level-one heading: `# Chapter 1: Title`.
- Scene breaks inside a chapter use a line containing only `***`.

## Working with the story

- **The author owns the story.** Do not invent major plot events, character
  backstory, or lore for The Focus Network unless asked. When a gap needs
  filling, suggest options rather than committing them to the manuscript.
- **Preserve the author's voice.** When editing, keep tone, tense, and point of
  view consistent with the surrounding text. Prefer light-touch edits unless a
  rewrite is requested.
- **Stay consistent.** Before writing or revising a chapter, read the chapters
  around it so names, timelines, and established facts line up.
- **Flag, don't silently fix.** If you notice a continuity error or contradiction
  outside the scope of the request, point it out instead of changing it.

## Style

- No emojis in manuscript files or commit messages.
- Plain Markdown only; avoid HTML in chapter files.

## Git

- Keep commits focused (e.g. one chapter or one revision pass per commit).
- Use clear messages such as `Add chapter 3 draft` or `Revise chapter 1 opening`.
