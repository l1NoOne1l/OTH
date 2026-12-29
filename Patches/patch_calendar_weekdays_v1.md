# Patch — Home-timeline calendar: weekday collisions (v1)

**Status:** **REPLACED (December 28, 2026) by `Bible/V9_Calendar.md`,** which covers the V9 dates. Kept for the record; do not apply.
**Supersedes:** `patch_ch24_tuesday_weekday_v1.md`, which treated this as a Chapter 24
problem. It is not. Chapter 24's "Tuesday afternoon" agrees with Chapter 7; the real
collision runs across Chapters 7, 16, 18, 20 and 24.

**Affected chapters:** 7, 16, 18 (soft), 20, 24.
**Not affected:** 12 and 21 (their Tuesdays are habitual, not dated), 22 (agrees with
the Bible), and 19 (Barren City; weekdays there are not tied to the home calendar).

## The canon calendar (Bible, Section II)

| Date | Weekday | Anchored by |
|---|---|---|
| Dec 3 | **Sunday** (derived) | six days before Dec 9 |
| Dec 9 | **Saturday** | Bible; Theo vanishes on Aiden's Saturday bakery morning (Ch15–18) |
| Dec 10 | **Sunday** | Bible; Ch20 "a completely ordinary December Sunday" |
| Dec 12 | Tuesday | Bible; Ch22 "the Tuesday result" (the 411 ms hold) |
| Dec 14 | Thursday | Bible; Ch22, Ch24 "on Thursday" |
| Dec 15 | Friday | Ch24 (Friday studio section; Naomi's "Monday") |

Dec 9 being a Saturday is fixed by the bakery motif across five chapters, and that
forces Dec 3 to be a Sunday. No weekday choice for Dec 3 can satisfy both Chapter 7
and the Saturday bakery.

*(For reference only: on the real Gregorian calendar, Dec 3, 2809 is a Thursday, but
Dec 10 is also a Thursday, which Chapter 20 contradicts. The book does not follow the
real calendar, and this patch does not propose that it should.)*

## Collisions

| Ch | Line | Type | Current text | Implies | Proposed |
|---|---|---|---|---|---|
| 7 | 31 | narration | "December 3rd was a Tuesday." | Dec 3 Tue | "December 3rd was a Sunday." |
| 7 | 35 | narration | "I had no afternoon classes. Aiden was in an Advanced Elemental workshop." | weekday schedule | see note A |
| 16 | 85 | **dialogue** (Hana) | "Thursday. The third." | Dec 3 Thu | "Sunday. The third." |
| 16 | 93 | **dialogue** (Hana) | "off the grid since Thursday evening" | Dec 3 Thu | "since Sunday evening" |
| 16 | 299 | narration | "at this exact moment in his Tuesday afternoon" | Dec 9 Tue | "in his Saturday afternoon" |
| 18 | 9 | narration (Kevin) | "The green beans they do on Tuesdays" | Dec 9 Tue (soft) | optional: "on Saturdays", or leave as habit |
| 20 | 29 | **dialogue** (Hana) | "Friday afternoon, after I sent her the street." | Dec 9 Fri | "Yesterday afternoon, after I sent her the street." |
| 20 | 263 | **dialogue** (Naomi) | "On Friday I asked a colleague" | Dec 9 Fri | "Yesterday I asked a colleague" |
| 20 | 287 | **dialogue** (Naomi) | "I checked all four on Friday night." | Dec 9 Fri | "I checked all four last night." |
| 20 | 341 | **dialogue** (Naomi) | "I told you everything on Friday afternoon" | Dec 9 Fri | "I told you everything yesterday afternoon" |
| 20 | 383 | **dialogue** (Naomi) | "On Tuesday I asked whether you wanted to come and work for an office." | Dec 9 Tue | "Yesterday I asked whether you wanted to come and work for an office." |
| 20 | 387 | narration | "that had not moved on Tuesday" | Dec 9 Tue | "that had not moved yesterday" |
| 20 | 389 | narration | "Because on Tuesday it had only been Silas." | Dec 9 Tue | "Because yesterday it had only been Silas." |
| 20 | 391 | narration | "On Tuesday the reason she was doing this alone" | Dec 9 Tue | "Yesterday the reason she was doing this alone" |
| 20 | 397 | **dialogue** (Hana) | "I've been weighing it since Tuesday" | Dec 9 Tue | "I've been weighing it since yesterday" |
| 24 | 679 | narration | "walked out of on a Tuesday afternoon" | Dec 3 Tue | "walked out of on a Sunday afternoon" |

Chapter 20 is also inconsistent with itself: it calls December 9th both "Friday"
(Theo, the street, the registry check) and "Tuesday" (Naomi's lab offer), while calling
December 10th a Sunday. Because Chapter 20 takes place the day after December 9th,
"yesterday" is the cleanest fix throughout.

**Dialogue lines are marked in bold.** Under the revision rules the author edits
dialogue by hand; the proposals above are suggestions only. *(V9: Claude makes
the change; one line is still outstanding, Ch20. V9 Plan, 14e.)*

### Note A — Chapter 7's school-day framing

If December 3rd becomes a Sunday, line 35 reads as a weekday. Options:

- **A1.** Make it a weekend: "There were no classes. Aiden had gone in to the workshop
  anyway, the way he does on Sundays when a build will not leave him alone." The rest
  of the paragraph (Hana scanning, the others in the library, the empty suite) already
  works on a Sunday.
- **A2.** Keep the line and treat the workshop as a scheduled weekend session. Lightest
  touch, slightly less natural.

## Options

- **A. Conform everything to the Bible calendar** (table above). **Recommended.** Most
  of the edits are in Chapter 20, and every later chapter already uses this calendar.
- **B. Conform to Chapter 7 (Dec 3 = Tuesday).** Moves Dec 9 to a Monday. That breaks
  the Saturday bakery morning in Chapters 15–18 and 20, Chapter 20's Sunday, Chapter 22's
  Tuesday/Thursday, and Chapter 24's Thursday/Friday/Monday. Not recommended.
- **C. Leave weekdays loose** and remove most explicit weekday names instead of
  aligning them. Possible, but Chapter 7's line is a deliberate dateline beat, and the
  Saturday bakery is a motif.
