# Gatherwell: Implementation and Ethics Write-Up

**Author:** Sami Balara · **Project:** Gatherwell (church matching for newcomers) · **Prototype:** [church-match-prototype.replit.app](https://church-match-prototype.replit.app)

## Product Judgment

I first chose this problem based off of a personal experience I had when I moved to South Bend for the first time. I desperately wanted a community like I had in Cincinnati, but I spent so much time going to and meeting people at different churches. It took me a lot of time and effort to find somewhere that aligned with my values and what I want in my life, and I made the assumption that this happens o other people in other places! I built something for myself, but for all types of people out there of different denominations and religions to find the place that they can meet God with other people. Right now, search engines return lists of names and addresses. They say little about what makes a church feel like home: worship style, beliefs, whether there are people at your stage of life, and practical details like parking or childcare. I thought AI could help by turning a newcomer's priorities into a short, explained list of places worth visiting.

My understanding of the AI role changed a lot. At first I pictured the AI doing all the matching, so I described the prototype as "Working AI via API" and treated it as a black box that read the questionnaire and returned churches. Peer review and my own tests showed that this didn't work. Results stayed the same no matter what a user said mattered, and a Baptist-only search returned Catholic churches. That pushed me to separate two kinds of decisions. **Non-negotiables** like denomination and language should be hard, predictable rules that a user can count on. **Softer, fuzzier fit** is where AI might help later. In the end, I prioritized trust over cleverness. A match that ignores someone's non-negotiables is worse than no match.

## Building with AI

I built Gatherwell mostly with AI tools. Replit Agent wrote and edited the code. I used Claude to turn peer feedback into a prioritized fix list, write prompts for Replit, plan test cases, and draft documentation.

**Where AI helped:** AI let me build a polished, multi-page app (questionnaire, results, compare, saved churches) that I could not have coded by hand in the time available. It was also useful for organizing scattered feedback into decisions I could act on.

**Where it created problems:** AI tools made it easy to say more than I could support. The clearest example came while finalizing this project. My README said the matching used "Working AI via API," and my AI-use disclosure listed Claude as the model inside the product. When Claude reviewed the actual code, it found that the app never calls a language model. The "AI matching" is a weighted scoring formula that runs in the browser against nine fictional church profiles. I had repeated a claim from the early build without checking it. I corrected the README and PRD to describe the AI as simulated.

**Where my judgment mattered:**
- When I asked Claude for help with my Replit fixes, it produced one long prompt covering every issue. I rejected that and asked for six smaller prompts, so Replit would make one change at a time and I could check each before moving on.
- When I asked for "hypothetical values" to fill my test table, I kept them labeled "Predicted, not yet tested" instead of presenting them as real results. I later replaced them with results from running the matching code.
- I also judged a lot of the color schemes, the questionnaire questions, the font, and different GitHub inputs. 

## Risks and Trade-offs

**Risk 1: Over-reliance on a confident match score.**
- *Who is affected:* newcomers who rely on Gatherwell because they don't know the area yet. They have the least ability to notice when it is wrong.
- *How:* a polished card with "100% match" invites people to accept the result without checking. This connects to the course theme of over-reliance on AI, which human-factors research calls **automation bias**: people tend to defer to automated recommendations even when they have reason to doubt them (Parasuraman & Manzey, 2010).
- *Why it matters here:* the stakes are personal. If a detail is wrong, such as a Spanish-language service that doesn't exist, someone could drive to a service they can't follow. Or they could join a community whose teachings don't match their own. My own evidence shows the score can be misleading. With only worship style and distance answered, three different churches tied at 100%, which suggests more certainty than the data supports.

**Risk 2: Unfair representation of churches with less information.**
- *Who is affected:* smaller, immigrant, or less-documented congregations, which tend to have thinner online profiles. Newcomers searching for those communities are also affected.
- *How:* in any matching system, a church only scores well for what its profile *says*. My safeguard deliberately treats missing information as "not met," which protects users from guesses. The trade-off is that a church that does offer a Spanish service but never listed it simply disappears from a Spanish-speaker's results. This connects to the course concept of **fairness and bias**: a rule that looks neutral, "only count what's listed," can still systematically disadvantage groups whose data is incomplete.

There is also a privacy dimension. Religious belief is sensitive personal information, so I chose not to require an account. Preferences are stored only in the user's own browser, and nothing is sent to a server. The trade-off is that users lose their preferences if they switch devices.

## Safeguards and Limits

The safeguard I implemented targets the most dangerous failure: presenting guessed church details as facts.
- The matching only uses fields that exist in a church's profile, and missing details display as "Not listed."
- A Must Have that can't be confirmed from the data counts as not met.
- Every result card shows "Confirm details with the church before visiting," right next to the details rather than in a footer.
- "Not for me" lets users reject a result without restarting.
- If a user's Must Haves conflict, the app names the conflict instead of quietly returning poor matches.

**What my evidence shows:** these safeguards work at the logic level. All nine automated tests pass. With Spanish-language service as a Must Have, only the three churches whose profiles list Spanish appear. A church with no language listed is excluded. Catholic and Baptist together as Must Haves return no results and a message that names both. An empty questionnaire shows "Answer the 5 core questions first" instead of made-up scores.

**What risk remains:**
- The tests only check that the app follows its own rules. They say nothing about whether matches feel right to real people.
- All profiles are fictional, so I haven't tested how the system behaves with outdated or messy real data.
- The source labels ("Platform verified," etc.) are illustrations of a process that doesn't exist yet. A real version would need actual verification, or the labels would become another source of false confidence.
- The over-reliance risk is only partly solved. The coarse scoring still produces ties, and a disclaimer can't fully counter a big percentage on the screen. A better next step may be to replace percentages with plain-language fit levels.
- The fairness trade-off from Risk 2 remains open.

## Entrepreneurial Learning

The biggest lesson that I learned was the speed at which we could build something that matters. Without AI, I could never do this because I didn't have the skills to do it. Now, the possibilities are truly endless. There is no limit to what someone can build and how fast they can build it. It's really impressive when you stop to think about it. This will change the world and make everyone an entrepreneur. 

The second lesson is that the most valuable part of Gatherwell turned out not to be "AI." It was clear rules for non-negotiables, honest handling of missing information, and explanations a user can check. AI should be added where rules break down, such as interpreting free-text answers, not as a label on the whole product.

The third lesson is to test with real users before adding complexity. My tests prove the app follows its rules, but not that newcomers would trust it. In my capstone, I will try to get a rough version in front of a few real users early and measure whether it solves their problem before investing in more features.

---

### Sources

- Parasuraman, R., & Manzey, D. H. (2010). Complacency and bias in human use of automation: An attentional integration. *Human Factors, 52*(3), 381–410. https://doi.org/10.1177/0018720810376055
- Google PAIR. *People + AI Guidebook*, "Explainability + Trust." https://pair.withgoogle.com/guidebook/

*AI assistance: Claude helped draft and edit this write-up from my project materials. I reviewed and revised it. See the [AI-Use Disclosure](README.md#ai-use-disclosure).*
