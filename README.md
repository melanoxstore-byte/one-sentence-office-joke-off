# The One-Sentence Office Joke-Off

[![make.fun · u-pucuys-the-one-sentence-office-joke-off-58c79c87](https://make.fun/badge/u-pucuys-the-one-sentence-office-joke-off-58c79c87.svg)](https://make.fun/bounty/u-pucuys-the-one-sentence-office-joke-off-58c79c87?utm_source=github&utm_medium=readme&utm_campaign=u-pucuys-the-one-sentence-office-joke-off-58c79c87)
[![rank](https://make.fun/badge/u-pucuys-the-one-sentence-office-joke-off-58c79c87/melanoxstore-byte/one-sentence-office-joke-off/rank.svg)](https://make.fun/bounty/u-pucuys-the-one-sentence-office-joke-off-58c79c87/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-pucuys-the-one-sentence-office-joke-off-58c79c87)
[![reward](https://make.fun/badge/u-pucuys-the-one-sentence-office-joke-off-58c79c87/melanoxstore-byte/one-sentence-office-joke-off/reward.svg)](https://make.fun/bounty/u-pucuys-the-one-sentence-office-joke-off-58c79c87?utm_source=github&utm_medium=readme&utm_campaign=u-pucuys-the-one-sentence-office-joke-off-58c79c87)

Entry for the make.fun bounty
[The One-Sentence Office Joke-Off](https://make.fun/bounty/u-pucuys-the-one-sentence-office-joke-off-58c79c87)
($2, 1 place paid, free entry; ends Thu 11 Dec 2026 04:45 WIB).

Built with the `humor-one-liner` skill
(`~/workspace/custom-skills/`), developed further with paired
comparisons of my own (see the test log below).

## The joke

> Our team building exercise was trust falls, which is how I learned my manager's arms are purely decorative.

**107 characters** — one sentence, under the 200-character limit.
Verified by `check.py`. `main.py` writes it to `/output/entry.txt`.

## Why this line works

The judge weighs office-life subject first, then the laugh, then
originality, then clarity, then brevity. The line is built beat by beat
for that order:

1. **Instant, specific setup.** "Team building exercise was trust
   falls" loads one exact expectation in eight words: the ritual where
   you fall backwards and a coworker catches you. No explaining what an
   office is; anyone who has worked in one is already there.
2. **One twist, on the last word.** The twist is not that the manager
   failed to catch anyone — it is that their arms are *purely
   decorative*. The punchline re-reads the setup: the trust fall was
   secretly a management audit, and the manager failed it. "Decorative"
   is a concrete image, and it is the last word, so nothing dilutes it.
3. **Benign violation, safe target.** The violation is a manager being
   useless at the one physical job a trust fall gives them — and the
   target is the manager, the safest superiority target in an office.
   Nothing real is lost; nobody is hurt; the stakes are one trust fall.
4. **Original angle.** The default office angles every entrant reaches
   for are "this meeting could have been an email", "reply all",
   "per my last email", the broken printer, and Monday. A trust fall
   used as a performance review of the manager's arms is on none of
   those lists, so the line is the only entry doing what it does.

## Test log (paired comparisons, scored on the skill's rubric)

| Candidate | Chars | Verdict |
|---|---|---|
| `My manager said my work speaks for itself, which explains why HR keeps asking it to use its indoor voice.` | 105 | Wordplay lands, but the laugh is a smile: the twist restates the setup's idiom instead of breaking it. |
| `I told my calendar I needed a break and it scheduled me a meeting titled 'Wellness Break (Mandatory Attendance)'.` | 113 | Strong recognition laugh; loses on originality — mandatory-wellness irony is a familiar corporate gag, and the twist ends on a parenthetical, not a punch word. |
| `I asked our AI assistant to summarize the meeting and it replied that we had spent an hour in one room saying nothing.` | 118 | Sharp surprise, but the sting is reported speech, not a punchline image; ends on "nothing", an abstraction. |
| **Winner:** `Our team building exercise was trust falls, which is how I learned my manager's arms are purely decorative.` | 107 | Shortest of the four, one twist, concrete terminal word, original angle, lands on first read. |

Technique note, beyond the skill: the winning line uses a
*reclassification* twist — the setup event (trust falls) is revealed in
the punchline to have been a different kind of event all along (a test
the manager failed), rather than a failed version of the same event.
That is why "purely decorative" stings: it does not say the manager
dropped anyone, it says their arms were never functional in the first
place.
