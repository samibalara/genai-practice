# Gatherwell: Final Product Requirements Document

**Author:** Sami Balara · **Course:** Generative AI + Algorithms, ESTEEM · **Submitted prototype:** [church-match-prototype.replit.app](https://church-match-prototype.replit.app) · **Repository:** [samibalara/genai-practice](https://github.com/samibalara/genai-practice)

---

## 1. Problem and Primary User

**Primary user:** an adult who has recently moved to a new city (for example, a graduate student, young professional, or newly married couple) and wants to find a church community that fits them.

**Need and context:** After a move, finding a church becomes a research project. Search results and church websites list names, addresses, and service times. They rarely make it easy to compare what newcomers actually care about: denomination and beliefs, worship style, language, community for people at their life stage, and practical details like parking and childcare. Many people end up visiting churches one Sunday at a time, which is slow and discouraging.

**Intended benefit:** Gatherwell gives a newcomer a short, explained list of churches worth visiting. It respects their non-negotiables and is clear about where each church fits and where it doesn't. The product treats a match as a conversation starter, not a recommendation or decision. The app says this on the results page.

---

## 2. Central User Journey

1. **Start.** The user opens Gatherwell and clicks **Find My Church**. No account is required.
2. **Answer the core questions.** The questionnaire asks five core questions: denomination, worship style, distance, language, and service time. For each, the user marks how much it matters: **Must have**, **Prefer**, **Doesn't matter**, or **Still figuring it out**.
3. **Optionally refine.** **Answer more questions to refine my matches** opens optional questions about beliefs, community, mission, practical needs, church size, and a free-text "Anything else?" box.
4. **See results.** Gatherwell removes any church that fails a Must Have, then ranks the rest. Each result card shows:
   - a match percentage
   - a **Why this matched** line (for example, "Baptist ✓ · English services ✓ · Traditional worship ✗")
   - potential differences
   - a source label (Church-provided, Platform verified, or User reported)
   - the line "Confirm details with the church before visiting"
5. **Act on the results.** The user can **Save** a church, **Compare** two to four churches side by side, open a full profile, **Plan a Visit** (a note saved on the device; nothing is booked), or click **Not for me** to remove a church from their results.
6. **Edge cases.**
   - If no church meets every Must Have, the app says so and names the conflicting choices, e.g., "No churches match all your must-haves (Catholic denomination, Baptist denomination). Try relaxing one."
   - If the user submits no answers, the app shows "Answer the 5 core questions first" instead of match scores.

---

## 3. Features and Status

| Feature | Status | Notes |
| --- | --- | --- |
| Questionnaire (5 core + optional questions, importance levels) | **Functional** | Answers saved in the browser (local storage) |
| Must Have filtering | **Functional** | Rule-based; covered by automated tests |
| Match percentage and "Why this matched" | **Functional (simulated AI)** | Weighted rule-based scoring, not a language model |
| Conflicting Must Haves message | **Functional** | Names the conflicting choices |
| Empty-answers handling | **Functional** | Scores hidden until a preference is given |
| "Not listed" for missing details | **Functional** | Missing data is never filled in with guesses |
| Save, Compare (up to 4), Not for me, Explore with filters | **Functional** | Stored on this device only |
| Church profiles, photos, and locations | **Simulated** | 9 fictional Indianapolis-area churches with demo images |
| Source labels and "How we verify information" | **Simulated** | Labels illustrate the planned verification process; no real verification happens |
| Plan a Visit | **Partial** | Saves a note on the device; does not contact the church |
| "Anything else?" free-text answer | **Partial** | Collected but not yet used in matching |
| Real church data, accounts, learning from "Not for me," live AI explanations | **Planned** | Not part of the submitted prototype |

---

## 4. AI Role

**Current implementation: simulated.** The submitted prototype does **not** call a language model or any AI API. Matching is done by a transparent, rule-based scoring function that runs in the user's browser. Earlier drafts of the README described the matching as "Working AI via API." That was inaccurate, and it has been corrected.

| | Description |
| --- | --- |
| **Task** | Match a newcomer to churches that fit their stated preferences, and explain the fit |
| **Inputs** | Questionnaire answers with importance levels; the church profile data |
| **Outputs** | A filtered, ranked list with match percentages, "Why this matched" reasons, and potential differences |
| **Place in flow** | Between the questionnaire and the results page |
| **User control** | Users set what is a Must Have, can edit preferences at any time, can dismiss results with "Not for me," and decide what to do next themselves. The app never chooses a church for them. |

**How the simulation works:** Each answered preference earns points: 2 for a Must Have, 1 for a Prefer. A church earns those points when its profile lists that feature. The match percentage is points earned divided by points possible. Must Haves are checked first as hard filters, so a church that fails one never appears.

**Why AI could add value beyond rules, search, or templates:** Rules handle the clear-cut part well: denomination, language, and distance are yes-or-no checks, and rules make those checks reliable and testable. The parts newcomers care about most are harder to capture in checkboxes. Examples: "a church where young married couples actually have friends," or a free-text note like "I grew up Catholic but want something less formal." A language model could:

- interpret free-text answers,
- summarize long church descriptions into the user's own priorities,
- write more natural explanations.

The planned design keeps rules in charge of Must Haves and uses AI only for interpretation and explanation, limited to facts in the church's data. That way the AI can't override a non-negotiable or invent details.

---

## 5. Implementation Overview

```
User's browser
 ├─ Questionnaire (React) ──> preferences saved in local storage
 ├─ Matching (data.ts)
 │    1. meetsMustHaves()      → removes churches that fail any Must Have
 │    2. scoreChurch()         → weighted points → match % + reasons + differences
 │    3. getChurchMatchState() → sorts results, handles "Not for me" and empty states
 └─ Results, Explore, Saved, Compare, Profile pages
Data: 9 fictional church profiles in data.ts (no database or external service used for matching)
Hosting: Replit Deployment (church-match-prototype.replit.app)
Tests: 9 automated tests in /tests (node --test), all passing
```

- **Connected services:** none for matching. Replit's template includes an Express server and database setup, but the church-matching app doesn't use them.
- **Manual steps:** the church profiles were written by hand as fictional sample data.
- **Built with:** Replit Agent (code) and Claude (planning, prompts, and documentation). See the [AI-Use Disclosure](README.md#ai-use-disclosure).

---

## 6. Evidence and Decisions

Full details: [peer feedback response](README.md#show-how-i-used-peer-feedback), [test table and before-and-after comparison](README.md#evaluate-the-revised-prototype), [risk response](README.md#address-one-concrete-risk).

**Finding 1: The first prototype ignored user answers. Must Haves now work.**
- *Before:* at the first checkpoint, marking several preferences as Must Have returned the same list as an open search (my original Test 2 failed). A peer reviewer noted that a Baptist-only search still returned Catholic churches.
- *Decision:* treat every Must Have as a hard filter that runs before scoring.
- *After:* with Baptist as a Must Have, the only result is The Gathering (Baptist). An automated test confirms that every result is Baptist.

**Finding 2: Guessed details are the biggest risk, so missing data now counts against a match.**
- *Decision:* a church only meets a Must Have if its profile explicitly lists that feature. Missing details show "Not listed."
- *Result:* with Spanish-language service as a Must Have, only the 3 churches whose profiles list Spanish appear. An automated test confirms that a church with no language listed is excluded.

**Finding 3: Match scores are too coarse.**
- With only worship style and distance answered, scores fall into three levels (100%, 50%, 0%). Three different churches tie at 100%. Peers had already flagged identical scores as confusing.
- *Decision:* add the "Why this matched" ✓/✗ line so users can see *why* churches tie instead of trusting the number alone.

**What the evidence supports:** Gatherwell reliably respects non-negotiables, explains its results, and handles conflicting or empty input without making up scores.

**What remains uncertain:**
- All evidence comes from 9 fictional profiles and logic-level tests. Nothing shows the matches feel right to real people or work with real, messier church data.
- No live AI was tested, so I make no claims about model performance.

---

## 7. Limitations and Next Priorities

**Supported uses:** exploring the demo with sample preferences for the Indianapolis area. Any combination of the five core questions works.

**Try these sample inputs:**
- Baptist as a Must Have
- Spanish language as a Must Have
- Catholic and Baptist both as Must Haves
- Contemporary worship as Prefer, within 10 miles

**Known constraints:**
- Fictional data only.
- Coarse scores that often tie.
- The free-text answer is not used.
- Source labels are illustrative.
- Preferences live on one browser.
- The distance is measured from a fixed point, not the user's address.

**Most valuable next step:** test with 5–8 people who are actually looking for a church, using real profiles for one city. Ask whether their top three matches felt right and what information they still had to look up. That would show whether the core value holds before adding live AI. After that, the next build step would be using a language model to interpret the free-text answer, with rules still controlling Must Haves.
