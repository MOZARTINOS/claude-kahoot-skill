# Kahoot Quiz Creator — ALL-IN-ONE (single-file edition)

> **How to use this file (easy mode):**
> Drag this whole file into a Claude chat (Claude desktop / Cowork with the Chrome browser
> connection enabled) and say, for example:
> *"Use these instructions to make a 20-question quiz about the solar system for 6th graders
> and put it into my Kahoot."*
>
> Everything the agent needs is inlined below — the workflow, the question-writing rules,
> the exact Kahoot browser steps, and an example. No other files required.
>
> Notes:
> - Writing the questions works in any AI. The **automatic build inside Kahoot needs Claude
>   with browser tools** (desktop / Cowork + connected Chrome). In a plain web chat the agent
>   will only produce the quiz text.
> - You sign in to Kahoot yourself — the agent never handles your password.
> - For repeated use, install the packaged skill instead (the .zip), so it loads automatically.
>
> Source & updates: https://github.com/MOZARTINOS/claude-kahoot-skill
> Independent project · not affiliated with Kahoot! or Anthropic.

---

# 1. Workflow (the skill)

# Kahoot Quiz Creator

This skill helps you create a Kahoot quiz end to end: first design strong question content, then type that content directly into the Kahoot web editor using browser automation.

Work in two distinct phases. Don't blur them — getting the content right before touching the browser is what makes the automation go smoothly.

## Phase 1 — Design the content (do this first, away from the browser)

The browser editor is slow to fill, so every question should be final before you start typing it in. Rushing into the editor with half-formed questions means painful re-editing.

1. **Clarify scope.** Before writing, confirm the essentials with the user: topic, audience age/level, number of questions, language, tone (serious vs. playful), and whether they want tie-breaker questions. Underspecified quizzes waste effort — a "quiz about animals" for 7-year-olds is a very different artifact than one for a university class.
2. **Write the questions.** Follow `references/content-design.md` for the question mix, difficulty balance, the 4-option format, correct-answer marking, and read-aloud explanations. Localize references to the audience (e.g., use songs/traditions the players actually know).
3. **Save a companion document.** Kahoot has **no field for explanations**, so write the full quiz — questions, options, marked answers, and a one-line explanation per question — to a Markdown file the user keeps. The teacher/host reads the explanations aloud; they live in the doc, not in Kahoot. Put any tie-breaker questions here too.

Only once the content is locked do you move to Phase 2.

## Phase 2 — Enter it into Kahoot (browser automation)

Read `references/browser-automation.md` before you start — it documents the exact editor mechanics (element labels, the per-question loop, pitfalls) that make this reliable. Key points up front:

- **The user must log in themselves.** Never enter the user's password or authenticate for them. Navigate to the Kahoot creator, and if a login screen appears, ask the user to sign in (Google/Microsoft/Apple/email) in that browser window, then continue once they confirm.
- **Drive the editor by element role/label, not pixel coordinates.** Fill the question title and answer fields by clicking their element references and typing; mark the correct answer using the "mark answer N as correct" switch found by its accessibility label. Coordinates drift as the page scrolls and will silently put text in the wrong place.
- **Verify with `read_page`/`find`, not screenshots.** The Kahoot editor's renderer frequently makes `screenshot` time out. The accessibility tree is the reliable source of truth, and Kahoot won't let you save unless every question has a correct answer marked — so a successful save is itself a strong correctness check.
- **Respect character limits:** question text ≈ 120 characters, each answer ≈ 75 characters. Trim before typing.
- **Don't publish or share without explicit permission.** Saving to the user's private library is fine; clicking "Share"/publish, or anything public, requires the user's go-ahead.

## Definition of done

The quiz is saved in the user's Kahoot library with every question entered and a correct answer marked on each, the companion explanation document is delivered to the user, and you've offered (not performed) next steps like previewing or changing the cover image.

---

# 2. Content design rules (inlined from references/content-design.md)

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

Kahoot questions are multiple-choice with **exactly four options** and **one** correct answer (Kahoot also supports True/False, but default to 4-option Quiz unless asked). The explanation never goes into Kahoot — it lives only in the companion document for the host to read after the timer ends.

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

## Tie-breakers

Offer 5 bonus tie-breaker questions for when teams finish level. These work best as numeric-estimate or single-fact questions ("How many keys on a piano?") where "closest" or "first correct" decides it. Keep them in the companion document; they're usually asked verbally rather than added as Kahoot slides.

## The companion document

Always deliver a Markdown file containing the full quiz in the format above, plus the tie-breakers. This is what the host actually uses to run the game and read explanations aloud, since Kahoot

---

# 3. Kahoot browser-automation playbook (inlined from references/browser-automation.md)

# Filling Kahoot via browser automation

This documents the exact mechanics of the Kahoot creator (`create.kahoot.it`) using the Claude-in-Chrome browser tools. It was derived from a real, successful 25-question build. Following it avoids the traps that waste time.

## Table of contents

1. Tools and golden rules
2. Setup: connect browser, log in, start a blank kahoot
3. The per-question loop (the core)
4. Marking the correct answer
5. Title, save, and finish
6. Known pitfalls and how to handle them

## 1. Tools and golden rules

You'll use: `navigate`, `read_page` (accessibility tree, `filter: interactive`), `find` (natural-language element search), `computer` (click/type, supports clicking by element `ref`), and `browser_batch` (run several actions in one round trip).

Three rules that matter more than anything else:

- **Operate by element reference, not coordinates.** Get an element's `ref` from `read_page`/`find`, then `computer` `left_click` with that `ref` and `type`. The editor scrolls as you fill it, so fixed pixel coordinates silently land text in the wrong field or add a stray media image.
- **Verify via the accessibility tree, not screenshots.** The editor's renderer often makes `screenshot` time out for 30s. `read_page` and `find` keep working. Use them to confirm state.
- **Batch predictable steps.** `browser_batch` can chain "click title → type → click answer1 → type → … → find correct-answer switches" in a single call, which is dramatically faster than one tool call per field.

## 2. Setup

1. `navigate` to `https://create.kahoot.it/creator`.
2. `read_page` / `get_page_text`. If you see a login page, **stop and ask the user to log in** in that browser window. Never enter credentials or authenticate on their behalf. Resume when they confirm.
3. If a **cookie-consent banner** appears, choose the most privacy-preserving option — `find` and click "Reject all" (decline non-essential cookies) before doing anything else.
4. A "Create a new kahoot" dialog appears with template choices. Click the **blank** option ("Blank" / in other locales "Blankt ark") to get an empty Quiz slide.
5. **Confirm the editor is ready before typing.** The template dialog takes a moment to fully close, and the accessibility tree can briefly still show it. If you start typing into the first slide while the dialog is still resolving, that content can be silently discarded. After filling the first question, verify it persisted (a quick screenshot, or re-read the title field and check it now contains your text) before adding the second question. This one check saves you from re-entering everything.

Note: the Kahoot UI renders in the account's language. Labels below are given in English with the Norwegian equivalent in parentheses, because `find`/`read_page` match on these accessibility labels. Prefer matching by **role** (textbox, switch, button) plus a language-agnostic description in your `find` query.

## 3. The per-question loop

The first blank slide already exists. For every subsequent question you repeat this loop. Element `ref`s are reassigned on each new slide, so re-read them each time — but the **sidebar "Add" button keeps a stable ref across the whole session**, which you can reuse.

Per question:

1. **Add a slide.** `browser_batch`: click the sidebar Add button (label "Add"/"Legg til"; stable ref, e.g. `ref_10`) → `find` "Quiz question type option in the add-question dialog".
2. **Pick Quiz type.** `browser_batch`: click the Quiz option ref from step 1 → `read_page` (`filter: interactive`) to grab the new slide's field refs.
3. **Fill the slide.** `browser_batch` chaining: click title ref → type question; then for each answer: click answer ref → type option. Field labels: title = "Question title…" ("Spørsmålstittel…"), answers = "Add answer 1..4" ("Legg til svar 1..4"). End the same batch with `find` "answer correct toggle switches" to get the switch refs.
4. **Mark correct** (see section 4): click the switch ref for the correct slot.

This is ~4–5 tool calls per question. Keep going until all questions are in.

### Why each piece is shaped this way
- Steps are split into batches because a batch stops on first error, and a `ref` found in one batch may go stale before the next batch runs — so do the click that *consumes* a freshly-found ref early in the next batch.
- Typing supports Unicode directly (æ, ø, å, accents, «»), so type the localized text as-is.

## 4. Marking the correct answer

Each answer has a toggle switch with the accessibility label **"Turn on answer N as correct"** ("Slå på svar N som riktig"). After filling the answers, `find` "answer correct toggle switches for answers 1 2 3 4" returns the four switch refs in order. Click the one matching the correct slot (1=first/red, 2=blue, 3=yellow, 4=green). `find` reports which switch is currently active/checked, so you can confirm the mark took.

Marking by switch ref is reliable; marking by clicking the colored circle by coordinate is not, because of scroll drift.

## 5. Title, save, finish

1. Click the kahoot-title button at the top ("Enter kahoot title…"). A settings dialog opens with a title textbox and a description textbox. Fill both, then click "Done" ("Ferdig").
2. Click **Save** ("Lagre"). Kahoot validates that **every question has a correct answer marked** — if it lets you save, that's strong evidence all your marks are in place. A "Your kahoot is ready" ("Kahooten er nå klar") dialog confirms success.
3. Click "Done" ("Ferdig") to land in the library. The kahoot is now in the user's private library.

Do **not** click "Share"/publish or anything that makes content public without explicit user permission.

## 6. Known pitfalls

- **Screenshots time out.** Expected. Don't retry endlessly — switch to `read_page`/`find`. An occasional screenshot may succeed after a `wait`; use it for a final visual check if you want one, but don't depend on it.
- **The title field sometimes isn't in `read_page`'s interact

---

# 4. Example quiz (inlined from assets/example-quiz.md)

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
