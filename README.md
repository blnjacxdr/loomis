# Loomis

Every Common App, read twice. Loomis is a private consistency checker for counselors, educators and parents.
It finds the spots where a student's application disagrees with itself and quotes both places word for word.
It never writes, rewrites or suggests a word of the application: it points, and the student fixes it in their
own voice.

**Try it:** https://second-read-e022c.web.app. No PDF handy? Click "Try Riley's made-up application", and open
Riley's whole PDF from the link beside it to check every card against the real thing.

Built by Ansel for Google's #BuildHybridAI 2026 hackathon with Firebase AI Logic.

## What it catches

The slips that creep in when an application is written over months, in pieces:

- hours or weeks that differ between the activity list and an essay ("6 hr/wk" vs "every day after school")
- a title, award placing or honor level that changes between sections
- start years and grade levels that don't fit
- counts that differ (14 tutors vs 20)
- another college's name left in this college's essay
- the same passage pasted into two essays

It checks the application against itself, not against the world, so a real program placed in the wrong city
isn't something it can catch on its own. The optional name check with Google Search helps there.

## How to use it

1. In Common App, the student opens **My Colleges**, picks a college, then **Review and submit** and
   **Print preview**, and saves that PDF. Each college's preview includes that college's own questions.
2. On Loomis, pick how closely it should read (below), then drop in the PDF.
3. Go through the cards. Each shows both quotes and where to fix it in Common App. Mark each one
   **Ask the student** or **It's fine** (keys A and F).
4. The last card collects every "Ask the student" into a list for the student, with both quotes and where to
   fix it. Copy it into an email, or print it.
5. When the student sends a new PDF, check it again. Loomis says what's fixed, what's still there and what's new.

## How closely it reads

The picker starts on the private choice. The cloud is only ever used when you pick it.

| Choice | Where the text goes | What it's like |
| --- | --- | --- |
| **Gemini in the cloud** | Google's Gemini API (Gemini 3.8 Flash), only if you pick it | The closest read: it reads the whole application at once. Google doesn't train on the text and keeps it only briefly, to check for abuse. Every word sent is listed under "What was sent". |
| **Gemini Nano** | Nowhere: it runs in Chrome on the laptop | A smaller model that reads the essays for hours, titles and awards. After it reads, you can still ask for a closer read in the cloud, one click per PDF. |
| **Code checks only** | Nowhere | Fast and exact, but it only catches what it has a rule for, so it misses plenty. |

Fact-checking public names (programs, awards, organizations) with Google Search is optional too, and you tick
which names go. Nothing else from the application goes with them.

A clean result isn't a sign-off. Read the application yourself too.

## How accurate it is

Measured on fictional applications with planted mistakes, written by other AI chats with an answer key. Sets
used for tuning are "practice"; the held-out and final sets were never read while tuning, and the final set was
run once, after the feature freeze. "Catchable" leaves out real-world mistakes (a real program placed in the
wrong city), which a check of the application against itself can't see.

| Sets never used for tuning (cloud read) | Catchable mistakes | Caught, strict automatic score | Caught, after a hand check of the scoring |
| --- | --- | --- | --- |
| Held-out, 5 applications | 12 | 10 | 10 |
| Final, 20 applications | 17 | 4 | about 9 |
| Both | 29 | 14 (48%) | about 19 (66%) |

The hand check found that the scorer missed real catches that pointed at a different line than the answer key
(for example the grades line instead of the essay sentence). On the final set, about 9 in 10 of Gemini's flags
were real problems. These numbers were measured with Gemini 3.5 Flash; the app now uses 3.8 Flash, which matched
or beat it on the practice set.

## Privacy, in code

- Application text goes to deterministic code and Gemini Nano (`InferenceMode.ONLY_ON_DEVICE`) by default.
- A cloud model for application text is built only after the user picks the cloud or clicks "Read it closer",
  and every prompt is written to the "What was sent" log before it leaves.
- Google Search grounding only ever receives public names the user ticked.
- Firebase AI monitoring is off. App Check (reCAPTCHA Enterprise) is enforced.
- `test/guards.test.js` fails the build if any of this is broken. The rules are in `CLAUDE.md`.

## Run it yourself

```bash
npm install          # once (for the sample PDF and test-set tools)
npm test             # all tests (Node's built-in runner)
npm run dev          # serves the repo at http://localhost:8080
npm run sample:pdf   # rebuilds sample/application-<college>.pdf from sample/application.json
node eval/score.mjs heldout   # builds a test set's PDFs and scores the code checks (totals only)
```

The AI features need your own Firebase project with Firebase AI Logic, App Check and the Gemini Developer API:
put its web config and reCAPTCHA site key in `src/firebase-config.js`. On localhost, App Check only works through
a debug token, which is set in `dev/` pages only; never in `src/`, never deployed.

Gemini Nano needs desktop Chrome (Windows 10/11, macOS 13+, Linux or Chromebook Plus), at least 22 GB free disk,
and either a GPU with more than 4 GB of VRAM or 16 GB of RAM with 4+ CPU cores. Check the model at
`chrome://on-device-internals`. School-managed laptops may have it turned off by policy.

## Layout

| Path | What it is |
| --- | --- |
| `src/core/` | Pure logic, no DOM, no Firebase. Tested with `node --test`. |
| `src/core/common-app.js`, `pdf-lines.js` | Read any college's Common App preview PDF from pdf.js text positions. |
| `src/core/checks.js`, `colleges.js` | The seven code checks, and the college names for the other-college check. |
| `src/core/run-ai.js`, `extract-checks.js`, `ai-checks.js` | Gemini Nano's narrow questions, compared by code. |
| `src/core/whole-read.js` | The cloud's whole-application read and its quote check. |
| `src/core/quotes.js` | `verifyQuote` / `locateQuote`: every quote must appear word for word, or the flag is dropped. |
| `src/core/consent.js`, `privacy.js`, `sent-log.js` | The cloud choice wording, on-device status, and the "What was sent" record. |
| `src/core/cloud-names.js`, `name-context.js`, `grounding.js` | The optional Google Search name check. |
| `src/core/present.js`, `recheck.js` | Cards, headlines, the receipt, the list for the student, and re-checks. |
| `src/ai.js` | The only file that imports Firebase. Builds every model. |
| `src/app.js`, `src/ui/`, `src/styles/` | The page. |
| `sample/` | Riley, a fictional applicant: JSON source, one PDF per college, and the answer key. |
| `eval/` | Fictional test sets with answer keys, and `score.mjs`. `dev/eval.html` scores the AI on them. |
| `vendor/pdfjs/` | Mozilla pdf.js (Apache-2.0), kept in the repo instead of a CDN. |
| `test/` | Test suites, including the privacy guards. |

## License

MIT. See LICENSE.
