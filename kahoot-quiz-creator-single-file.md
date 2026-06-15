# Kahoot Quiz Creator — single-file edition (drop-in-chat)

> **Easy mode — how to use this one file:**
> Drag this whole file into a Claude chat (Claude desktop / Cowork with the Chrome browser
> connection enabled) and say, for example:
> *"Use these instructions to make a 20-question quiz about the solar system for 6th graders,
> then — after I approve it — put it into my Kahoot."*
>
> Everything the agent needs is inlined below: the workflow, the question-writing rules, the
> exact Kahoot browser steps, an example, and a condensed digest of the research the rules are based
> on. No other files required (the full evidence base lives in the repo's `references/research-basis.md`).
>
> **Good to know**
> - Writing the questions works in any AI. The **automatic build inside Kahoot needs Claude with
>   browser tools** (desktop / Cowork + connected Chrome). In a plain web chat the agent will only
>   produce the quiz text — which you can then paste into Kahoot yourself.
> - You sign in to Kahoot yourself; the agent never handles your password.
> - For repeated use, install the packaged skill instead (the .zip) so it loads automatically:
>   https://github.com/MOZARTINOS/claude-kahoot-skill/releases/latest/download/kahoot-quiz-creator.zip
>
> Source & updates: https://github.com/MOZARTINOS/claude-kahoot-skill
> Independent project · not affiliated with Kahoot! or Anthropic.

---

# 1. Workflow (the skill)

---
name: kahoot-quiz-creator
description: Design high-quality Kahoot quizzes and, when the user explicitly asks for it, enter them into the Kahoot web editor with browser automation. Use when the user asks to create Kahoot content, classroom or training trivia, an interactive multiple-choice quiz, or to put existing questions into Kahoot. Default to producing a reviewable quiz document; only modify the user's Kahoot account after explicit confirmation.
---

# Kahoot Quiz Creator

Create a Kahoot quiz in two independently useful phases: first design and review the content, then optionally enter it into the Kahoot web editor.

Do not assume that a request for quiz content authorizes browser automation. Phase 1 is the default deliverable. Run Phase 2 only when the user explicitly requests import into Kahoot and confirms the final content.

## Phase 1 — Design the content (do this first, away from the browser)

The browser editor is slow to fill, so every question should be final before you start typing it in. Rushing into the editor with half-formed questions means painful re-editing.

1. **Clarify scope.** Confirm or reasonably infer the topic, audience age/level, number of questions, language, tone, and whether tie-breakers are wanted. Ask only for details that materially affect the result.
2. **Write the questions.** Follow the Content design rules (section 2) for the question mix, difficulty balance, option format, correct-answer marking, and read-aloud explanations; the Research basis (section 5) records the evidence behind those rules. Two principles carry most of the weight: write plausible, homogeneous distractors (option quality beats quantity — don't pad to four with a dud), and give every question a one-line explanation, because feedback is what turns the quiz into durable learning. Localize references to the audience (e.g., use songs/traditions the players actually know).
3. **Verify factual claims.** Check dates, statistics, quotations, current events, and other unstable facts against reliable sources. Flag ambiguity instead of inventing certainty. For educational quizzes, prefer primary or authoritative sources and record source links in a short notes section when verification matters.
4. **Save a companion document.** Write the full quiz — questions, options, marked answers, and a one-line explanation per question — to a Markdown file the user keeps. Kahoot's standard quiz editor has no dedicated explanation field, so the host can read these aloud. Put any tie-breaker questions and verification notes here too. Use the example (section 4) as the format reference when useful.
5. **Request review.** Present the completed document and ask the user to confirm it before opening or changing Kahoot. If the user only requested content, stop here.

Only move to Phase 2 after the user has explicitly requested account changes and approved the quiz content.

## Phase 2 — Enter it into Kahoot (browser automation)

Read the browser-automation playbook (section 3) before starting. It documents a robust interaction strategy and known failure modes. Browser tool names and Kahoot labels can change, so inspect the available tools and live page rather than assuming the examples are exact.

- **The user must log in themselves.** Never enter the user's password or authenticate for them. Navigate to the Kahoot creator, and if a login screen appears, ask the user to sign in (Google/Microsoft/Apple/email) in that browser window, then continue once they confirm.
- **Require explicit authorization.** Before creating or editing anything, confirm which Kahoot account/workspace and quiz should be changed. Do not overwrite an existing quiz unless the user explicitly asks.
- **Drive the editor by element role/label, not pixel coordinates.** Fill the question title and answer fields by clicking their element references and typing; mark the correct answer using the "mark answer N as correct" switch found by its accessibility label. Coordinates drift as the page scrolls and will silently put text in the wrong place.
- **Verify semantically.** Prefer accessibility-tree or DOM inspection over screenshots when the browser tools support it. After entry, verify the question count, text, answer choices, correct-answer state, and title. A successful save alone is not proof that every field is correct.
- **Respect current limits.** Standard Quiz questions currently allow up to 120 characters and answers up to 75 characters. Re-check the live editor if it rejects content or if another question/import type is used.
- **Don't publish or share without explicit permission.** Saving to the user's private library is fine; clicking "Share"/publish, or anything public, requires the user's go-ahead.
- **Stop safely on incompatibility.** If the required browser tools are unavailable or the editor no longer matches this workflow, preserve the companion document and explain what remains instead of improvising risky account actions.

## Definition of done

For content-only requests, the reviewed companion document is delivered with answers, explanations, and any verification notes.

For import requests, the document is delivered and the quiz is saved in the explicitly selected Kahoot account with its title, question count, answer choices, and correct-answer selections verified. Publishing, sharing, assigning, or starting a live game remains unperformed unless separately authorized.

For learning- or assessment-focused use, also point the host to game settings that support inclusion and remove the speed-pressure downside — notably **Accuracy Mode** (points for accuracy, not speed) and accommodations like Read Aloud, high-contrast, and extended time. These are chosen at play time, not in the editor, so surface them as recommendations rather than setting them yourself.

---

# 2. Content design rules

# Content design for a Kahoot quiz

Good Kahoot content is the part that makes the game fun. The editor only stores text — the craft is in the questions. Use these principles, adapting freely to the audience.

The rules below are evidence-based; the Research basis (section 5) records the studies (and their limits) behind each one. The two findings that matter most: **option quality beats option quantity**, and **feedback is what turns a quiz into durable learning**.

## Format for every question

Write each question in this exact shape so it transfers cleanly into the editor and into the companion document:

```
Question N: [question text, ≈120 chars max]
A. [option]   B. [option]   C. [option]   D. [option]   (each ≈75 chars max)
Correct answer: [A/B/C/D]
Explanation: [one short sentence the host reads aloud]
```

Use a 4-option Quiz with one correct answer as this skill's portable default — it matches Kahoot's four-tile UI. But **option quality beats quantity**: ~80 years of testing research finds three good options (the answer plus two plausible distractors) work as well as four, and in practice most items only ever have one or two distractors anyone actually picks. So fill four tiles only when the fourth option is genuinely plausible; otherwise use three, or a True/False, rather than padding with a throwaway. Kahoot also supports more options, multiple correct answers, and other question types depending on subscription — use those only when the user asks and the live editor supports them.

The explanation lives in the companion document for the host to read after the timer ends. This is not decoration: feedback after each question is the single biggest lever on whether the quiz produces lasting learning (it amplifies the testing effect and stops players from remembering the wrong option they picked).

## The question mix

A quiz that's all the same kind of question gets boring fast. Aim for a deliberate spread. A useful default mix for ~20–25 questions:

- **Recognition / identification** — "Which of these is X?" Concrete and easy to start with.
- **Core knowledge** — the actual facts you want to reinforce.
- **Recognition of famous things** — melodies, logos, quotes, landmarks; players love these.
- **Traditions / culture** — context the audience shares.
- **Funny / guessable** — at least a few questions where even someone who doesn't know can laugh and guess from the options. These keep energy high and let weaker players score. Make the wrong options playful but clearly wrong (e.g., a fictional "unicorn horn" among real instruments).
- **A couple of "applied" or comparison questions** — "What's the difference between X and Y?"

State the categories you're targeting up front and make sure each is represented.

## Difficulty and audience

- Keep difficulty in an **easy-to-moderate** band for mixed/young audiences; avoid niche expert trivia unless the user asks. A spread of mostly-easy with a few moderate questions keeps everyone engaged.
- **Age-appropriateness:** for children/teens, keep language, examples, and humor friendly and clean. If the group spans several age bands (e.g., a school with younger and older kids), bias toward the younger end so everyone can play.
- **Localize.** Swap generic references for ones the players actually know — local holidays, regional names, school or workplace traditions, things specific to the group. A question anchored in something the audience has actually experienced lands far better than a generic one.
- **Keep reading load low.** Time-pressure and hard-to-read questions are the top student complaints about Kahoot. Short stems (well under the 120-char limit) let everyone read and answer in the time window; give reading-heavy items more time.

## Accessibility, pacing, and the speed trade-off

Kahoot's speed-based scoring is fun but has a documented cost: it can push players toward speed over accuracy and provoke guessing. For learning- or assessment-focused quizzes, recommend the host tune for inclusion:

- **Accuracy Mode** — everyone gets equal time and points reward accuracy, not speed. A good choice when the goal is learning rather than a game-show race: it removes the documented speed-over-accuracy pressure, though its own effect on learning outcomes hasn't been tested in a controlled study.
- **Don't rely on colour alone.** Kahoot pairs each answer with a shape as well as a colour, which helps colour-blind and low-vision players — keep answers distinguishable by content, not colour.
- **Read Aloud, high-contrast mode, and extended/adjustable time** are built-in accommodations worth offering for mixed-ability groups.

These are host-side game settings (chosen when the kahoot is played), not editor fields — surface them as recommendations in the companion document rather than trying to set them during import.

## Wrong-answer (distractor) craft

The wrong options ("distractors") decide how good a question is — competitive, plausible distractors are exactly what make multiple-choice teach rather than just test recognition. Rules:

- **Make every distractor plausible and homogeneous with the correct answer.** Same category, same grain, same length-ish. An implausible filler lets players reach the answer by elimination instead of knowledge, and effectively wastes the tile.
- **Don't pad to hit a count.** Three strong options beat four with a dud. (For the funny/guessable questions, the playful options are deliberately clearly-wrong — that's a different goal, energy not assessment.)
- **Avoid negative stems** ("Which is NOT…"). Players miss the negation under the timer; prefer positive phrasing, and only go negative when truly necessary.
- **Avoid "all/none of the above", double-barrelled, and complex/compound formats** — they reward test-taking tricks, not knowledge.
- **No two options that could both be argued correct.**
- **Vary which position is correct** across the quiz so there's no guessable pattern.

## Fact checking and ambiguity

- Verify unstable facts such as current officeholders, records, prices, rankings, populations, and recent events at the time the quiz is created.
- Prefer primary or authoritative sources. For disputed topics, either avoid the question or state the intended convention precisely.
- Check that the explanation supports the marked answer and does not introduce a conflicting claim.
- Add a short `Sources / verification notes` section to the companion document when the quiz relies on current or specialized facts.
- Never fabricate a citation. If reliable verification is unavailable, flag the question for review or replace it.

## Tie-breakers

Offer 5 bonus tie-breaker questions for when teams finish level. These work best as numeric-estimate or single-fact questions ("How many keys on a piano?") where "closest" or "first correct" decides it. Keep them in the companion document; they're usually asked verbally rather than added as Kahoot slides.

## The companion document

Always deliver a Markdown file containing the full quiz in the format above, plus any requested tie-breakers and verification notes. This is what the host uses to review the quiz and read explanations aloud.

Treat the quiz as **retrieval practice**, not a one-off game: reading each explanation aloud right after the question is the feedback that makes the testing effect stick, and re-running or spacing the quiz over time builds durable retention far better than a single play. Note that for the strongest learning gain a brief review/explanation pass after the game can matter as much as the in-game reveal.

---

# 3. Kahoot browser-automation playbook

# Filling Kahoot via browser automation

This documents a browser-automation strategy for the Kahoot creator (`create.kahoot.it`). It was last reviewed on 2026-06-11. Kahoot and browser-tool interfaces change frequently: treat labels and tool names below as examples, inspect the live page, and stop safely if the required capabilities are unavailable.

## Table of contents

1. Tools and golden rules
2. Setup: connect browser, log in, start a blank kahoot
3. The per-question loop (the core)
4. Marking the correct answer
5. Title, save, and finish
6. Known pitfalls and how to handle them

## 1. Tools and golden rules

Use the available browser tools for navigation, semantic page inspection, element lookup, clicking, typing, and optional batching. In Claude-in-Chrome these may appear as tools such as `navigate`, `read_page`, `find`, `computer`, and `browser_batch`; other compatible environments may use different names.

Three rules that matter more than anything else:

- **Operate by element reference, not coordinates.** Get an element's `ref` from `read_page`/`find`, then `computer` `left_click` with that `ref` and `type`. The editor scrolls as you fill it, so fixed pixel coordinates silently land text in the wrong field or add a stray media image.
- **Verify via the accessibility tree, not screenshots.** The editor's renderer often makes `screenshot` time out for 30s. `read_page` and `find` keep working. Use them to confirm state.
- **Batch predictable steps.** `browser_batch` can chain "click title → type → click answer1 → type → … → find correct-answer switches" in a single call, which is dramatically faster than one tool call per field.

## 2. Setup

1. `navigate` to `https://create.kahoot.it/creator`.
2. Inspect the page. If you see a login page, **stop and ask the user to log in** in that browser window. Never enter credentials, one-time codes, recovery codes, or authenticate on their behalf. Resume when they confirm.
3. If a **cookie-consent banner** appears, choose the most privacy-preserving option — `find` and click "Reject all" (decline non-essential cookies) before doing anything else.
4. Confirm with the user that this is the intended account/workspace. Create a new kahoot; do not open or overwrite an existing quiz unless explicitly requested.
5. If a "Create a new kahoot" dialog appears, choose the **blank** option ("Blank" / in other locales "Blankt ark") to get an empty Quiz slide.
6. **Confirm the editor is ready before typing.** The template dialog can take a moment to fully close. After filling the first question, re-read the title and answer fields to verify that the content persisted before adding the second question.

Note: the Kahoot UI renders in the account's language. Labels below are given in English with the Norwegian equivalent in parentheses, because `find`/`read_page` match on these accessibility labels. Prefer matching by **role** (textbox, switch, button) plus a language-agnostic description in your `find` query.

## 3. The per-question loop

The first blank slide commonly already exists. Inspect the live editor before assuming this. Element references can be reassigned after any render, so re-read them as needed; do not rely on a reference remaining stable across the whole session.

Per question:

1. **Add a slide.** Click the sidebar Add button (label such as "Add"/"Legg til"), then locate the Quiz question type in the dialog.
2. **Pick Quiz type.** `browser_batch`: click the Quiz option ref from step 1 → `read_page` (`filter: interactive`) to grab the new slide's field refs.
3. **Fill the slide.** `browser_batch` chaining: click title ref → type question; then for each answer: click answer ref → type option. Field labels: title = "Question title…" ("Spørsmålstittel…"), answers = "Add answer 1..4" ("Legg til svar 1..4"). End the same batch with `find` "answer correct toggle switches" to get the switch refs.
4. **Mark correct** (see section 4): click the switch ref for the correct slot.

Keep going until all approved questions are in. Re-check progress periodically so a stale element or failed batch does not corrupt many slides.

### Why each piece is shaped this way
- Steps are split into batches because a batch stops on first error, and a `ref` found in one batch may go stale before the next batch runs — so do the click that *consumes* a freshly-found ref early in the next batch.
- Typing supports Unicode directly (æ, ø, å, accents, «»), so type the localized text as-is.

## 4. Marking the correct answer

Each answer has a toggle switch with the accessibility label **"Turn on answer N as correct"** ("Slå på svar N som riktig"). After filling the answers, `find` "answer correct toggle switches for answers 1 2 3 4" returns the four switch refs in order. Click the one matching the correct slot (1=first/red, 2=blue, 3=yellow, 4=green). `find` reports which switch is currently active/checked, so you can confirm the mark took.

Marking by switch ref is reliable; marking by clicking the colored circle by coordinate is not, because of scroll drift.

## 5. Title, save, finish

1. Click the kahoot-title button at the top ("Enter kahoot title…"). A settings dialog opens with a title textbox and a description textbox. Fill both, then click "Done" ("Ferdig").
2. Before saving, verify the title, total question count, each question's answer text, and the selected correct answer. Then click **Save** ("Lagre"). A "Your kahoot is ready" ("Kahooten er nå klar") dialog confirms that Kahoot accepted the quiz, but it does not replace content verification.
3. Click "Done" ("Ferdig") to land in the library. The kahoot is now in the user's private library.

Do **not** click "Share"/publish or anything that makes content public without explicit user permission.

## 6. Known pitfalls

- **Screenshots time out.** Expected. Don't retry endlessly — switch to `read_page`/`find`. An occasional screenshot may succeed after a `wait`; use it for a final visual check if you want one, but don't depend on it.
- **The title field sometimes isn't in `read_page`'s interactive list.** When that happens, `find` "question title input field at top" to get its ref.
- **Stray media image from a misclick.** If a coordinate click accidentally adds a media image, remove it via the "Remove media" ("Fjern mediet") button, then refill the slide by refs. This is exactly the failure that operating-by-ref prevents.
- **A freshly found `ref` is "not found" on use.** The dialog re-rendered; just `find` the element again and click the new ref.
- **Character limits.** Question ≈120, answers ≈75. If text is rejected or truncated, shorten it.
- **First slide lost.** If the very first question comes back empty after you typed it, the blank-template dialog was still resolving when you typed. Just re-fill that slide — and going forward, verify the first question persisted before continuing (see Setup step 6).
- **Plan-dependent features.** Question-type availability varies by account type, workspace, region, and subscription. Use the portable 4-option Quiz default and inspect the live editor rather than assuming a fixed free-tier feature set.
- **Tool or UI mismatch.** If semantic inspection, stable element targeting, or required controls are unavailable, stop. Deliver the companion document and report the exact remaining manual steps instead of using blind coordinate automation.

---

# 4. Example quiz (format reference)

# Example quiz — format reference

A short, topic-neutral example showing the target format and a balanced question mix. A real quiz would have 20–25 questions on whatever topic the user asks for. This is the companion document the host keeps; explanations are read aloud since Kahoot can't store them.

Question 1 (identification): Which planet is the largest in our solar system?
A. Earth   B. Mars   C. Jupiter   D. Venus
Correct answer: C
Explanation: Jupiter is by far the largest — more than 1,300 Earths could fit inside it.

Question 2 (core knowledge): What gas do plants mainly absorb from the air to grow?
A. Oxygen   B. Carbon dioxide   C. Helium   D. Nitrogen
Correct answer: B
Explanation: Plants take in carbon dioxide and release oxygen during photosynthesis.

Question 3 (famous thing): The Mona Lisa was painted by which artist?
A. Leonardo da Vinci   B. Picasso   C. Van Gogh   D. Michelangelo
Correct answer: A
Explanation: Leonardo da Vinci painted it in the early 1500s; it hangs in the Louvre.

Question 4 (simple logic / math): How many sides does a hexagon have?
A. 5   B. 6   C. 7   D. 8
Correct answer: B
Explanation: "Hexa" means six — a hexagon has six sides, like a honeycomb cell.

Question 5 (funny / guessable): Which of these is a REAL animal?
A. The narwhal   B. The jackalope   C. The griffin   D. The hydra
Correct answer: A
Explanation: The narwhal is a real Arctic whale with a long spiral tusk; the others are mythical.

## Tie-breakers (asked verbally if teams are level)

1. How many continents are there on Earth? — 7
2. How many minutes are in a full day? — 1,440
3. What is the boiling point of water at sea level, in °C? — 100
4. How many colours are in a rainbow? — 7
5. What is the largest ocean on Earth? — The Pacific

## Sources / verification notes

- Add authoritative links here for current, specialized, or potentially disputed facts.
- Stable elementary facts in this example were checked for internal consistency.

---

# 5. Research basis (why the rules are what they are)

Evidence behind the content-design rules above, gathered via a multi-source deep-research pass and
adversarially verified (each load-bearing claim survived a 3-vote refutation check). Evidence
strength is graded **meta-analysis > RCT/controlled experiment > observational/systematic review >
guideline > expert review > vendor blog**. Where evidence is weak, mixed, or contradicts popular
advice, that is stated. Last reviewed 2026-06-15. Throughout, "improves measured learning" is kept
separate from "improves engagement/enjoyment" — both are real, but the engagement evidence is
larger and the learning evidence is more heterogeneous.

## Key findings

- **Three good options are the psychometric optimum.** Across ~80 years of research the answer plus
  two plausible distractors performs as well as four or five on difficulty, discrimination,
  reliability, and validity — and lets you ask more items per unit time, which matters more under a
  game timer. The benefit comes from dropping a *weak* distractor, not from fewer options per se;
  Kahoot's four-tile Quiz stays fine when the fourth option is genuinely plausible. *Rodriguez 2005
  (meta-analysis); Haladyna/Downing/Rodriguez 2002; Vegada et al. 2016 (RCT); Butler 2018.*
- **Most items only ever have one or two functioning distractors.** The modal number of working
  distractors is one; ~70% of four-option items have only one or two anyone picks. More functioning
  distractors discriminate better (and are associated with higher difficulty). *Haladyna & Downing
  1993; Tarrant, Ware & Mohammed 2009 (observational).*
- **Distractors must be plausible and homogeneous; never pad to a count.** Implausible options let
  players win by elimination. Authoritative guidance allows three to seven distractors — pick the
  number the content supports. *NBME Item-Writing Guide (guideline).*
- **Prefer positive phrasing; avoid NOT/EXCEPT.** Players miss negations under time pressure; use a
  negative stem only when necessary. (One untimed study found no measurable harm — so "prefer
  positive, especially in timed games," not an absolute ban.) *NBME guide.*
- **The testing effect is the reason to quiz at all.** Retrieval builds durable memory, not just
  measures it — one study session plus three tests beat four study sessions by ~21 points at one
  week. Magnitude without feedback is medium and depends on retrieval success (>50%, stronger >75%).
  *Roediger & Karpicke 2006; Karpicke 2017; Rowland 2014 (g≈0.50); Adesope et al. 2017 (g≈0.61).*
- **Feedback is the critical safeguard.** Explanatory feedback amplifies retention (roughly doubling
  it in some paradigms) and counteracts the *negative testing effect* (later reproducing the wrong
  option you picked). Delayed feedback often beats immediate, so a post-game review pass helps — but
  immediate still strongly beats none. *Butler & Roediger 2008; Butler 2018; Brame & Biel 2015.*
- **Plausible distractors + feedback are what make MCQ teach.** Competitive distractors force the
  learner to retrieve *why* each alternative is wrong, and can improve transfer better than cued
  recall; with weak distractors MC collapses to recognition. "More options = worse learning" is not
  unconditionally true. *Roediger & Marsh 2005; Brame & Biel 2015.*
- **Short-answer is not reliably more durable than MCQ.** Format effect on retention is negligible
  (d=0.07); what matters is retrieval success + feedback. This validates well-built MCQ quizzes.
  *Smith & Karpicke 2014; Karpicke 2017; Rowland 2014.*
- **The game gains are real but heterogeneous.** Gamification shows a medium effect on academic
  performance (g=0.504; Bai, Hew & Huang 2020) and live competition ~7 exam points (Jurado-Castro
  2023, Kahoot subgroup ~8.7) — but with very high heterogeneity (I²≈91–93%), overlapping subgroup
  CIs (tool rankings are descriptive, not head-to-head), and likely novelty-effect inflation for
  short interventions. *Both meta-analyses.*
- **Kahoot's benefit is real but not uniform, with documented downsides.** A review of 93 studies
  found positive effects on learning, dynamics, attitudes, and anxiety alongside null results;
  speed-scoring reduces reflection and can cause guessing, and time-pressure/reading load are top
  student complaints — so tune time and keep text short. (Systematic review; downsides are
  qualitative reports.) *Wang & Tahir 2020.*

## Kahoot settings & limits (official docs — verify on the live editor)

Platform specifics, checked against Kahoot's documentation on 2026-06-15; Kahoot changes its UI and
plan gating often.

| Item | Value / behaviour | Note |
| --- | --- | --- |
| Question (title) character limit | ~120 characters | Standard Quiz |
| Answer character limit | ~75 characters | Standard Quiz |
| Default Quiz options | up to 4 answer tiles, ≥1 correct | colour + shape per tile |
| True/False | 2 options | always available |
| Other question types | type answer, slider, puzzle, poll, word cloud, open-ended, brainstorm, scale/NPS | availability varies by plan |
| Per-question time limit | 5 s – 4 min; dynamic timing scales read time with length (~180 wpm, ~5 s minimum) | tune per item |
| Scoring | points reward speed + correctness; streak bonuses | speed pressure trade-off |
| Accuracy Mode | equal time for all, points for accuracy not speed | better for learning/inclusion |
| Game modes | classic (1 device/player) vs team mode (shared device, discussion time) | team mode adds deliberation |

## Contradictions & open questions

- **Three vs. four options:** assessment science favours three; Kahoot's UI favours four — accept
  four only when all options are genuinely plausible.
- **Inference gap:** item-writing evidence comes from formal/clinical testing, not timed game
  platforms; applying it to Kahoot is reasonable inference, not Kahoot-specific RCT.
- **Immediate vs. delayed feedback:** literature often favours delayed; Kahoot is immediate — a
  later review pass may improve durable learning.
- **Novelty effect:** short-intervention gains are likely inflated; durable steady-state size
  (especially K-12) is unquantified.
- **Anxiety is mixed:** Kahoot reduces it for most but raises it for some competition-sensitive
  learners; Accuracy Mode is the mitigation.

## Sources

- Rodriguez (2005), *Three Options Are Optimal for Multiple-Choice Items.* https://onlinelibrary.wiley.com/doi/abs/10.1111/j.1745-3992.2005.00006.x
- Bai, Hew & Huang (2020), *Does gamification improve student learning outcomes?* https://www.sciencedirect.com/science/article/abs/pii/S1747938X19302908
- Jurado-Castro et al. (2023), real-time competition meta-analysis. https://www.ncbi.nlm.nih.gov/pmc/articles/PMC10280400/
- Roediger & Karpicke (2006); Karpicke (2017). https://files.eric.ed.gov/fulltext/ED599273.pdf
- Brame & Biel (2015), *Test-enhanced learning.* https://pmc.ncbi.nlm.nih.gov/articles/PMC4477741/
- Butler (2018), *Multiple-choice testing in education.* https://www.sciencedirect.com/science/article/abs/pii/S2211368118301426
- NBME, *Item-Writing Guide.* https://www.nbme.org/sites/default/files/2021-02/NBME_Item%20Writing%20Guide_R_6.pdf
- Haladyna/Downing/Tarrant item-writing evidence. https://site.ufvjm.edu.br/fammuc/files/2016/05/item-writing-guidelines.pdf
- Wang & Tahir (2020), *The effect of using Kahoot! for learning.* https://www.sciencedirect.com/science/article/pii/S0360131520300208
- Kahoot! docs: question types, points, Accuracy mode, game modes, accessibility. https://support.kahoot.com/hc/en-us/articles/115002308428-Kahoot-question-types
