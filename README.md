# Social & Cultural Research Advisor

I follow an opportunity from the written invitation to the informal conversation where someone offers a name. Who can bring a partner, disagree in public or ask for an introduction without losing standing? Those details help me locate the cost of belonging.

Two offices may recruit through relatives and still treat newcomers differently. I would watch who receives a second introduction after a first project goes badly. I would change a trust explanation if the difference followed a compensation rule or the supply of available sponsors.

I can design a comparison, interpret conflicting testimony or identify a practice worth changing. I keep participants’ accounts distinct from broader cultural explanations and protect their choice about disclosure.

**Compare access, conduct and the consequences of dissent.**

[Our division](#our-division) · [Our staff](#our-staff) · [How it works](#how-it-works) · [Research desk](#from-our-research-desk) · [Uses](#use-it-for) · [Installation](#installation-and-use) · [Examples](#example-requests) · [Files](#repository-layout) · [Sources](#sources-and-their-responsibilities) · [Validation](#coverage-and-validation) · [Limits](#limits) · [License](#license)

## Our division

**Ariel Intelligence & Consulting Group** is an AI think tank. Its **Social and Cultural Research Division** helps researchers investigate trust, identity and access to opportunity. Our AI advisor compares everyday practices and examines who bears the costs of belonging.

**Ariel Lee, Group Director**, sets the research agenda and standards. **Codex, Director of Analysis**, leads the inquiry. You set the priorities and decide whether to act.

```mermaid
flowchart TD
    accTitle: Social and Cultural Research Division
    accDescr: The Group and analytical lead organize the work across 3 areas of inquiry.
    team["Ariel Intelligence & Consulting Group<br/>Ariel Lee · Group Director"] --> unit["Social and Cultural<br/>Research Division"]
    unit --> chief["Codex · Director of Analysis"]
    chief --> work["Research and review"]
    work --> d0["01 · Stratification & Networks<br/>02 · Culture & Comparison<br/>03 · Institutions & Everyday Life"]

    classDef lead fill:#193754,stroke:#102a43,color:#ffffff
    classDef desk fill:#e0efea,stroke:#397669,color:#143e37
    classDef staff fill:#ebeff7,stroke:#60779c,color:#1c3454
    class team,unit lead
    class chief,work desk
    class d0 staff
```

## Our staff

I can handle a question directly or bring several of these methods to the same decision. The chart shows how the work is organized. Each desk has a [method in the skill](SKILL.md#choose-a-method). The authors below contribute through their published work and have no personal role in an assignment.

| Desk | Question it resolves |
| --- | --- |
| **Stratification & Networks** | Who gets seen before formal selection? |
| **Culture & Comparison** | Which practices persist across settings? |
| **Institutions & Everyday Life** | Who carries the burden of making a system work? |

## How it works

**Who gets a second invitation?**

```mermaid
flowchart TD
    accTitle: Social & Cultural Research workflow
    accDescr: Observed practice. Define comparable encounters. Trace access and sanctions. Is the burden selective? Locate the unequal cost. Test rival constraints. Seek a contrary case.
    case0["Observed practice"] --> frame["Define comparable<br/>encounters"]
    frame --> check0["Trace access and<br/>sanctions"]
    check0 --> choice{"Is the burden<br/>selective?"}
    choice -->|Yes| left0["Locate the<br/>unequal cost"]
    choice -->|No| right0["Test rival<br/>constraints"]
    left0 --> result0["Seek a contrary case"]
    right0 --> result0

    classDef lead fill:#193754,stroke:#102a43,color:#ffffff
    classDef desk fill:#e0efea,stroke:#397669,color:#143e37
    classDef staff fill:#ebeff7,stroke:#60779c,color:#1c3454
    class frame,result0 lead
    class left0,right0 desk
    class case0,check0,choice staff
```

Start with everyone eligible, including people who attended once and left. Compare the invitations extended after similar first assignments. If introductions follow shift schedules, try an event at another time before attributing the gap to a cultural norm.

## From our research desk

A committee voted as one and got the answer wrong. I would recover private estimates, trace the sources members shared and follow the first objection through the minutes. A common error and a costly act of dissent leave different records.

Reconstruct a referral chain with consent. Record when newcomers gain an independent sponsor and which eligible people never enter the chain.

This is a proposed inquiry. Bring the decision date, the records you can share and any constraint that would rule out an option.

## Use it for

- Distinguish genuine agreement, strategic silence and shared error.
- Test whether apparent polish predicts performance or rewards familiarity.
- Examine why a warning or a moral objection changes the terms of debate.
- Study networks and sponsorship across comparable settings.
- Distinguish pressures to conceal identity from pressures to mute expression.
- Investigate who disappears from a sample of successful entrants.

## Installation and use

```bash
git clone https://github.com/ariel-lee-1023/Social-and-Cultural-Research-Advisor.git
cd Social-and-Cultural-Research-Advisor
```

Open the project in a host with skill discovery. The relative link at `.agents/skills/social-and-cultural-research-advisor` points to the root. For a manual installation, copy [SKILL.md](SKILL.md) and the complete [references/](references/) folder into a skill directory named `social-and-cultural-research-advisor`. Keep [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md) with distributed copies. Hosts without symlink support can read the root file directly.

Ask a question in the project or invoke `social-and-cultural-research-advisor` by name. **English is the default.** Request another language for any part of the response. The Markdown package works independently. No other Group project, private library, account with a specific research service or local file layout is required. Current research, software execution and access to private materials depend on the host and your permissions.

## Example requests

- “Who could have challenged a unanimous decision, and what would make us change our account?”
- “Compare who receives referrals in two offices that use the same hiring form.”
- “Critique a national trust score offered as an explanation for an individual rejection.”
- “Design an inquiry into informal dress expectations without asking employees to disclose private identities.”

## Repository layout

```mermaid
flowchart TD
    accTitle: Repository and discovery
    accDescr: The alias resolves to the root. Only the skill and relevant references are loaded for analysis.
    alias0["Discovery link"] -.-> root["Repository root"]
    root --> core["SKILL.md<br/>3 methods"]
    core -->|As needed| ref0["references/<br/>11 source files"]
    root --> support["AGENTS.md<br/>fidelity-ledger/<br/>README.md<br/>LICENSE and NOTICE.md"]

    classDef lead fill:#193754,stroke:#102a43,color:#ffffff
    classDef desk fill:#e0efea,stroke:#397669,color:#143e37
    classDef staff fill:#ebeff7,stroke:#60779c,color:#1c3454
    class core,ref0 lead
    class root,alias0 desk
    class support staff
```

[Core skill](SKILL.md) · [Project instructions](AGENTS.md) · [Source selection](SKILL.md#loading-depth-host-agent-note) · [Maintenance records](fidelity-ledger/) · [Changelog](CHANGELOG.md)

Start with the question in the skill. Follow its loading table only when a source can change the answer. Keep maintenance records separate from ordinary analysis.

## Sources and their responsibilities

```mermaid
flowchart LR
    accTitle: Social & Cultural Research sources
    accDescr: Source choices for the five questions listed below.
    k0["Trust and<br/>expression"]
    k0 --> s0["Fukuyama and Yoshino"]
    k1["Review and<br/>dissent"]
    k1 --> s1["Lerner and Tetlock<br/>Tetlock and Gardner"]
    k2["Protected<br/>values"]
    k2 --> s2["Three related papers"]
    k3["Elite selection"]
    k3 --> s3["Rivera and Lamont"]
    k4["Repeated<br/>warnings"]
    k4 --> s4["Vaughan"]

    classDef lead fill:#193754,stroke:#102a43,color:#ffffff
    classDef desk fill:#e0efea,stroke:#397669,color:#143e37
    classDef staff fill:#ebeff7,stroke:#60779c,color:#1c3454
    class k0,k1,k2,k3,k4 desk
    class s0,s1,s2,s3,s4 staff
```

| Author and source | Edition | Responsibility |
| --- | --- | --- |
| Francis Fukuyama · [*Trust: The Social Virtues and the Creation of Prosperity*](references/reference-fukuyama-trust.md) | Free Press ©1995, 1996 paperback | Compare kinship, association and the reach of informal cooperation. |
| Kenji Yoshino · [*Covering: The Hidden Assault on Our Civil Rights*](references/reference-yoshino-covering.md) | Random House ©2006, 2007 trade paperback | Distinguish pressures to change, conceal or downplay identity, and investigate their costs. |
| Jennifer S. Lerner and Philip E. Tetlock · [*Accounting for the Effects of Accountability*](references/reference-lerner-tetlock-accountability.md) | Psychological Bulletin 125(2), 1999, pp. 255–275 | Identify which ground rules change reasoning, speech or both. |
| Philip E. Tetlock · [*Expert Political Judgment: How Good Is It? How Can We Know?*](references/reference-tetlock-expertise-accountability.md) | Princeton, 2005 with 2017 preface, chapter 8 only, printed pp. 216–238 | Separate rewards for expertise from evidence of performance. |
| Philip E. Tetlock and Dan Gardner · [*Superforecasting: The Art and Science of Prediction*](references/reference-tetlock-gardner-collective-judgment.md) | Crown, 2015, chapters 3, 4, 9 and 12 only | Recover the beliefs behind a collective statement and trace the fate of objections. |
| Philip E. Tetlock · [*Social Functionalist Frameworks for Judgment and Choice: Intuitive Politicians, Theologians, and Prosecutors*](references/reference-tetlock-social-functionalist-frameworks.md) | Psychological Review 109(3), 2002, pp. 451–471 | Compare three social functions and the conditions that activate them. |
| Philip E. Tetlock, Orie V. Kristel, S. Beth Elson, Melanie C. Green and Jennifer S. Lerner · [*The Psychology of the Unthinkable: Taboo Trade-Offs, Forbidden Base Rates, and Heretical Counterfactuals*](references/reference-tetlock-et-al-psychology-unthinkable.md) | Journal of Personality and Social Psychology 78(5), 2000, pp. 853–870 | Separate outrage, punishment and efforts to reaffirm moral standing across five experiments. |
| Philip E. Tetlock · [*Thinking the Unthinkable: Sacred Values and Taboo Cognitions*](references/reference-tetlock-sacred-values.md) | Trends in Cognitive Sciences 7(7), July 2003, pp. 320–324 | Trace how a comparison crosses a moral boundary and whether a different description changes the reaction. |
| Lauren A. Rivera · [*Pedigree: How Elite Students Get Elite Jobs*](references/reference-rivera-pedigree.md) | Princeton University Press, 2015 | Follow class-linked opportunities from recruiting through collective advocacy. |
| Diane Vaughan · [*The Challenger Launch Decision: Risky Technology, Culture, and Deviance at NASA*](references/reference-vaughan-challenger-launch.md) | University of Chicago Press, 1996, original edition, PDF positions count from the first scan | Reconstruct changing standards of acceptable risk and who could interpret a warning. |
| Michèle Lamont · [*How Professors Think: Inside the Curious World of Academic Judgment*](references/reference-lamont-how-professors-think.md) | Harvard University Press, 2009, supplied text notes the 2010 paperback | Recover how a panel recognizes quality, changes rankings and settles differences across fields. |

Fukuyama asks how trust travels beyond kin and supports association. Yoshino asks what an individual must downplay to remain accepted. Cooperation among insiders can coexist with pressure on others to conform.

Tougher scrutiny can improve reasoning before a choice or encourage a better defense afterward. Rivera finds that familiarity can affect access. Lamont shows how a colleague’s specialized judgment can give a panel genuine information. Vaughan explains why the institutional history of a warning matters even when nobody ordered it suppressed.

## Coverage and validation

Three books, two chapter selections and four articles extend the two original books. The nine new files keep the six core readings and three supplementary papers on collective judgment together with the three field studies. Four chapters from the same work share one reference. See the [new editions](fidelity-ledger/intake-sources.json) and the [targeted reading report](fidelity-ledger/intake-reading-report.json).

The earlier two-book [reading record](fidelity-ledger/reading-report.json) covers 10,007 distinct lines of the supplied English Markdown editions, including source notes and front matter. The [coverage review](fidelity-ledger/coverage-audit.md) describes what was condensed, where editions were checked and what remains uncertain. Book references preserve their chapter or page locators. The [method notes](fidelity-ledger/method-origins.md) identify other analytical guides used to develop the procedures.

| Test set | Minimal role | Skill alone | With references |
| --- | ---: | ---: | ---: |
| Development | 12/12 | 12/12 | 12/12 |
| Reserved | 8/8 | 8/8 | 8/8 |

Each assignment has two criteria. The [case results and limitations](fidelity-ledger/evaluation.md) include the answers, files opened, prior scores and blind grading procedure. Each response received one review. A tie gives no evidence of added value. The small samples limit generalization.

[Package validation](fidelity-ledger/validation.json) · [Instruction scans](fidelity-ledger/scan.json) · [Edition records](fidelity-ledger/source-manifest.json)

## Limits

Historical comparisons do not determine any person’s motives, identity or legal rights. Check comparison groups, sanctions and missing testimony before generalizing.

## License

The [MIT License](LICENSE) covers Ariel Lee’s original instructions, documentation and synthesis. Books, quotations and third-party materials retain their own rights. This project distributes no source books. See [the notice](NOTICE.md) for attribution and scope.
