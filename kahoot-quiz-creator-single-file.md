# Kahoot Quiz Creator — single-file edition (drop-in-chat)

> **Easy mode — how to use this one file:**
> Drag this whole file into a Claude chat (Claude desktop / Cowork with the Chrome browser
> connection enabled) and say, for example:
> *"Use these instructions to make a 20-question quiz about the solar system for 6th graders,
> then — after I approve it — put it into my Kahoot."*
>
> Everything the agent needs is inlined below: the workflow, the question-writing rules, the
> exact Kahoot browser steps, and an example. No other files required.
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
2. **Write the questions.** Follow the Content design rules (section 2) for the question mix, difficulty balance, the 4-option format, correct-answer marking, and read-aloud explanations. Localize references to the audience (e.g., use songs/traditions the players actually know).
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

---

# 2. Content design rules

# Content design for a Kahoot quiz

Good Kahoot content is the part that makes the game fun. The editor only stores text — the craft is in the questions. Use these principles, adapting freely to the audience.

## Format for every question

Write each question in this exact shape so it transfers cleanly into the editor and into the companion document:

```
Question N: [question text, ≈120 chars max]
A. [option]   B. [option]   C. [option]   D. [option]   (each ≈75 chars max)
Correct answer: [A/B/C/D]
Explanation: [one short sentence the host reads aloud]
```

Use a 4-option Quiz with one correct answer as this skill's portable default. Kahoot can support fewer or more options and multiple correct answers depending on the question type and subscription, but only use those variants when the user requests them and the live editor supports them. The explanation lives in the companion document for the host to read after the timer ends.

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

## Wrong-answer (distractor) craft

The three wrong options ("distractors") decide how good a question is. Make them plausible-but-wrong for serious questions, and amusing-but-clearly-wrong for the funny ones. Avoid two options that could both be argued correct. Vary which letter is correct across the quiz so there's no guessable pattern.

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
