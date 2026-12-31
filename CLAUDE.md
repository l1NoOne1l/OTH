# CLAUDE.md

Reference notes for Claude when working in this repository.

## Project

**OTH** is the manuscript repository for **"On The Horizon"**, an original
dual-timeline sci-fi/fantasy novel featuring a fictional organization called
**The Focus Network**.

This is a writing project, not a software project. There is no build, test, or
lint step. Work here is drafting, revising, organizing, and keeping the story
consistent.

**The Story Bible is the source of truth.** `Bible/OTH_Story_Bible.md` holds the
full canon: chapter map, timelines, characters, worldbuilding, open threads and
motifs. This file summarizes the *rules*. Where this file and the Bible disagree
on canon, the Bible wins. At the start of every session read the Bible's
**Quick Start** section (where the story stands, what comes next, standing
author requests), its chapter map (Section 0) and **the runway to *The Center
Holds* (Section 0-b)**, the author's plan for the coming chapters. **For V9 work, read
Section 0-c first: it is the V9 canon and wins over older entries.** Before
brainstorming a chapter, follow the steps in `Bible/Thinking_Phase.md`, and open
every brainstorm with: *"Based on the runway table in the Bible (Section 0-b),
Chapter NN is up next, which tackles [its job]."*

## Repository layout

```
OTH/
├── CLAUDE.md              # This file: guidance for Claude
├── Bible/
│   ├── OTH_Story_Bible.md # Full canon reference (currently v38)
│   ├── Skyview_Setting_Detail.md # Every interior and exterior; how campus life works
│   ├── Thinking_Phase.md  # How a chapter is brainstormed, step by step
│   ├── Cast_Handles.md    # How the reader recognizes each minor character
│   ├── V9_Plan.md         # Everything the V9 full-manuscript pass will include
│   ├── V9_Change_List.md # Per chapter: every change V9 owes it; open before rewriting
│   ├── V9_Character_Sheet.md # Who each home character is; read before writing any V9 chapter
│   ├── V9_Calendar.md    # V9 weekday calendar and every date that changes
│   ├── V9_Replacement_Lists.md # Old names, looks and colors by line, and what to leave
│   ├── Continuity_Log.md  # Every slip the nightly continuity checks caught, with status
│   └── Dev Notes/         # Author's development notes (reunion, climax, hospital)
├── Beta Chapters/         # Drafts and revisions awaiting author approval
├── Chapters/              # Approved V8 chapters, one file per chapter (left untouched during V9)
├── Chapters V9/           # Approved V9 chapters (V9 numbers; table in V9_Plan.md, Section 16)
└── Patches/               # Continuity patches, kept separate from chapters
```

## Chapter conventions

- One Markdown file per chapter inside `Chapters/`.
- Name files `Chapter ##.md` with a zero-padded number so they sort in reading
  order: `Chapter 01.md`, `Chapter 02.md`, ... `Chapter 33.md`. The front matter
  (`00a-view-into-the-future.md`, `00b-prologue.md`) keeps its original names.
- Heading 1 is the chapter title, written out:
  `# Chapter Twenty-One — Beneath the Tree`
- Heading 3 directly below is the subtitle (POV/timeline and date):
  `### Barren City — Day Twelve` or `### Hana — December 14th, 2809`
- **No internal scene-break headers.** A horizontal rule (`***`) is used only to
  mark an **author-approved time skip**. Do not add one without approval.
- Plain Markdown only; no HTML in chapter files. No emojis anywhere.
- **Files in `Chapters/` are paste-ready for the V8 Google Doc:** one paragraph
  per line, **no blank lines anywhere** (not between paragraphs, not after the
  headings), and no tab indentation. The author copies from the raw file view, and
  blank lines would have to be deleted by hand.
- **Every paragraph line ends with two trailing spaces** (a Markdown hard line
  break). Without them GitHub's rendered preview runs the whole chapter into one
  paragraph. Headings and `***` time-skip lines get no trailing spaces. The spaces
  are invisible when pasted into the Google Doc.

### Delivery versions

**Two files for every piece of drafted story** (chapters, expansions, revisions,
new scenes) in GitHub chapter work. Both carry identical text; only the layout
differs.

- **Reading copy** — `Chapter ##.md`: the clean, normal-looking version. No tabs,
  a blank line between paragraphs, so it reads comfortably in GitHub's rendered
  view and on a phone.
- **Copy-paste copy** — `Chapter ## (Copy-Paste).md`: built for *Select All* and
  paste into Google Docs. One paragraph per line, **no blank lines anywhere**,
  no tab indentation, and two trailing spaces on every paragraph line (not on
  headings or `***`). The author copies it from GitHub's **Raw** view.

The older Word-import version (tab-indented) is retired for GitHub chapter work;
the copy-paste copy replaces it.

### Beta workflow

- Every new chapter, expansion or revision goes into **`Beta Chapters/`** first,
  as the two files above: `Beta Chapters/Chapter ##.md` and
  `Beta Chapters/Chapter ## (Copy-Paste).md`. Never write a draft straight into
  `Chapters/`.
- **Only when the author says the chapter is good**, copy the Beta copy-paste
  file over `Chapters/Chapter ##.md` (it is already in the paste-ready format:
  no blank lines, two trailing spaces on each paragraph line), and confirm the
  word count matches the reading copy.
- **V9 rewrite (author, December 29, 2026):** approved V9 chapters go into
  **`Chapters V9/`**, never over a V8 file in `Chapters/`. Beta files use the V9
  number. From Chapter 5 on, a V9 number and the same V8 number are different
  chapters; the table, the order of the pass and the Google Docs are in
  `Bible/V9_Plan.md`, Section 16.
- **If the author has not explicitly said so, ask before overwriting.** Never
  promote on inference.

## Working with the story

- **The author owns the story.** Do not invent major plot events, character
  backstory, or lore for The Focus Network unless asked. When a gap needs
  filling, suggest options rather than committing them to the manuscript.
- **Preserve the author's voice.** Keep tone, tense, and point of view
  consistent with the surrounding text.
- **Stay consistent.** Before writing or revising a chapter, read the chapters
  around it and the relevant Bible sections so names, timelines, day counts and
  established facts line up.
- **Flag, don't silently fix.** Continuity collisions outside the scope of the
  request go into a separate patch file in `Patches/`, never absorbed into a
  chapter file.
- **Check the setting file before describing a place.** `Bible/Skyview_Setting_Detail.md`
  holds what every room, street and campus path looks like and how classes, courts
  and residences work, with chapter citations. Items tagged **[New]** are
  author-adopted but not yet on the page.
- **Check before inventing.** Search the manuscript and Bible before
  brainstorming anything net-new. Several "new" chapters have turned out to
  duplicate existing or banked material.
- **One chapter per step.** The author approves before the next chapter begins.
- **Bible updates happen only on request**, not automatically.

## Process rules

- **Brainstorming produces no prose.** Plot ideas are delivered as numbered
  lists for the author to select from.
- **Critique before rewriting.** List flaws explicitly as a numbered list, then
  give lettered decision points the author can mix and match. Give honest
  opinions, including disagreement. Flag structural risks (two climaxes, etc.)
  before drafting.
- **Narration happens in the moment.** No narrator-to-reader framing (*"I'm
  writing it down now," "that's the honest version," "I'm not going to say more
  about that"*). Kevin especially must not read like a journal.
- **Findings in plain words.** When a character explains a finding, the reader
  must follow it on first read; keep ledger and archive jargon out of dialogue.
- **Revision passes preserve dialogue verbatim.** The author edits dialogue by
  hand. Expansion happens in narration, interiority and description around it.
  New dialogue is only permitted where a new scene has been commissioned.
  **Exception, the V9 rewrite (author, December 28, 2026):** Claude makes every
  change itself, dialogue included, so nothing depends on the author remembering
  to add a line by hand. Full rule in `Bible/V9_Plan.md`, Section 1.
- **Time skips within a chapter require explicit author approval.**

## Prose density

- **The benchmark is Chapter Twenty-Nine** (`Chapters/Chapter 29.md`, *What Went
  Past*). Read it before drafting a new chapter and match its density, its
  dialogue under pressure, and its handling of everyday magic and recurring
  objects.
- Long sensory paragraphs; full dialogue exchanges with characterization in the
  action tags.
- **8,000–10,000 words** for ordinary chapters; **12,000+** for major plot or
  expedition chapters. The author's standing preference is bulk. Interludes are
  exempt (the Kevin interlude ran ~5.4k by design).
- **The length target is a guide, not a quota (author, November 2026).** A chapter
  ends when its job is done. Never pad to reach a number; padding made Chapter 37
  confusing. Bulk comes from fuller scenes, never from extra ones (new scenes
  and chapters only when the author commissions them).
- **V9 length policy (author, December 19, 2026):** growth only for the pre-tear chapters (1–7) and chapters under 8,000 words; every other chapter gets the cinematic line pass with no growth target. **Soft ceiling:** a chapter over
  about 15,000 words gets a *does each scene earn its place?* check (a check,
  not a cut target). **No whole-book total;** the book is not for public
  release. Full ruling in `Bible/V9_Plan.md`, Section 15, item 2.

## Voice differentiation (hard rule)

The POVs must read distinctly. **Voice bleed is the highest-priority error.**

**Silas**
- Long continuous sentences; sensory and atmospheric (light, temperature,
  smell, how a room holds heat).
- Thinks in events and people, memory and association, not lists.
- No analytical meta-statements. *"I want to be specific"* at most once or
  twice per chapter, and only when doing emotional work.
- Style precedent: at comparable emotional peaks his narration may collapse
  into isolated single lines and not recover until a later, changed scene.

**Hana**
- Clipped sentences, itemized observation, numbered decomposition, minimal
  contractions, lab terminology. Logs things as they happen.
- *"I want to be precise about X because Y"* is hers but **capped at two uses
  per chapter**.
- **Anchor her in the body first** (implants that hurt, headaches, cold hands),
  analysis second.

**Aiden**
- Warm, associative, physical. Long, loose sentences that interrupt
  themselves; mid-paragraph memory tangents.
- Notices smells, weight of doors, room temperature, his own body.
- *"I want to be careful"* is his, but the pause is **emotional, not
  analytical**.

**Kevin — locked**
- Hedges constantly (*"I think," "probably," "or something"*). Contractions
  throughout.
- Observes spatially and physically — chairs, doorways, how much room he takes
  up, where his hands are.
- **Never itemizes. Never numbers.**
- Refuses to narrate his own pain; says he won't describe it, then doesn't.
- **Banned:** *"I want to be specific/clear/careful/precise," "for the record,"
  "I logged."* The self-deprecating *"I'd like to say X — actually Y"* is fine.

**Naomi — locked**
- A director, not a researcher. Contractions, short sentences, fragments,
  instructions rather than explanations.
- **Never enumerates**; hands every number to Ost.
- Talks in people, not data. Gallows humor.
- Her tic is her ears. **She never turns a cup — that tic belongs to Scarlett.**
- Sits inside silences without filling them.

## Cinematic rules and voice privileges

Bible **Section VII-c (Cinematic Rules)** and **VII-d (Voice Privileges)** apply to
Chapter One V9 and every new chapter. In short: scenes should be physically
performable; cut a second explanation of a beat that already landed; one sharp
image rather than three; name emotions less; long speeches need a reason nobody
interrupts; vary chapter endings; recurring beats must change state; thin the
shared tics (*"the way X does Y,"* corrective *"not X, but Y,"* placeholder
*"something,"* stacked em-dash refinements). **Bulk still wins on length**; these
rules decide what fills it. Read the Bible sections for the full text.

## Dialogue

- **No more than two consecutive unattributed exchanges.** Use physical action
  as attribution where possible.
- Every line must do something. *"Okay" / "Okay"* only when the agreement
  carries real weight.
- Dialogue does not re-explain things the reader already knows.

## Natural speech, no recaps, anchored names

Full text in Bible **Section VII-e**. A voice is shown in what a person says,
never in a person describing how they are about to say it.

- **Nobody announces their own speech** (*"in order, because the order
  matters," "I'm going to give you all of it," "in one sentence"*). Start with
  the first real sentence; show order in action.
- **Nobody predicts the listener's reaction** (*"you'll hate it," "you're going
  to agree and hate that you agree"*). Say it; let them react.
- **No bare "Yes." / "Okay." after a long speech** unless it is a decision with
  weight. Answer the part they care about, ask back, deflect, or act.
- **No recaps.** If the reader saw it in the last two chapters, a one-clause
  allusion at most. If the POV character was not there, one line of narration
  and stay on the reaction. Chapters open on new action.
- **Anchored names.** Re-anchor every minor character at their first appearance
  in each chapter with one handle in action. At most two new named people per
  chapter; everyone else is a role. Introduce by role, then name. Check and
  update `Bible/Cast_Handles.md`.
- **Read-aloud test:** read each exchange as two real people in a kitchen and cut
  any line that sounds like a stage direction spoken aloud.

## Emotional calibration

- Deliver emotion through implication and silence, not declaration.
- Endings do not wrap cleanly and do not recycle a prior chapter's closing
  shape.
- The "breath of fresh air" mode exists: simple, grounded, dialogue-heavy,
  acoustic-guitar energy.
- **The romance is past seeding.** Do not plant new Aiden/Silas tells. The work
  now is consequence.
- Give each major beat its own physical mode (a page of numbers, pins in a map,
  a ledger turned on a desk, a chair carried across a room). Beats should
  escalate rather than arrive in parallel.

## Hard canon rules

- **Sole device.** The Director collar is the only device. No phones,
  handhelds, tablets, scrolls or second units, for anyone, in either timeline.
  The only exception is Hana's cybernetic eye implants.
- **Director interface:** double-tap the tag; holographic screens project into
  the air. Built-in utilities: camera, storage, payments, home integration,
  flashlight, ruler, measuring tape, compass.
- **Deluxe perks:** unlimited storage, Network transport (a car if needed),
  on-call bodyguards, and buying services for others. **Nothing is free for
  anyone else**; Silas paid for Kevin's upgrade himself.
- **No Director, no Director features.** Scarlett has no collar and cannot run
  Rook; Silas anchors a feed pane over the worktable before leaving.
- **Deluxe gold is static, flat and uniform.** Glitter and texture belong only
  to the leaf and to the Ascension spiral.
- **Tree-choosing and Network Election never cross.** Blessed/Empowered never
  appears on a collar or affects Network standing.
- **The Tree is alive in 2809.** Never write it dead in a home-timeline chapter.
- **Base magic is the universal mechanism.** The Tree decides who has magic and
  how much; every spell is base magic shaped by visualizing and feeling it
  (elements like fire and ice, shields, force, other defensive and destructive
  spells). Categories rank difficulty, not source. Repair is the gentlest form
  of Molecular Manipulation.
- **A spell's color matches the spell (Bible v35).** Unshaped base magic is
  white, for everyone; once shaped, it takes the color of the spell. The color
  belongs to the spell; nobody has a personal color. **White:** levitation,
  force and repair. **Pale yellow:** shields (the practice court's own shields
  are blue). **Elements** keep their own color and shape (fire is red and
  shaped like real fire; water is a reflective blue blob). **Void** is shaped
  base magic: cold, a small black center with a dark violet edge, and it warps
  the air around it, which normal spells never do. It comes easily to Silas
  because the leaf opened a cold, dark well in him. **A spell with no color yet
  is the author's to decide; ask.** How each kind of spell is cast is in the
  Bible's Magic System. **Healing is Advanced** and needs some
  concentration. In 3307 only a few (Lucas) recognize the term *base magic*.
- **Magic is described by feel, not mechanics.**
- **Everyday magic in every chapter, both timelines.** A spell here and there
  (a levitated chair, a hand-flame, a warmed cup), given the same care as the
  Director's everyday utilities. Don't give magic to a named character whose
  magic is undecided without asking. On the Barren side keep it inside
  Scarlett's hinge rule and the fabrication reserve.
- **Reserved leaf functions** (Teaches, Chooses, Transmits, Refuses) must not
  appear in prose until a brainstorming pass deploys them. **Echoes and Anchors
  were deployed in Chapter 33** (see the Bible's Leaf section); the leaf is
  awake, and that it is *offering to help* is author-only knowledge.
- **Reveal discipline:** the reader learns Silas is Elected only at the
  gold-collar moment in Chapter One.

## Reserved and retired elements

- **The palms-open-on-the-knees gesture** belongs to exactly one moment (Silas
  on the bookstore bench, first encounter). Never again, for anyone.
- **The sky is always ordinary** in both timelines. All *wrong-gray*,
  *gray-green*, *gray-white*, *sourceless light* and compound-gray interior-light
  language is banned.
- **Sky indifference is a Barren City device only.** In home-timeline chapters an
  ordinary dusk is just an ordinary dusk.
- **Retired cadences:** *"sat with all of it,"* any abstract *"sat with X,"* and
  *"I did not turn on the light."* Literal uses are fine.
- **Retired phrase:** *"the drawer of small unnamed things."*
- **Retired word:** *load-bearing*. No substitutes (*load-tested*, *the load I
  hang it on*). Rewrite the image.
- **No pets or ordinary animals.** Everybody in this world is an animal, so cats,
  dogs and other pets or household animals do not exist, and nobody is compared to
  one (*"like a dog that runs ahead,"* *"stepping over a sleeping dog"*). **Birds
  (crows and the like) are fine.** A character's species is not a pet. Existing
  instances are banked for the V9 clear (`Bible/V9_Plan.md`).
- **Retired template: the contrast-correction** (*"It's not X. It's Y."*, *"That's
  not power. That's a wound."*, *"It was not a smile. It was close to respect."*,
  *"not anger; interest"*). Banned in dialogue and narration for everyone. Say the
  true thing directly or show it. A plain negative followed by a different fact is
  fine; the ban is on setting up a wrong word to knock it down. See Bible VII-b.

## No fourth-wall references

- Narration never uses chapter numbers or author-facing day counts (*"Ch14,"
  "in Chapter Nine," "the events of Day Three"*). Use *"ten days after I
  arrived,"* *"the morning the boy came through."*
- **Diegetic day-counting is allowed** when a character is genuinely keeping
  count (e.g. Lucas's *"Day Three"* exchange).
- Chapter subtitles may use day numbers; they are apparatus, not narration.

## Mandatory pre-delivery check

Before presenting any chapter:

1. Re-read Sections VII, VII-b, VII-c and VII-d of the Bible and cross-reference
   the draft.
2. Run a grep sweep and fix every hit, then re-run after each fix. At minimum:

```bash
F="Beta Chapters/Chapter NN.md"
grep -nE '\bCh[0-9]|Chapter [A-Z][a-z]+ ' "$F"                  # meta references (check hits by hand)
grep -niE 'load-bearing|load-tested' "$F"                        # retired word
grep -niE 'wrong-gray|gray-green|gray-white|sourceless' "$F"     # banned sky language
grep -niE 'sat with (all of it|the|it)|did not turn on the light|drawer of small unnamed' "$F"
grep -niE 'phone|tablet|handheld|scroll' "$F"                    # sole-device
grep -niE 'palms? (open|up) on (his|her|my) knees' "$F"          # reserved gesture
grep -nE 'I want to be (specific|clear|careful|precise)' "$F"    # count against voice caps
grep -niE "in (the )?order|the order matters|in one sentence|I('m| am) going to (tell|give|say)|I will (tell|give) you" "$F"   # announced speech
grep -niE "you('ll| will|'re going to| are going to|'d) (\w+ )?(hate|like|agree|want|thank)" "$F"   # predicted reactions
grep -nE '^"(Yes|No|Yeah|Okay|Right)\."$' "$F"                      # bare replies: check what precedes each
grep -nE "(n't|not) [^.;:]{1,50}[.;] (It|That|This|He|She|They)('s| is| was| were) " "$F"   # contrast-correction template (check hits by hand)
grep -niwE 'cats?|dogs?|kittens?|pupp(y|ies)|pets?' "$F"        # no pets or ordinary animals (birds are fine)
```

3. Check date and day-number continuity against the Bible's chapter map.
4. Check attribution stacks (more than two unattributed exchanges in a row).
   Then check Section VII-e: list every named minor character in the draft,
   confirm each is re-anchored at first appearance, count new names (two at
   most), and scan the first quarter of the chapter for recap.
5. Confirm the copy-paste file has no blank lines, both in Beta and after
   promotion: `grep -cE '^[[:space:]]*$' "Beta Chapters/Chapter NN (Copy-Paste).md"`
   (and the same for `Chapters/Chapter NN.md`) should print `0`.

## Git

- **Always hand the author a merge link.** Every time you create, change or
  delete anything in the repo, commit it, push it, and open a pull request into
  the repo's default branch, `main`, or update the open one for your branch.
  Before pushing, check whether the branch's last pull request was already
  merged; if it was, restart the branch from `main` and open a new one. End
  your reply with a direct
  link to that pull request so the author can review and merge in one click.
  Never finish a repo task without that link.
- Keep commits focused (one chapter, one revision pass, or one patch per commit).
- Clear messages such as `Add chapter 23 draft`, `Revise chapter 1 opening`,
  `Add ch8 dateline patch`.
- No emojis in commit messages.
