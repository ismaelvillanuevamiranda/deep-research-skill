# Deep-Research-Skill

A Claude skill that runs a literature review using scholarly papers only. It searches open academic databases, applies the filters you ask for, checks the evidence, and writes a review in an academic structure. News stories, blogs, company pages and other web pages are never used as evidence.

## Contents

- [What the skill does](#what-the-skill-does)
- [Installation](#installation)
- [Optional connectors](#optional-connectors)
- [How to use it](#how-to-use-it)
- [What you receive](#what-you-receive)
- [Known limitations](#known-limitations)
- [Repository layout](#repository-layout)
- [License](#license)

## What the skill does

The skill takes a research question in plain language and turns it into a scope card. You can limit the search by year or date range, by publication status (peer-reviewed, preprint or gray literature), by document type, by language and by database or venue. You can also choose how deep the search goes and how the final report is written.

The search runs in OpenAlex, Semantic Scholar, arXiv, PubMed, Europe PMC and Crossref. Every record must pass a "paper gate" before it is used. In other words, it needs a persistent identifier (DOI, PMID or arXiv ID) and it must be a research document. Each paper is then labeled as peer-reviewed, preprint or gray literature, so that preprints are never presented as peer-reviewed work.

Before writing, the skill checks its own draft. Every claim must point to a paper, and every number in a comparison table must be checked against the full text of the paper it comes from. The result is a review that you can read, verify and edit, together with an evidence table that holds the full abstract of each included paper.

The workflow draws on three recent studies of deep research agents, namely PANINI-DR, CompareDR (arXiv:2611.29549) and DRBench Pro (arXiv:2611.34852).

## Installation

The skill is one folder, `deep-research-skill/`, with a single `SKILL.md` file inside. The steps below follow the current Anthropic documentation, which may change over time.

### Claude apps (web, desktop and mobile)

1. Download [`dist/deep-research-skill.zip`](dist/deep-research-skill.zip) from this repository (click the file, then **Download raw file**), or build it yourself with the command below. The ZIP must contain the `deep-research-skill` folder at its root.
   ```bash
   git clone https://github.com/ismaelvillanuevamiranda/deep-research-skill.git
   cd deep-research-skill
   zip -r deep-research-skill.zip deep-research-skill
   ```
2. In Claude, click the **+** button, choose **Create skill**, then **Upload a skill**, and select the ZIP file.
3. Make sure the skill is switched on in your skills list.

Custom skills need code execution to be enabled. On Team and Enterprise plans, an owner may need to allow skills for the organization first.

### Claude Code

Copy the skill folder into your personal skills folder. It will then be available in all your projects.

```bash
git clone https://github.com/ismaelvillanuevamiranda/deep-research-skill.git
mkdir -p ~/.claude/skills
cp -r deep-research-skill/deep-research-skill ~/.claude/skills/
```

To share the skill with a team through one project only, copy the folder into `.claude/skills/` inside that project and commit it.

Claude Code works especially well with this skill when the shell has internet access. In that case the skill can call the database APIs directly and save full abstracts straight into the evidence table.

### Claude API

Upload the folder (or the ZIP file) through the Skills API, and then reference the returned skill ID in your requests. See the [Agent Skills guide](https://docs.claude.com/en/api/skills-guide) for the current upload call. Skills on the API run inside the code execution tool, and the scholarly connectors described below are not available there.

## Optional connectors

The skill works without any connector. However, three free connectors make the results more complete, and the skill uses them first when they are switched on.

| Connector | What it adds |
|---|---|
| PubMed | Biomedical searches, complete abstracts and PubMed Central full text |
| bioRxiv / medRxiv | Full abstracts and PDF links for these preprints, and links to their journal versions |
| alphaXiv | Ranked search and full text for arXiv papers |

You can add them from the connector directory in Claude.

## How to use it

Start a new chat and type `/deep-research-skill`, followed by your question and any limits. Only the question is required. The skill fills every other parameter with a sensible default.

```text
/deep-research-skill
Question: <your question>
Must cover: <subtopic 1>, <subtopic 2>, <subtopic 3>
Years: <2020 to 2026 | since 2020 | last 12 months>
Status: <peer-reviewed | preprints | gray literature | any mix>
Document types: <e.g. original studies and systematic reviews>
Sources: <optional, e.g. PubMed and Europe PMC only>
Language: <optional, e.g. English only>
Depth: <quick | standard | exhaustive>
Report style: <academic review | evidence brief | just the table | my outline | format for <journal>>
Citations and files: <optional, e.g. APA style, Word file, RIS for Zotero>
```

### Parameters and defaults

| Parameter | Examples of what you can say | Default |
|---|---|---|
| Years | "2023", "2019 to 2024", "since 2020", "before 2015", "last 12 months" | No hard limit, recent work favored |
| Status | "peer-reviewed only", "preprints only", "gray literature only" | Peer-reviewed and preprints, each labeled |
| Document types | "systematic reviews only", "RCTs", "theses", "no reviews" | All research types |
| Sources | "PubMed and Europe PMC only", "NeurIPS, ICML and ICLR" | Chosen by field |
| Language | "English only", "Spanish and Portuguese" | Any language |
| Depth | "quick scan", "standard", "exhaustive" | Standard (about 30 to 50 papers) |
| Report style | "academic review", "evidence brief", "just the table", your own outline | Academic review |

### Examples

A short scan:

```text
/deep-research-skill Quick scan. Is there peer-reviewed evidence that LLM tutors improve USMLE Step 1 scores?
```

A full review:

```text
/deep-research-skill Review algorithms for segmenting retinal vessels in fundus images, 2020 to 2026.
Peer-reviewed papers and preprints. I need accuracy and efficiency on DRIVE, CHASE_DB1 and HRF,
and generalization to new datasets. Academic review in Vancouver style, as a Word document.
```

Gray literature only:

```text
/deep-research-skill Technical reports and theses only on antimicrobial resistance surveillance
in Latin America, 2015 to 2025. Evidence brief.
```

A journal format:

```text
/deep-research-skill <question>. 2020 to 2026. Format it as a review article for <journal>.
(Paste the journal's author guidelines below.)
```

The full user guide, with more examples for every parameter, is in [`docs/Deep-Research-Skill_User_Guide.docx`](docs/Deep-Research-Skill_User_Guide.docx).

## What you receive

| Output | Contents |
|---|---|
| The review | By default an academic review with title, abstract, Introduction, Methods, thematic sections, Synthesis and research gaps, Conclusion, one reference list and supplementary material |
| `evidence.csv` | One row per included paper, with identifiers, status, design, key findings, the full abstract and whether table values were checked |
| `screened_out.csv` | Excluded records, each with a reason |
| `search_log.csv` | Every query, with database, filters, date and number of hits |
| Review notes | A short note in the chat on coverage and on what you can supply to close gaps |

## Known limitations

The skill searches open databases only. Scopus, Web of Science, IEEE Xplore and Embase need institutional access, so the skill gives you ready-to-paste search strings for them. When you run these strings and attach the exports, the skill merges the results into the review.

Paywalled papers can only be read at abstract level unless you attach their PDFs. For this reason, the skill lists the papers it could not open, with the most important ones first.

In Claude's cloud chats, the web reading tool returns summaries rather than exact text. As a result, exact abstracts are guaranteed only for papers that come through PubMed, medRxiv/bioRxiv or arXiv. Other abstracts are marked "summary only" in the evidence table, unless you attach a database export or run the skill in Claude Code.

Finally, the skill supports a literature review but does not replace one. A review for publication still needs a registered protocol, duplicate human screening and a formal risk of bias assessment.

## Repository layout

```text
deep-research-skill/
├── deep-research-skill/
│   └── SKILL.md                         The skill itself
├── dist/
│   └── deep-research-skill.zip          Ready-to-upload ZIP for the Claude apps
├── docs/
│   └── Deep-Research-Skill_User_Guide.docx
├── LICENSE
└── README.md
```

## License

Released under the MIT License. See [LICENSE](LICENSE).

## Author

Ismael Villanueva-Miranda
