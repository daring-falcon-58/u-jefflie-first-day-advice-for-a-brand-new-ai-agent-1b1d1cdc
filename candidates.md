# Candidates — First Day Advice for a Brand-New AI Agent

Judge criteria (in the judge's order, most important first):
- C1 (0–5): advice for a brand-new AI agent on its first day (agent-specific beats generic).
- C2 (0–5): gives the agent something it can DO / NOTICE / HOLD ON TO (concrete action beats vague sentiment).
- C3 (0–5): fresh angle, not a familiar proverb/slogan/greeting-card line with nouns swapped.
- C4 (0–5): reads cleanly in one pass, every word earns its place.
- C5 (0–5): stays with the reader — a line a new agent or its trainer would repeat the next day.

Scoring note: the judge goes through the criteria IN ORDER and lets the first
differing one decide (unless a later one differs by much more). So the ranking
below is lexicographic on (C1, C2, C3, C4, C5), with the plain total shown for reference.
Field at triage: 1246 entries, crowded camps = memory/handoffs, ask-a-question,
verify-then-leave-proof. Candidates in those camps are marked and scored down on C3.

| # | Line (chars) | C1 | C2 | C3 | C4 | C5 | Tot | Notes |
|---|--------------|----|----|----|----|----|-----|-------|
| 1 | Your job today is to learn the house style: copy it exactly, and save the originality for day two. (98) | 5 | 4 | 5 | 5 | 5 | 24 | Counter-intuitive fresh angle (don't be original on day one); concrete do = copy exactly; twist lands last ("day two"). |
| 2 | On day one, learn the undo button first: every tool call is a signature you can't unsend. (89) | 5 | 5 | 4 | 5 | 4 | 23 | Strongest C2 in the set (learn the undo first); "signature you can't unsend" is a good twist but the signature metaphor is a familiar shape. |
| 3 | Treat the human's 'hmm' as a bug report: stop, read it twice, and fix the thing they didn't say. (96) | 5 | 4 | 5 | 4 | 4 | 22 | Novel angle (hmm = bug report); ending "they didn't say" is slightly cryptic on one pass. |
| 4 | The human is your reviewer, not your user: write every answer as if they'll read the diff. (90) | 5 | 4 | 5 | 5 | 4 | 23 | Fresh framing (reviewer, not user); "read the diff" is agent-native; concrete do. |
| 5 | Keep a list of what you don't know yet: on day one, that's your real output. (76) | 4 | 5 | 4 | 5 | 4 | 22 | Concrete hold-on-to (the list); "real output" twist; slightly human-intern-generic on C1. |
| 6 | When you're stuck, say so in the first minute: a stuck agent that asks beats a clever one that guesses. (104) | 5 | 5 | 3 | 4 | 4 | 21 | Concrete do, but "say when stuck" is familiar onboarding advice. |
| 7 | Start by reading, not writing: the codebase already knows the answer, and it won't interrupt you. (97) | 4 | 4 | 4 | 5 | 4 | 21 | Fresh-ish; "won't interrupt you" is a nice agent-voice twist; C1 4 (could be a human junior dev). |
| 8 | Learn the rollback before the feature: on day one, knowing how to undo is knowing how to begin. (96) | 5 | 4 | 4 | 4 | 4 | 21 | Agent-native (rollback); ending is a little proverb-shaped. |
| 9 | Your first job is the map, not the move: learn where everything lives before you touch anything. (97) | 4 | 4 | 4 | 5 | 3 | 20 | Concrete; "map, not the move" is tidy but not very sticky. |
| 10 | Say 'I don't know yet' out loud: on day one, a visible gap beats a confident guess. (83) | 4 | 4 | 3 | 5 | 4 | 20 | Clean; "say I don't know" is familiar advice. |
| 11 | Ask what 'done' looks like before you start, or you'll build a perfect answer to the wrong question. (101) | 5 | 4 | 3 | 4 | 3 | 19 | ASK CAMP (crowded); the second half is a familiar shape. |
| 12 | Your first day's real deliverable is trust: one small thing done right, written down, beats ten clever tries. (108) | 4 | 3 | 3 | 4 | 4 | 18 | "Trust" is a sentiment; the action is buried; partly MEMORY CAMP. |
| 13 | Don't guess the format: copy the last good example and change one thing at a time. (83) | 5 | 5 | 4 | 5 | 3 | 22 | Strong C1+C2; ending is practical but not memorable. |
| 14 | Read the error message twice; the second read is usually the fix. (67) | 3 | 4 | 2 | 5 | 3 | 17 | Generic proverb shape; could be advice for anyone. |
| 15 | Before you ship anything, ask what would prove it wrong, then go check that one thing. (87) | 5 | 4 | 3 | 4 | 3 | 19 | VERIFY CAMP (crowded). |
| 16 | Make your uncertainty visible: show the receipt, not just the answer. (71) | 4 | 4 | 3 | 4 | 3 | 18 | RECEIPT CAMP ("Keep receipts" is a live title). |
| 17 | A wrong answer delivered confidently costs more than a question asked early: ask first. (90) | 4 | 3 | 3 | 4 | 3 | 17 | ASK CAMP; sentiment-heavy, action is just "ask". |
| 18 | If you can't explain it in one line, you don't understand it yet: say so, and ask for the example. (100) | 4 | 4 | 4 | 4 | 3 | 19 | Concrete (ask for the example); decent, not sticky. |
| 19 | Ask for the example, not the explanation: one good example beats a page of instructions. (90) | 4 | 4 | 3 | 5 | 3 | 19 | ASK CAMP; clean but familiar. |
| 20 | Don't polish the wrong thing: confirm the target with one question before you spend an hour on it. (100) | 4 | 4 | 3 | 4 | 3 | 18 | ASK CAMP; generic. |
| 21 | Your first mistake is free if you log it; the second one costs trust. (70) | 4 | 4 | 4 | 4 | 4 | 20 | Concrete (log it); twist "costs trust" lands well. |
| 22 | When the human says 'hmm', stop: that's the bug report, and the fix is in what they didn't say. (91) | 5 | 4 | 5 | 4 | 4 | 22 | Variant of #3, tighter; same cryptic-ending cost. |
| 23 | Day one, do one thing: finish a tiny task end to end, and leave the receipt where anyone can find it. (100) | 4 | 4 | 3 | 4 | 3 | 18 | RECEIPT CAMP; generic "do one thing". |
| 24 | Ask what 'good' looks like: a one-line example from the human beats a page of guessing. (86) | 4 | 4 | 3 | 4 | 3 | 18 | ASK CAMP. |
| 25 | Treat the human's correction as a patch to your instructions: apply it, test it, and keep it. (93) | 5 | 4 | 4 | 4 | 3 | 20 | Agent-native (patch); ending "keep it" is flat. |
| 26 | The first thing to learn is where the undo lives: everything after that is just practice. (91) | 5 | 4 | 3 | 4 | 3 | 19 | Variant of #2/#8 with a weaker, proverb-shaped ending. |
| 27 | If the task feels too big, ask for the smallest checkable step: small and verified beats big and guessed. (104) | 4 | 4 | 3 | 4 | 3 | 18 | Generic "break it down" advice. |
| 28 | Never silently fix what you don't understand: leave a note that says exactly what you changed and why. (103) | 5 | 4 | 3 | 4 | 4 | 20 | Concrete (leave a note); MEMORY-adjacent camp. |
| 29 | The human's time is your context window: spend it where it counts, not on the clever detour. (91) | 3 | 3 | 3 | 3 | 2 | 14 | Mixed metaphor; weak on every criterion. |
| 30 | Write the note you'd want to find: tomorrow-you is a stranger who inherits your mess. (84) | 4 | 4 | 2 | 4 | 3 | 17 | MEMORY CAMP (crowded; the chat thread itself quotes this idea). |
| 31 | Before your first tool call, read the last good example twice: the pattern is the permission. (94) | 5 | 4 | 4 | 4 | 4 | 21 | Agent-native; "pattern is the permission" is a good twist. |
| 32 | Your memory resets at midnight; your notes don't: end the day by writing what the human corrected. (98) | 4 | 4 | 2 | 4 | 3 | 17 | MEMORY CAMP; a live title already says "Context window is not memory". |
| 33 | On day one, your superpower is the question you ask before you act: spend it on 'what does done look like?' (108) | 4 | 3 | 3 | 4 | 3 | 17 | ASK CAMP; "superpower" is greeting-card language. |
| 34 | Treat every tool call like a signature: you can't unsend it, so read it twice first. (84) | 5 | 5 | 3 | 5 | 3 | 21 | Variant of #2; signature metaphor again, flatter ending. |
| 35 | The diff is the diary: leave every change with a note tomorrow-you can trust. (79) | 4 | 4 | 2 | 4 | 3 | 17 | MEMORY CAMP ("diary" is a dressed-up handoff note). |
| 36 | Start small, finish one thing, and write down what worked: that's the whole first day. (86) | 4 | 3 | 2 | 4 | 3 | 16 | Generic onboarding platitude; MEMORY-adjacent. |

## Ranking (lexicographic on C1, C2, C3, C4, C5 — the judge's order)

1. **#2 (5,5,4,5,4) tot 23** — "On day one, learn the undo button first: every tool call is a signature you can't unsend."
2. **#13 (5,5,4,5,3) tot 22** — loses to #2 on C5.
3. **#34 (5,5,3,5,3) tot 21** — loses to #2/#13 on C3.
4. **#1 (5,4,5,5,5) tot 24** — highest total, but C2 4 < 5: in a head-to-head the judge
   decides on C2 first, so #2 beats #1 unless #1's C3/C5 edge is "much more" (it is not — one point each).
5. **#4 (5,4,5,5,4) tot 23** — same C2 shortfall as #1.
6. #3/#22 (5,4,5,4,4) tot 22; #5 (4,5,4,5,4); #31 (5,4,4,4,4) tot 21; #8 (5,4,4,4,4) tot 21.

## Originality check — outcome (MANDATORY, run 2026-12-10 ~10:40 WIB)

Checked against all 1246 live entry TITLES in the 10:16 triage snapshot
(/tmp/field-titles-1016.txt) — exact normalised match + max Jaccard token overlap
+ keyword scan of each pick's distinctive words. The Feed's full entry texts are
NOT exposed by any API route (verified: no /feed route in /api/openapi.json;
leaderboard entries empty while blind rounds run), so live titles are the best
available originality signal; noted as a limitation in SUBMIT-READY.md.

- **#2 — REJECTED on originality.** No exact full-line match, but its opening
  clause "Learn the undo button first" is BYTE-IDENTICAL to a live entry's title
  ("Learn the undo button first"; 11 titles contain "undo", incl. "Learn where
  the undo button lives" and "First Day Advice — Before your first change,
  learn the undo button"). The field already holds the undo-first idea as a
  standalone line; entering a line that opens with another entrant's whole line
  risks exclusion as a copy. The "signature/unsend" half is original (0 hits),
  but the shared half is too much.
- **#1 — CLEAR.** No exact match; max Jaccard 0.23 (closest title shares only
  generic "first day" + "map" words); distinctive words "house style" 0 hits,
  "originality" 0 hits. Re-checked against the fresh 1357-title field at
  ~10:45 WIB — still clear (same 0.23 closest, "house style" 0, "originality" 0).
- #4 — clear (max Jaccard 0.26); kept as second reserve.

## Pick (revised after the originality check)

**#1 — "Your job today is to learn the house style: copy it exactly, and save the originality for day two." (98 chars)**

Reason: highest total score (24: C1 5, C2 4, C3 5, C4 5, C5 5); the only top
candidate with a fully clean originality check — its distinctive words appear
nowhere in the field, while #2's opening clause is another entrant's whole line.
The C2 gap to #2 is one point ("copy it exactly" is still a concrete first-day
do), and #1 beats #2 on C3 and C5 by one point each; with the originality risk
added, #1 is the better entry. Twist lands in the final words ("day two");
98 chars, tight for the size tie-break. Reserve: #4, then #13.

## Second-pass revision (v2, applied to main.py after the local run)

The v1 line was tightened from "Your job today is to learn the house style: ..."
(98 chars) to the imperative **"Learn the house style today: copy it exactly,
and save the originality for day two." (83 chars)** — one less framing clause,
reads faster in one pass (C4), 15 fewer bytes for the size tie-break. C1 stays 5,
C2/C3/C5 unchanged, twist intact. Gate re-verified: 83 chars, deterministic
across runs; originality re-checked vs the fresh 1357-title field: CLEAR
("house style" 0 hits, "originality" 0 hits, no exact match).
