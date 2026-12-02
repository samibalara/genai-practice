# Gatherwell

> Gatherwell helps people who have just moved to a new city find a church that fits them. Users weigh what matters to them, like denomination, worship style, beliefs, language, and community for their stage of life, and get a short, explained list of churches worth visiting.

**Intended user:** an adult who has recently moved to a new area (for example, a graduate student, young professional, or newly married couple) and is looking for a church community.

**Author:** Sami Balara · ESTEEM, University of Notre Dame

## Final Project Documents

- 📄 **[Final Product Requirements Document (prd-final.md)](prd-final.md)**
- 📝 **[Implementation and Ethics Write-Up (implementation-ethics.md)](implementation-ethics.md)**
- 🎥 **[Demo Video](#demo-video)**
- ✅ Checkpoint materials: [Peer feedback response](#show-how-i-used-peer-feedback) · [Test results and before-and-after](#evaluate-the-revised-prototype) · [Risk response](#address-one-concrete-risk) · [AI-use disclosure](#ai-use-disclosure)

## Demo Video

**[Watch the Gatherwell demo on Google Drive](https://drive.google.com/file/d/18rWAMzH8TNn_ZZT3qlZPshJX6E-pnMgH/view?usp=sharing)**

## How to Open the Prototype

**Live prototype:** https://church-match-prototype.replit.app

No account or login is needed. Preferences are saved only in your own browser.

1. Open the link and click **Find My Church**.
2. Answer the 5 core questions (denomination, worship style, distance, language, service time) and mark how much each matters: **Must have**, **Prefer**, **Doesn't matter**, or **Still figuring it out**. Optional extra questions appear under **Answer more questions to refine my matches**.
3. Review your matches. Each card shows a match %, **Why this matched**, potential differences, and a source label.
4. **Save**, **Compare**, open a profile, or click **Not for me** to remove a church.

**Sample inputs to try**

| Try this | What you should see |
| --- | --- |
| Denomination: Baptist, **Must have** | Only The Gathering (Baptist) appears |
| Language: Spanish, **Must have** | Only the 3 churches whose profiles list Spanish appear |
| Catholic and Baptist both as **Must have** | A message naming the conflict and asking you to relax one |
| Submit with no answers | "Answer the 5 core questions first" instead of match scores |
| Worship: Contemporary, **Prefer**, within 10 miles | A ranked list across denominations with reasons |

**Code:** the app lives in [`artifacts/church-match/`](artifacts/church-match/). The matching logic is in [`artifacts/church-match/src/data.ts`](artifacts/church-match/src/data.ts). Tests are in [`tests/`](tests/). Run them with `pnpm test`, or with `node --experimental-strip-types --test tests/*.test.mjs`.

## First Working Slice

Fill out the questionnaire, get churches matched and explained based on your preferences, and save the ones you like.

## AI: Working vs. Simulated

**The AI matching in this prototype is simulated.** Gatherwell does **not** call a language model or any AI API. My checkpoint README described it as "Working AI via API." That was inaccurate, and I have corrected it here.

| Part of the product | How it actually works |
| --- | --- |
| Must Have filtering | **Rule-based.** Churches that fail any Must Have are removed |
| Match % and "Why this matched" | **Rule-based scoring (simulated AI).** Must Have = 2 points, Prefer = 1 point. Score = points earned ÷ points possible |
| Church profiles, photos, locations | **Sample data.** 9 fictional Indianapolis-area churches |
| Source labels ("Church-provided," "Platform verified," "User reported") | **Simulated.** They illustrate a planned verification process |
| Saved churches, preferences, "Not for me" | **Functional.** Stored in the browser's local storage |
| Plan a Visit | **Partial.** Saves a note on the device; does not contact any church |

See the [final PRD](prd-final.md#4-ai-role) for where a real language model could add value in a future version.

## Original Prototype Test Results (first checkpoint)

1. **Test 1:** Pass. Produced good options for a person who was open to different things.
2. **Test 2:** Fail. When I marked many topics as "Must have," the app returned the same options as before, so the results were not specific to the person.
3. **Test 3:** Fail. Same problem as Test 2. It didn't adapt to the individual or ask clarifying questions.

## Known Limitations

- All church profiles, photos, and locations are fictional sample data for the Indianapolis area.
- Match scores are coarse and often tie (for example, three churches at 100% when only worship style and distance are answered).
- The optional "Anything else?" text answer is collected but not used in matching.
- Source labels are illustrative; no real verification takes place.
- Preferences are stored on one browser only, and distance is a fixed value per church, not calculated from the user's address.

## Show How I Used Peer Feedback

I received three peer reviews and an instructor score breakdown. Two reviewers could not open the prototype (the Replit link showed a "Run this app" or "not available" message), so they reviewed the README and screenshots instead. One reviewer completed the questionnaire and saw results. The most consistent feedback was that results did not change based on the user's answers, especially "Must Have" choices.

| Feedback or observed issue | Decision | What changed, or why it was deferred |
| --- | --- | --- |
| Matching returned the same churches no matter what the user answered (also shown in my own tests). | Acted on | Rewrote the matching so answers change the results. Churches are filtered by Must Haves first, then scored by "Prefer" answers. |
| "Must Have" answers were not respected (e.g., Baptist as a Must Have still returned Catholic churches). | Acted on | Must Have answers are now hard filters applied before scoring. If no church meets every Must Have, the app says so and names the conflicting choices. |
| Add a test to check the Must Have rule. | Acted on | Added 9 automated tests in `/tests`, all passing. These tests check that the app follows its rules; they do not prove the matches are good. |
| Different churches showed the same match score, making it unclear whether the AI used the answers. | Adapted | Each result now shows a "Why this matched" line with ✓/✗ for each preference. Scores can still tie (see Known Limitations). |
| The README said "Working AI via API," but it was not clear what was real vs. simulated. | Acted on | Added the "AI: Working vs. Simulated" section above. It explains that matching is rule-based and the data is fictional. |
| Church images were broken. | Acted on | Added fictional demo images, with a fallback (church icon + name) if an image fails to load. |
| Reviewers could not open the prototype, and this repo only contained the README. | Acted on | Published a stable link (church-match-prototype.replit.app) and pushed the full app code and tests to this repo. |
| The questionnaire is long; offer a shorter default form. | Adapted | The default form asks 5 core questions (denomination, worship style, distance, language, service time). "Answer more questions to refine my matches" reveals the rest. |
| The "Not for me" button could help the algorithm learn. | Deferred | "Not for me" removes a church from your results on this device, but learning across sessions would need user accounts and stored history, which is beyond this project's scope and timeline. |

I prioritized the issues that broke the core task first: matching that ignored user input, the unreachable app, and the missing code. A church-matching tool only works if users trust that their non-negotiables, like denomination, are respected. Next came fixes for clarity and trust (identical scores, broken images, unclear AI documentation). I adapted the shorter-form idea so the app is faster for new users without losing detail for people who want it, and deferred cross-session learning because it does not fit this project's scope or time.

## Evaluate the Revised Prototype

Before each test, I wrote down what a successful result would look like. The actual results below come from running each input through the app's matching code (`data.ts`), the same code the live prototype uses. The empty-input screen was also confirmed in the live app and demo video.

| Case | Input or action | Expected result / success criterion | Actual result | Pass, partial, or fail | Implication or next step |
| --- | --- | --- | --- | --- | --- |
| Typical 1 | A newcomer open to different denominations: no Must Haves, Contemporary worship as Prefer, within 10 miles. | A ranked list of nearby churches across denominations, with different match scores and reasons mentioning worship style and distance. | All 9 churches shown across 8 denominations, ranked with reasons. But scores fell into only three levels: 3 churches tied at 100%, 3 at 50%, 3 at 0%. | Partial | Ranking works, but ties make the % less meaningful. Use finer-grained scoring or plain-language fit levels. |
| Typical 2 | A user set on a denomination: Baptist as Must Have, Traditional worship as Prefer, English as Prefer. | Only Baptist churches appear. No Catholic or Presbyterian churches. | Only The Gathering (Baptist) appears, at 80%, with "Worship style may feel different" listed as a potential difference. | Pass | Core fix confirmed. Keep the automated test so the filter doesn't break later. |
| Challenge | Contradictory Must Haves: Catholic AND Baptist. | The app does not quietly pick one. It explains the conflict and asks the user to relax a Must Have. | No results, and the message: "No churches match all your must-haves (Catholic denomination, Baptist denomination). Try relaxing one." | Pass | Works as intended. A future version could suggest which one to relax. |
| Invalid or empty | Submit the questionnaire with no answers. | No crash and no made-up match scores. | The app detects that no preferences were given and shows "Answer the 5 core questions first" instead of scores. | Pass | Works as intended. |
| Risk | Spanish-language service as a Must Have, where most church profiles don't list Spanish. | The app does not claim a church offers Spanish services unless the profile says so. Missing details show "Not listed." | Only the 3 churches whose profiles list Spanish appear. All others are excluded. An automated test confirms that a church with no language listed is excluded. | Pass | The safeguard works with this data. Remaining risk: real churches that offer Spanish but don't list it would be hidden. |

**Before and after (Must Have filtering):** In the original prototype, marking topics as Must Have returned the same list as an open search (Test 2 above: **Fail**). Peers also saw Catholic churches returned for a Baptist-only search. In the revised prototype, Baptist as a Must Have returns only The Gathering, the one Baptist church (**Pass**).

### What Does the Evidence Tell Me?

The core promise now works: Must Haves act as hard filters, so results change with what the user says matters. A Baptist-only search returns only Baptist churches, a Spanish-language Must Have returns only churches that list Spanish, and conflicting or empty answers produce clear messages instead of made-up scores. All 9 automated tests pass. What remains unreliable is the match percentage itself. With only a few answers, scores bunch into a few levels, so three different churches can tie at 100%, and the number looks more precise than it is. This is still untested with real people and real church data: all nine profiles are fictional, and no one who is actually church hunting has tried it. So the results support part of the value I claim (a newcomer can trust that their non-negotiables are respected), but not the claim that Gatherwell finds a good cultural or community fit. Next, I would make the scoring less coarse, and test with a handful of real newcomers using real profiles for one city to see whether their top matches feel right. It's still not working exactly how I would like it to, but I am seeing real improvements.

## Address One Concrete Risk

**Risk chosen:** the app presenting guessed church details as facts.

**Status:** Implemented and tested at the logic level (see the Risk row in the test table above).

**What I changed:**

- Matching only uses details that are in the church data. Nothing is inferred from a church's name or neighborhood.
- Any detail missing from the data shows as "Not listed" on the result card and profile.
- If a Must Have can't be confirmed from the data (for example, a Spanish-language service when no language is listed), it counts as not met, and the church is not shown as a match.
- Each result card says "Confirm details with the church before visiting," right next to the details, not as a footer disclaimer.
- Users can reject a result with "Not for me" and change their preferences without restarting the questionnaire.

The people most affected are newcomers who rely on the app because they don't know the area yet, especially users who need a service in a specific language or who care deeply about a church's beliefs. If the app guessed a detail and showed it as fact, someone could drive to a service they can't understand, or join a community whose teachings don't match their own, and they would have no reason to doubt the high match score. This connects to the course theme of over-reliance on AI: a confident percentage and a polished card encourage users to trust the output without checking it. It also connects to fairness, because guesses would most likely be wrong for smaller, immigrant, or less-documented churches whose listings have less information. My change keeps the app to the facts it actually has, makes missing information visible, and keeps the user in control of rejecting results. The remaining risk is that the church data itself can be outdated or incomplete. "Not listed" may also hide good churches that simply have sparse listings, and users may still treat the match score as a recommendation rather than a starting point.

## AI-Use Disclosure

**Tools used**

- **Claude (Anthropic):** for planning revisions, turning peer feedback into fix lists, drafting prompts for Replit, drafting and editing sections of this README, and drafting the final PRD and implementation/ethics write-up from my project materials. Claude also made README edits in this repo through the Claude in Chrome extension, at my request.
- **Replit Agent:** to write and change the app code.
- **AI model inside the product:** none. The matching is simulated with rule-based scoring (see [AI: Working vs. Simulated](#ai-working-vs-simulated)). An earlier version of this disclosure listed Claude as the in-product model. That was incorrect.

**Development assistance**

AI helped me turn scattered peer-review comments into a prioritized list of fixes, write step-by-step prompts for Replit Agent, plan test cases, and draft the feedback, evaluation, risk, PRD, and ethics documents. Replit Agent wrote and edited the code for matching, filtering, the questionnaire, and tests. I decided which feedback to act on, adapt, or defer, chose the risk to address, and reviewed everything before submitting it.

**Representative prompts**

1. *To Claude:* "Write me a prompt to feed into Replit that would make it fix these things," with my peer feedback pasted in. **Produced:** one long Replit prompt covering every issue. **What I changed:** I asked for it to be split into six smaller prompts so Replit Agent handles one fix at a time and I can check each change before moving on.
2. *To Replit Agent:* "Treat every 'Must Have' answer as a HARD FILTER that runs before any ranking. Example: if Baptist is a Must Have, no Catholic, Presbyterian, or other non-Baptist churches may appear." **Produced:** must-have filtering in the matching code, the conflict message, and automated tests. **What I changed:** I checked the results with a Baptist-only search and the other test cases in the table above.
3. *To Claude:* "Can you write some expected or hypothetical values in the tables?" **Produced:** predicted results for my five test cases. **What I changed:** I kept them labeled "Predicted, not yet tested" instead of presenting them as real results, and later replaced them with actual results from the matching code.

**Human judgment**

- An early AI draft of my peer-feedback table marked every fix as "Acted on" and described the changes as finished before the code was in this repo. Claude flagged this, and I agreed to mark them "In progress" until the fixes were actually done.
- I rejected the single long Replit prompt in favor of smaller step-by-step prompts, because one large change made it hard to tell what Replit had actually modified.
- I deferred the suggestion that "Not for me" should train the algorithm over time, because it would require user accounts and stored history that are beyond this project's scope.

**Verification**

I compared AI-drafted sections against the actual peer feedback and test results, previewed README changes before committing, and checked that no classmate names or API keys appear in the repo. For the final submission, the code was reviewed against the documentation. That review found the app does not call an AI model, and I corrected every claim that said it did. The 9 automated tests and the 5 README test cases were run against the matching code. **Still needs checking:** testing with real users and real church data.

**AI inside the product**

- **Task:** match a user with local churches based on their questionnaire answers, and explain each match.
- **Inputs:** questionnaire answers (denomination, worship style, distance, language, service time, plus optional questions) marked Must have, Prefer, Doesn't matter, or Still figuring it out, along with the church profile data.
- **Outputs:** a filtered, ranked list with match percentages, "Why this matched" reasons, and potential differences.
- **Current status:** simulated. All matching is rule-based scoring in the browser. No language model is called.

**Final project update:** For the final submission, I used Claude to review my code against my documentation, run my test cases through the matching code, draft the final PRD and the implementation and ethics write-up, and reorganize this README. I reviewed and revised these materials.
