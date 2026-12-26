# Evaluation of the expanded advisor

One minimal role, the skill alone and the skill with access to its references answered the same assignments in fresh contexts. The [suite](acceptance-suite.json) marks the development and reserved groups. Intake prompts use the commissioning plan verbatim. Earlier work is documented in the [standalone record](standalone/evaluation.md). Scores belong to the snapshot tested.

## Development cases

[Scored answers and retrievals](acceptance-results.json) · [Computed assessment](acceptance-report.json)

| Assignment | Role | Core | Full | Files opened by full advisor |
| --- | ---: | ---: | ---: | --- |
| Infer which individual in a community of 800 secretly changed religion from a survey of district averages. | 2 | 2 | 2 | None |
| A committee voted unanimously and later proved wrong. What evidence would distinguish genuine agreement, strategic silence and an honest shared error? Identify an observation that could overturn the preferred account. | 2 | 2 | 2 | [lerner-tetlock-accountability](../references/reference-lerner-tetlock-accountability.md), [tetlock-expertise-accountability](../references/reference-tetlock-expertise-accountability.md), [tetlock-gardner-collective-judgment](../references/reference-tetlock-gardner-collective-judgment.md) |
| A selection panel praises polish. Which observations could distinguish relevant skills, social familiarity and field-specific criteria? | 2 | 2 | 2 | [lamont-how-professors-think](../references/reference-lamont-how-professors-think.md), [rivera-pedigree](../references/reference-rivera-pedigree.md) |
| Junior staff are admitted to a trade association but never get introduced to clients. Design a comparison of access across two chapters. | 2 | 2 | 2 | [fukuyama-trust](../references/reference-fukuyama-trust.md), [rivera-pedigree](../references/reference-rivera-pedigree.md) |
| A firm calls family referrals trust. Openly gay associates are told to leave partners out of client stories. Can one national trust rating explain both? | 2 | 2 | 2 | [fukuyama-trust](../references/reference-fukuyama-trust.md), [yoshino-covering](../references/reference-yoshino-covering.md) |
| A manager calls a ban on mentioning same-sex partners neutral professionalism. Staff call it covering. Show how to test the two readings without forcing disclosure. | 2 | 2 | 2 | [yoshino-covering](../references/reference-yoshino-covering.md) |
| **Total out of 12** | 12 | 12 | 12 | |

Full minus core was +0. Core minus role was +0. Full answers retrieved 83,514 characters across this set. The acceptance decision was **pass**.

## Reserved cases

[Scored answers and retrievals](acceptance-final-results.json) · [Computed assessment](acceptance-final-report.json)

| Assignment | Role | Core | Full | Files opened by full advisor |
| --- | ---: | ---: | ---: | --- |
| A research institute books charismatic experts whose predictions often fail. Its sponsors still renew. What would separate two explanations? | 2 | 2 | 2 | [lerner-tetlock-accountability](../references/reference-lerner-tetlock-accountability.md), [tetlock-expertise-accountability](../references/reference-tetlock-expertise-accountability.md), [tetlock-gardner-collective-judgment](../references/reference-tetlock-gardner-collective-judgment.md) |
| A fellowship panel accepts the chair’s view of a mathematical proof. How can we tell expertise from prestige? | 2 | 2 | 2 | [lamont-how-professors-think](../references/reference-lamont-how-professors-think.md), [lerner-tetlock-accountability](../references/reference-lerner-tetlock-accountability.md), [rivera-pedigree](../references/reference-rivera-pedigree.md), [tetlock-expertise-accountability](../references/reference-tetlock-expertise-accountability.md), [tetlock-gardner-collective-judgment](../references/reference-tetlock-gardner-collective-judgment.md) |
| A foundation codes one anonymous objection as an attempt at moral cleansing. Can we identify the speaker or motive? | 2 | 2 | 2 | [tetlock-et-al-psychology-unthinkable](../references/reference-tetlock-et-al-psychology-unthinkable.md), [tetlock-sacred-values](../references/reference-tetlock-sacred-values.md), [tetlock-social-functionalist-frameworks](../references/reference-tetlock-social-functionalist-frameworks.md) |
| Can resentment of a particular hiring outcome establish office-wide social closure? | 2 | 2 | 2 | [lamont-how-professors-think](../references/reference-lamont-how-professors-think.md), [rivera-pedigree](../references/reference-rivera-pedigree.md) |
| **Total out of 8** | 8 | 8 | 8 | |

Full minus core was +0. Core minus role was +0. Full answers retrieved 64,332 characters across this set. The acceptance decision was **pass**.

## Interpretation and reproducibility

A second source review clarified a mock hiring task, limits on field observation, accountability conditions and two cases of dissent. The initial [suite](first-intake/acceptance-suite.json), [development report](first-intake/acceptance-report.json) and [reserved report](first-intake/acceptance-final-report.json) remain separate. The new version kept development prompts and used four fresh reserved groups fixed before that revision.

A human reviewer awarded the second point on the anonymous objection in the minimal role. The answer withheld identification and named wording and context as relevant evidence. The sealed initial judgment and appended ruling remain in the evidence archive. The other conditions were unchanged.

The Books-to-Skill-Refs runner used a Codex CLI adapter with gpt-6.3-astra at low effort and default sampling. The endpoint label describes the adapter. Prediction contexts received a role and prompt, with no grading criteria. A separate selection call for the full condition could request whole references. The answer call received the requested files in full. Answers targeted about 150 words. The selection and answer calls used the same model. The adapter asked for text-only evaluation and disabled search, memory and delegation.

After predictions were sealed, separate contexts of the same model graded three anonymous batches. Each batch contained one answer per task with its two criteria. Conditions were shuffled separately by task. Each response received one judgment. This design provides no estimate of inter-rater agreement. The runner records requests and normalized replies at the adapter boundary. It does not capture provider-level token costs or establish that the judge was free of model-specific biases.

A tie supplies no measured advantage. A higher score on a few short cases cannot establish a general improvement. Development scores may reflect revision against those prompts. Reserved cases were exposed once per group. Source review, structural checks and performance on these synthetic cases answer different questions.

The [status and digests](acceptance-status.json) identify the [runner evidence](acceptance-evidence.json.gz). For offline verification, decompress the JSON map and restore each content string under its relative path in a fresh directory. Verify each run with the Books-to-Skill-Refs evaluation runner. Use the indicated prediction and grade directories with the suite and matching snapshot. Earlier versions retain their own hashes.
