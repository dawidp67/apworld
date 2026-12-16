# AP World Study Hub

Single-file study site (`index.html`). Each chapter is a `CH.push((function(){ ... })())` block holding its data; the app engine is the IIFE at the bottom.

## Adding a new chapter (do all of this every time)

1. **Chapter block**: copy an existing chapter's structure (vocab, sheet, tables, timeline, contentQ, tfQ, packet, optional notesPage, optional videos). Use the next chapter number as `id`/`num`.
2. **Teacher material** (when the user sends Knowt sets or test screenshots):
   - Vocab definitions use the teacher's wording. Turn Knowt question-style cards ("What process transferred...?") into statements ("The process that transferred...").
   - AP value ratings go in `var AP = {term: rating}` and `ap:AP` in the return. Terms must match vocab terms exactly.
   - Terms the teacher tested that have no rating go in `var TEACHER = [...]` and `teacher:TEACHER`.
   - Teacher Q&A cards go in `var TEACHER_QA = [{q, a}, ...]` and `teacherQA:TEACHER_QA` (this shows the Teacher Q&A tab).
   - Matching definitions from a real test should replace the vocab definitions for those terms, word for word.
3. **Question bank**: add an entry for the chapter id in `AP_BANK` (just above the engine). Aim for about 20 medium/hard multiple-choice questions and 12 true/false statements.
4. **Real tests are private.** The repo is public, so never put a real test's questions in `index.html` or commit them in plain text. Put them in a JSON file outside the repo and run `TEST_KEY=... node scripts/encrypt-tests.mjs <file>`; this writes the encrypted `api/_lib/private-tests.js`, and they show up under Private tests on `/admin`, where they can be switched on for `/tests`. (Chapter 17's test is the one exception: it's public on the site by earlier choice.)

## Multi-chapter review

The picker's "Review several" mode lets students check several chapters (or select/deselect all) and study them mixed together. `buildReview(ids)` in the engine merges every part of the chosen chapters into one chapter-like object, so a new chapter joins reviews automatically. Theme names are merged across chapters: use the standard ones (State-Building, Environment, Economics, Culture, Social Structure, Technology), or add an alias to `CAT_ALIAS`. Stars made in a review save to each card's own chapter. `#review-13-14-17` opens a review directly.

## Question bank format

```
mc: [stem, [correct, wrong, wrong, wrong], explanation, theme, level, "test"?]
tf: [statement, isTrue, explanation, theme, "test"?]
```
- The correct answer is always listed first; the quiz shuffles choices.
- `level` 2 = medium (cause/effect, "why"), 3 = hard (AP / unit-test style). TF bank items count as level 3.
- `theme` must be one of the chapter's `CATS`.
- Optional `"test"` marks a question copied from a real unit test (tagged "From your test" in the quiz). Don't mark which questions the student got wrong: no `"test-missed"` tags and no "You missed this one" explanations (the student asked to remove these everywhere). If a test's answer key looks wrong, keep the historically correct answer first and say so in the explanation.

## The teacher's test style (match this for level-3 questions)

The unit tests are inference-heavy. A stem gives a fact or a short summary, then asks for the best conclusion, interpretation, or evidence. Common stems:
- "[Fact]. Which conclusion is best supported?"
- "[Fact]. Which interpretation best fits this evidence?" / "...best connects these developments?" / "...best accounts for this combination?"
- "Historical summary: A; B; C. Which relationship does this pattern illustrate?"
- "Which evidence best challenges / most strongly qualifies / would best support the claim that ...?"
- "Why would it be misleading to describe ... as ...?"
- "From the perspective of [a person], why/what ...?"
- "[Fact]. Which consequence would most directly follow?"
- "Which statement most carefully expresses this connection?" (the right answer avoids overstatement: "could contribute", not "made inevitable")

Answer choices are short general statements (about 50 to 90 characters), all in the same grammatical form. Example: "Political loyalties could shape a ruler's treatment of religious authorities." Wrong answers use overstatement ("every", "immediately", "chiefly", "without any"), reversed cause and effect, the wrong actor or region, or anachronism. For "qualify" or "challenge" questions, the wrong answers are true facts that support the claim instead.

True/false statements are precise and contain one twisted detail when false (wrong actor, "chiefly by", "without incorporating", "began in response to"). Example: "The Songhay Empire fell to Portuguese forces attempting to establish control over the Niger River." (False: it fell to Moroccan forces.)

Explanations are one or two short sentences saying why the answer is right, or what the trap was.

## Checks before committing

- **Answer length:** the correct answer must not usually be the longest choice. Across the bank it should be the longest in no more than about 40% of questions. The real tests are near 25%. Lengthen a wrong answer with plausible detail to fix this.
- **Themes:** every theme value is in the chapter's `CATS`, and every question has four distinct choices.
- **Browser test:** load `index.html#chNN`, run a quiz at each difficulty, and confirm there are no console errors.

## Admin panel and banners

- `/admin` (served from `admin.html` through `vercel.json`) is the owner's control panel: banners, the current unit, and hiding chapters.
- Server code lives in `api/`: `api/site.js` (public, read-only settings) and `api/admin.js` (password-protected). Shared code is in `api/_lib/site-config.js`, which validates everything before saving.
- Settings are one JSON file in a private Vercel Blob store (`BLOB_READ_WRITE_TOKEN`). The password is the `ADMIN_PASSWORD` environment variable in Vercel. Never put either in the repo.
- `index.html` loads `/api/site` on start and shows banners in `#pickerBanners` and `#pageBanners`. It must keep working when the API is missing (for example, when opened as a file).
- Private tests: `api/admin.js` actions `tests` and `test` decrypt `api/_lib/private-tests.js` with the `TEST_KEY` environment variable, only for a logged-in admin. Decrypting and question ids live in `api/_lib/private-tests-access.js`.
- `/tests` (served from `tests.html`, API `api/tests.js`) is the second panel: practice tests for everyone else, behind one shared password. The owner sets that password in `/admin` (stored only as a salted scrypt hash, `testsPass`, never sent to the browser; changing it signs everyone out). The owner picks which tests show and hides single questions in `/admin`; that is `testsPanel: {note, tests: {id: {on, hidden: [question ids]}}}` in the settings file. A /tests login can't use the admin API. Removing a question from a test for good means re-encrypting the test without it.
- Neither `/admin` nor `/tests` is linked from the study site. Keep it that way: they are reached by typing the URL only.

## Footer

The hub page ends with `<footer class="site-foot">`: "Made by Dawid Pankiewicz", linking to https://dawidapps.dev. Every site Dawid makes has this link back; keep it.

## Analytics

Vercel Web Analytics uses the plain-HTML snippet (not the npm package, which needs a build step): a small loader before `</body>` in `index.html` and `tests.html` that pulls `/_vercel/insights/script.js`. It only fires over http/https, so opening the file directly requests nothing. Nothing to do per chapter. `/admin` is left out on purpose, so the owner's own visits stay out of the numbers.

Microsoft Clarity (heatmaps and session recordings, project id `zpn341iaie`) sits right after the Vercel loader in the same two pages, with the same http/https check. It loads `https://www.clarity.ms/tag/...`. Keep it off `/admin` too.

## Videos tab

A chapter can have `var VIDEOS = [{section, note?, items:[{topic, title, covers, url}]}]` and `videos:VIDEOS` in its return. The Videos tab shows only on chapters that have it (Chapter 20 has the Heimler's History videos), and reviews merge them like the other parts.
