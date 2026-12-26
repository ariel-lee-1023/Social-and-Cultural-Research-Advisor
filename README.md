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
    work --> d0["Stratification &<br/>Networks"]
    work --> d1["Culture & Comparison"]
    work --> d2["Institutions & Everyday<br/>Life"]

    classDef lead fill:#193754,stroke:#102a43,color:#ffffff
    classDef desk fill:#e0efea,stroke:#397669,color:#143e37
    classDef staff fill:#ebeff7,stroke:#60779c,color:#1c3454
    class team,unit lead
    class chief,work desk
    class d0,d1,d2 staff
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
    choice -->|Yes| left0["Locate the unequal cost"]
    choice -->|No| right0["Test rival constraints"]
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

Reconstruct a referral chain with consent. Record when newcomers gain an independent sponsor and which eligible people never enter the chain.

This is a proposed inquiry. Bring the decision date, the records you can share and any constraint that would rule out an option.

## Use it for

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

- “Compare who receives referrals in two offices that use the same hiring form.”
- “Critique a national trust score offered as an explanation for an individual rejection.”
- “Design an inquiry into informal dress expectations without asking employees to disclose private identities.”

## Repository layout

```mermaid
flowchart LR
    accTitle: Repository and discovery
    accDescr: The alias resolves to the root. Only the skill and relevant references are loaded for analysis.
    alias0["Discovery link"] -.-> root["Repository root"]
    root --> core["SKILL.md<br/>3 methods"]
    core -->|As needed| ref0["references/<br/>2 book files"]
    root --> guide["AGENTS.md"]
    root --> audit["fidelity-ledger/<br/>Sources and checks"]
    root --> docs["README.md<br/>LICENSE and NOTICE.md"]

    classDef lead fill:#193754,stroke:#102a43,color:#ffffff
    classDef desk fill:#e0efea,stroke:#397669,color:#143e37
    classDef staff fill:#ebeff7,stroke:#60779c,color:#1c3454
    class core,ref0 lead
    class root,alias0 desk
    class guide,audit,docs staff
```

[Core skill](SKILL.md) · [Project instructions](AGENTS.md) · [Book selection](SKILL.md#loading-depth-host-agent-note) · [Maintenance records](fidelity-ledger/) · [Changelog](CHANGELOG.md)

Start with the question in the skill. Follow its loading table only when a source can change the answer. Keep maintenance records separate from ordinary analysis.

## Sources and their responsibilities

```mermaid
flowchart LR
    accTitle: Social & Cultural Research sources
    accDescr: Choose the appropriate book for the point in dispute. Each branch shows one responsibility.
    core["Social & Cultural<br/>Research"] --> k0["Cooperation"]
    k0 --> s0["Fukuyama · Trust"]
    core["Social & Cultural<br/>Research"] --> k1["Identity and expression"]
    k1 --> s1["Yoshino · Covering"]

    classDef lead fill:#193754,stroke:#102a43,color:#ffffff
    classDef desk fill:#e0efea,stroke:#397669,color:#143e37
    classDef staff fill:#ebeff7,stroke:#60779c,color:#1c3454
    class core lead
    class k0,k1 desk
    class s0,s1 staff
```

| Author and book | Edition | Responsibility |
| --- | --- | --- |
| Francis Fukuyama · [*Trust: The Social Virtues and the Creation of Prosperity*](references/reference-fukuyama-trust.md) | Free Press ©1995, 1996 paperback | Compare kinship, association and the reach of informal cooperation. |
| Kenji Yoshino · [*Covering: The Hidden Assault on Our Civil Rights*](references/reference-yoshino-covering.md) | Random House ©2006, 2007 trade paperback | Distinguish pressures to change, conceal or downplay identity, and investigate their costs. |

Fukuyama asks how trust travels beyond kin and supports association. Yoshino asks what an individual must downplay to remain accepted. Cooperation among insiders can coexist with pressure on others to conform.

## Coverage and validation

The [reading record](fidelity-ledger/reading-report.json) covers 10,007 distinct lines of the supplied English Markdown editions, including source notes and front matter. The [coverage review](fidelity-ledger/coverage-audit.md) describes what was condensed, where editions were checked and what remains uncertain. Book references preserve their chapter or page locators. The [method notes](fidelity-ledger/method-origins.md) identify other analytical guides used to develop the procedures.

In four local assignments the minimal role scored 8/8, the skill alone 8/8 and the skill with access to the reference files 8/8. See the [case results and limitations](fidelity-ledger/evaluation.md). Each answer received one independent review. These scores describe the cases tested. A tie gives no evidence of added value.

[Package validation](fidelity-ledger/validation.json) · [Instruction scans](fidelity-ledger/scan.json) · [Edition records](fidelity-ledger/source-manifest.json)

## Limits

Historical comparisons do not determine any person’s motives, identity or legal rights. Check comparison groups, sanctions and missing testimony before generalizing.

## License

The [MIT License](LICENSE) covers Ariel Lee’s original instructions, documentation and synthesis. Books, quotations and third-party materials retain their own rights. This project distributes no source books. See [the notice](NOTICE.md) for attribution and scope.
