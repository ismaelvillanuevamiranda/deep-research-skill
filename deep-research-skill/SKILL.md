---
name: "deep-research-skill"
description: "Deep research using only scholarly papers (peer-reviewed, preprints, gray literature), filtered by year, year range and type via OpenAlex, Semantic Scholar, arXiv and PubMed. Use instead of web-based deep research for literature questions."
---

# Deep Research from Scholarly Papers

This skill runs a literature-grounded investigation and writes a synthesized report in which every claim rests on a scholarly record. Use it instead of general web research whenever the user wants evidence from papers, a literature review, the state of research on a question, or results restricted by year, peer-review status or document type.

The defining rule is simple. Evidence comes only from scholarly records. A news story, blog post, press release, vendor page, Wikipedia article, encyclopedia entry, Q&A thread, slide deck, course page or social media post is never searched for, never read as evidence and never cited, even when it summarizes a paper. If a web page reports a finding, find the paper behind it and cite the paper, or leave the finding out.

The workflow follows lessons from recent deep research evaluations. A written plan with explicit subquestions beats a larger number of searches. Breadth across research directions and depth along each direction both matter. Final claims should be recoverable from saved evidence, and consequential claims need a separate verification pass before they reach the report.

## 1. Fix the scope before searching

Read the request and fill in this scope card. Keep it in the working notes and repeat it in the report's methods section.

| Parameter | How to set it | Default when the user is silent |
|---|---|---|
| Question | The research question in one or two sentences, plus any named subtopics | Required |
| Years | A single year (2023), a closed range (2018-2023), an open range (2020 onward, before 2015) or a relative window ("last 5 years", counted back from today's date and stated as explicit years) | No hard limit. Favor the last 10 years and keep older seminal papers, labeled as such |
| Status | Any combination of peer-reviewed, preprint, gray | Peer-reviewed and preprints, each labeled. Gray literature only when asked |
| Document types | Original research, reviews, systematic reviews, meta-analyses, RCTs, conference papers, theses, technical reports, working papers, conference abstracts | All research types. Editorials, letters and commentary are excluded unless asked |
| Fields and sources | Disciplines, databases or venues the user names | Chosen by field (section 3) |
| Language | Languages to include | Any language, with English titles preferred for screening |
| Depth | Quick (about 15 papers included), standard (about 30 to 50), exhaustive (systematic-review style, can take a long time) | Standard |
| Report style | Academic review, evidence brief, evidence table only, or a custom outline or journal format (section 8.1) | Academic review |

Ask the user only when an unclear parameter would change the search a lot, such as an ambiguous acronym, an unclear field, or a status choice the user seems to care about. Ask once, with AskUserQuestion when available. If the user is not there to answer, take the most reasonable reading, state it at the top of the work, and continue.

Also decide which date counts for the year filter, since papers carry several. Use the date of first public availability (online first or preprint posting) for recency questions, and the official publication year otherwise. State the rule in the report.

## 2. Write a research plan

Before the first search, write `plan.md` in the working directory with these parts.

- **Requirements.** A checklist of what the final report must cover, taken from the user's words and covering each named subtopic, the time window, the status and type filters, any comparison or output the user asked for. This list is frozen now and checked again at the end, so later drift cannot quietly drop a requirement.
- **Facets.** Three to seven research directions that together cover the question (breadth). For a clinical AI topic these might be methods, datasets, validation and performance, implementation, equity and safety, regulation.
- **Subquestions per facet.** Each with the kind of evidence that would answer it (an effect size, a benchmark result, a definition, a count of studies) and a one-line claim that a good answer must satisfy. Note dependencies, for example "identify the main benchmarks" before "compare scores on those benchmarks". These chains give the report depth.
- **Search vocabulary.** Synonyms, acronyms, spelling variants, and controlled terms (MeSH for biomedicine, ACM CCS or arXiv categories for computing).

When research uncovers a subquestion the plan missed, add it to the plan with a short reason instead of wandering off. Remove nothing from the requirements list.

## 3. Choose sources and access routes

### Which databases for which field

| Field | Primary | Secondary |
|---|---|---|
| Any field, cross-disciplinary | OpenAlex | Semantic Scholar, Crossref |
| Biomedicine, public health, clinical | PubMed, Europe PMC | OpenAlex, Semantic Scholar, medRxiv and bioRxiv |
| Computer science, AI, physics, math, statistics | Semantic Scholar, OpenAlex (arXiv source) | arXiv directly, ACL Anthology, OpenReview |
| Social sciences, economics, education | OpenAlex, Semantic Scholar | SSRN, NBER, RePEc (via scoped web search) |
| Gray literature | OpenAlex report, dissertation and preprint types, Europe PMC preprint, book and thesis sources | Government and intergovernmental repositories (via scoped web search) |

Search every facet in at least two databases. One index alone misses a lot, and overlap between two indexes is also a quick check on coverage.

### Access routes, in order of preference

1. **Scholarly connectors**, if their tools are present in the session. Examples are PubMed, bioRxiv/medRxiv, alphaXiv (arXiv full text), Consensus, Scite, Wiley Scholar Gateway and Clinical Trials. Prefer them, since they return structured records.
2. **Shell HTTP calls** (curl or Python) to the public APIs below, when the shell has open network access, as in a local Claude Code session.
3. **The web fetch tool on the API URLs below.** In cloud sessions where the shell is firewalled this is usually the working route.
4. **Web search restricted to scholarly domains** with the `allowed_domains` parameter (section 3.6). Use it for discovery when the APIs are thin, and never without a domain restriction.

At the start, probe the routes with one small OpenAlex query and note which route works, so later calls do not waste time on dead ends. The notes below record what testing found in cloud sessions, so less probing is needed.

- The shell cannot reach the APIs. Web fetch works for OpenAlex, Semantic Scholar bulk search and paper lookup, Europe PMC, Crossref and PubMed web search pages.
- PubMed E-utilities and the arXiv export API are refused by the fetch tool (robots rules). arxiv.org abstract pages often hit rate limits.
- Fetch URLs longer than about 250 characters are rejected. Trim the `select` or `fields` list first.
- The fetch tool answers through a summarizer that will not return long passages word for word. It works for metadata, counts and specific values from a named table, but it cannot deliver a full abstract verbatim. Verbatim abstracts come from connectors, user exports or shell calls (section 6.3).
- Several quick fetches to one host trigger rate limits. Fetch one page per host at a time, alternate hosts, and on a rate-limit error retry that URL once before moving on.
- Pick the route at the start of the session. When a fetch tool declines a site, treat that site as unavailable for this session and switch to a different database, rather than retrying it through the shell, a cache or a mirror.

Never ask the user for API keys. All routes here work without one.

### Connector notes

- **PubMed.** `search_articles` takes PubMed syntax with `date_from`, `date_to` and `datetype` (`pdat` for publication date, `edat` for entry date). `get_article_metadata` takes a batch of PMIDs and returns full abstracts, authors, DOIs and publication types. `convert_article_ids` maps DOIs to PMIDs and PMCIDs. `get_full_text_article` returns PubMed Central full text. Its terms require attributing PubMed and linking each DOI wherever its data is used, so the evidence table keeps the DOI and the report's methods name PubMed as a source.
- **bioRxiv/medRxiv.** No keyword search. `search_preprints` lists preprints by date range and subject category, `get_preprint` returns the full abstract and PDF link for one DOI, and `search_published_preprints` finds journal versions. Keyword searches of preprints go to Europe PMC (`SRC:PPR`).
- **alphaXiv.** arXiv only, not biomedical journals. `discover_papers` ranks papers with `published_after`, `published_before` and a recency option. `get_paper_content` with `fullText=true` returns the paper text, including the abstract and tables.

When the fetch tool returns a summary rather than raw JSON, its prompt should ask for exactly the fields needed (title, year, venue, type, identifiers, counts). Ask for `meta.count` or `total` every time, since it is the main sanity check on a query.

### Filter cheat sheet

| Need | OpenAlex `filter=` | Semantic Scholar | PubMed `term=` | Europe PMC `query=` |
|---|---|---|---|---|
| One year | `publication_year:2023` | `year=2023` | `2023[dp]` | `PUB_YEAR:2023` |
| Year range | `publication_year:2018-2023` | `year=2018-2023` | `2018:2023[dp]` | `PUB_YEAR:[2018 TO 2023]` |
| Exact dates | `from_publication_date:2024-01-01,to_publication_date:2024-06-30` | `publicationDateOrYear=2024-01-01:2024-06-30` | `2024/01/01:2024/06/30[dp]` | `FIRST_PDATE:[2024-01-01 TO 2024-06-30]` |
| Peer-reviewed | `primary_location.source.type:journal\|conference`, then confirm per record | `publicationTypes=JournalArticle,Conference` and drop venue `arXiv.org` | `NOT preprint[pt]` | `SRC:MED` |
| Preprints | `type:preprint` | records with venue `arXiv.org` or other preprint servers | `preprint[pt]` | `SRC:PPR` |
| Reviews | `type:review` | `publicationTypes=Review` or `MetaAnalysis` | `Review[pt]`, `systematic[sb]` | `PUB_TYPE:"review"` |
| Gray literature | `type:report\|dissertation` | not reliable | not covered | `SRC:NBK`, `SRC:ETH` |

For arXiv date ranges use `submittedDate:[YYYYMMDDHHMM TO YYYYMMDDHHMM]` in the arXiv API, or the OpenAlex year filters with the arXiv source.

### 3.1 OpenAlex (all fields, all document types)

```
https://api.openalex.org/works?search=<terms>&filter=<filters>&per-page=25&select=id,doi,title,publication_year,type
```

- **Search terms.** `search=` matches titles, abstracts and full text loosely. Put key phrases in quotes (`%22large%20language%20model%22`). Add `title_and_abstract.search:` inside `filter=` when precision matters, and prefer single words or encoded phrases there.
- **Years.** `publication_year:2023`, `publication_year:2018-2023`, `publication_year:>2019`, or exact dates with `from_publication_date:2024-01-01,to_publication_date:2024-06-30`.
- **Types.** `type:article`, `type:review`, `type:preprint`, `type:report`, `type:dissertation`, `type:book-chapter`, conference papers as `type:conference-paper` where the index assigns it. Combine with `|` (`type:report|dissertation`) and negate with `!` (`type:!paratext`).
- **Source.** arXiv is `locations.source.id:S4306400194`. Restrict by source kind with `primary_location.source.type:journal|conference|repository`.
- **Publisher.** IEEE is `primary_location.source.publisher_lineage:P4310319808`. Look up other publisher IDs with `/publishers?search=<name>`.
- **Other filters.** `is_retracted:false` drops retracted work. `has_abstract:true` helps screening. Check the version of record per record (below) rather than with a version filter, because combining `primary_location.version` with other filters silently dropped the type filter in testing.
- **Sorting.** Relevance is the default with `search=`. Use `sort=cited_by_count:desc` for influential work and `sort=publication_date:desc` for the newest.
- **Snowballing.** `filter=cites:W123` lists papers that cite W123 (forward). `filter=cited_by:W123` lists its references (backward).
- **One record.** `https://api.openalex.org/works/doi:10.xxxx/yyyy` returns `locations` (each with source type, version, `is_published`), `ids` (DOI, PMID, arXiv), `is_retracted` and `best_oa_location` for an open full text.
- **Sanity check.** If `meta.count` comes back in the hundreds of millions, the filter was ignored. Also confirm that the returned records actually carry the requested types and years. If they do not, drop filters one at a time to find the one that failed, and rewrite the URL instead of screening the results. If the top results look off-topic, tighten with quoted phrases or a title-and-abstract filter.

### 3.2 Semantic Scholar (strong for computing, biomedicine, citations)

Bulk search, which works without an API key:

```
https://api.semanticscholar.org/graph/v1/paper/search/bulk?query=<terms>&year=2020-2024&publicationTypes=Review,JournalArticle&fields=title,year,venue,externalIds,publicationTypes
```

- **Query syntax.** `"exact phrase"`, `+` for AND, `|` for OR, `-` to exclude, `*` for prefixes.
- **Years.** `year=2019`, `year=2016-2020`, `year=2010-`, `year=-2015`, or `publicationDateOrYear=2024-01-01:2024-06-30`.
- **Filters.** `publicationTypes=` takes Review, JournalArticle, Conference, MetaAnalysis, ClinicalTrial, CaseReport, Study, Book, BookSection, Dataset, Editorial, LettersAndComments, News. Add `fieldsOfStudy=Medicine` or `Computer Science`, `venue=`, `minCitationCount=`, `openAccessPdf`, and `sort=citationCount:desc` or `sort=publicationDate:desc`.
- **Size and ranking.** Bulk search returns up to 1000 records per call and does not rank by relevance. Sort by citations or date, ask the fetch prompt for the top 25 and the total, and expect some highly cited papers that only mention the terms in passing.
- **One record.** `/graph/v1/paper/DOI:<doi>`, `/paper/arXiv:<id>`, `/paper/PMID:<id>` with `fields=title,venue,year,publicationTypes,citationCount,abstract,tldr`. Add `references.title,references.year` or call `/paper/<id>/citations?fields=title,year,venue` for snowballing.
- **Caution.** `publicationTypes` can say JournalArticle for an arXiv preprint. A venue of `arXiv.org` means preprint, whatever the type says.
- The relevance endpoint (`/paper/search`) often refuses unauthenticated calls. Use bulk search instead of retrying it.

### 3.3 arXiv (preprints in computing, physics, math, quantitative biology)

- **Through OpenAlex.** `filter=locations.source.id:S4306400194,publication_year:2026` with `search=`. OpenAlex also attaches the published conference or journal version when one exists, which settles peer-review status.
- **Through Semantic Scholar.** Records with `externalIds.ArXiv`, venue `arXiv.org` when unpublished.
- **Directly, where reachable.** `http://export.arxiv.org/api/query?search_query=ti:%22deep+research%22+AND+cat:cs.CL+AND+submittedDate:[202401010000+TO+202412312359]&max_results=50&sortBy=submittedDate`. Field prefixes are `ti`, `abs`, `au`, `cat`, `all`. Single records live at `https://arxiv.org/abs/<id>`, and the `journal_ref` field there shows a published version.
- **Connector.** alphaXiv, when connected, gives full-text search and reading.
- Newest work appears on arXiv weeks before it reaches the indexes. For questions about the last few months, check arXiv or the preprint servers directly.

### 3.4 PubMed and Europe PMC (biomedicine, plus preprints and some gray literature)

PubMed web search, with field tags in the term:

```
https://pubmed.ncbi.nlm.nih.gov/?term=sepsis[tiab]+AND+%22machine+learning%22[tiab]+AND+2020:2024[dp]+AND+systematic[sb]&size=50
```

- Tags include `[tiab]` title and abstract, `[mh]` MeSH, `[pt]` publication type (`"Randomized Controlled Trial"[pt]`, `"Meta-Analysis"[pt]`, `Review[pt]`), `[dp]` date range, `[la]` language, `systematic[sb]` for systematic reviews.
- One record is at `https://pubmed.ncbi.nlm.nih.gov/<PMID>/` with abstract and publication types. Use E-utilities (`esearch.fcgi`, `efetch.fcgi`) only from a shell with network access.

Europe PMC REST:

```
https://www.ebi.ac.uk/europepmc/webservices/rest/search?query=<q>&format=json&pageSize=25&resultType=lite
```

- Query syntax includes `PUB_YEAR:[2020 TO 2024]`, `FIRST_PDATE:[2024-01-01 TO 2024-06-30]`, `TITLE:"..."`, `ABSTRACT:"..."`, `PUB_TYPE:"review"`, `LANG:eng`, `OPEN_ACCESS:y`.
- `SRC:` selects the source collection. MED is PubMed, PMC is PubMed Central, PPR is preprints (medRxiv, bioRxiv, Research Square, SSRN and others), NBK is books and reports from the NCBI Bookshelf, ETH is theses, AGR is Agricola. PAT holds patents and is excluded unless the user asks. Combine sources with parentheses, for example `sepsis AND (SRC:NBK OR SRC:ETH) AND PUB_YEAR:[2015 TO 2024]` for gray literature.
- Abstracts come from `resultType=core` with `query=EXT_ID:<PMID>%20AND%20SRC:MED` or `query=DOI:%22<doi>%22`.

### 3.5 Crossref (DOI checks, types, preprint links)

```
https://api.crossref.org/works?query=<terms>&filter=from-pub-date:2020,until-pub-date:2024,type:journal-article&rows=20&select=DOI,title,type,issued,container-title
```

- Types include journal-article, proceedings-article, posted-content (preprints), report, dissertation, book-chapter, monograph.
- `prefix:10.1109` restricts to IEEE DOIs (10.1145 is ACM, 10.1016 Elsevier, 10.1007 Springer). `from-created-date:2026-09-01` finds records registered since a date, which is the quickest way to reach very recent journal papers.
- `https://api.crossref.org/works/<doi>` confirms that a DOI exists and what it points to, and its `relation` field links preprints and published versions. Use Crossref mainly to verify and enrich records found elsewhere, since its free-text search ranks loosely.

### 3.6 Scoped web search (discovery fallback)

Call web search only with an `allowed_domains` list that fits the field. Starting lists:

- Biomedicine: pubmed.ncbi.nlm.nih.gov, pmc.ncbi.nlm.nih.gov, europepmc.org, medrxiv.org, biorxiv.org, nejm.org, thelancet.com, jamanetwork.com, bmj.com, nature.com
- Computing: arxiv.org, aclanthology.org, openreview.net, proceedings.neurips.cc, proceedings.mlr.press, dl.acm.org, ieeexplore.ieee.org
- Publishers, any field: link.springer.com, sciencedirect.com, onlinelibrary.wiley.com, academic.oup.com, tandfonline.com, journals.sagepub.com, journals.plos.org, frontiersin.org, mdpi.com, biomedcentral.com, jmir.org, science.org, cell.com
- Social science and economics: ssrn.com, nber.org, ideas.repec.org
- Gray literature: iris.who.int, stacks.cdc.gov, osti.gov, nap.nationalacademies.org, oatd.org, institutional repositories the user names

These domains also host news, journal home pages, author profiles and marketing pages. Every hit still passes the paper gate in section 5, and a hit that is a paper is then looked up in OpenAlex or Semantic Scholar to get clean metadata.

Google Scholar has no API and blocks automated access, so it is not used.

### 3.7 Subscription databases (Scopus, Web of Science, IEEE Xplore, Embase)

These need institutional access and API keys, so the skill cannot query them itself. Close most of the gap in two ways.

1. **Coverage through open indexes.** Most of their content is also in OpenAlex, Semantic Scholar and Crossref. For engineering and computing topics always run an IEEE pass (the OpenAlex publisher filter or Crossref `prefix:10.1109`) and an ACM pass (`prefix:10.1145`), plus scoped web search on ieeexplore.ieee.org and dl.acm.org.
2. **An export bridge.** Translate the plan's concepts, years and types into ready-to-paste strings for each subscription database the user may have, ask the user to run them and attach the exports (CSV or RIS with abstracts), then merge, deduplicate and log each export as "<database> (user export)". Exports also supply abstracts that the open indexes lack.

Starting syntax, shown for one example topic:

```
Scopus          TITLE-ABS-KEY(("retinal vessel" OR "fundus vessel") AND segmentation AND lightweight)
                AND PUBYEAR > 2019 AND PUBYEAR < 2027 AND DOCTYPE(ar OR cp OR re)
Web of Science  TS=(("retinal vessel" OR "fundus vessel") AND segmentation AND lightweight) AND PY=(2020-2026)
IEEE Xplore     ("All Metadata":"retinal vessel" OR "All Metadata":"fundus vessel")
                AND ("All Metadata":segmentation) AND ("All Metadata":lightweight), years set in the filter panel
Embase          ('retinal vessel':ti,ab OR 'fundus vessel':ti,ab) AND segmentation:ti,ab AND [2020-2026]/py
```

When the user is present and the depth is standard or exhaustive, offer the bridge once, early, together with any clarifying question, so exports arrive before screening. Otherwise put the strings in the report's supplementary material or appendix and offer to merge exports afterwards.

## 4. Search, log and iterate

Work facet by facet.

1. Translate each subquestion into two to four queries per database, from broad to narrow, using the plan's vocabulary.
2. Apply the scope filters inside the query (years, types, sources) instead of filtering by eye afterwards.
3. Log every query in `search_log.csv` with database, route, exact query or URL, filters, date run, total hits, and records screened. This log goes into the report's supplementary material or appendix and makes the search reproducible.
4. Read the first page of results. When precision is poor, quote phrases or restrict to title and abstract. When results are too few, add synonyms or relax one filter, and log the change.
5. Snowball from the five to ten most central papers per facet, backward through references and forward through citations, keeping the same year and type filters. Recent reviews are the best seeds.
6. Stop a facet when new queries return mostly records already seen, or when two reasonable reformulations in two databases find nothing. Record that as an evidence gap instead of searching on. More searches and longer reports do not by themselves give better coverage, so effort should go to the subquestions that are still open.

**Recency sweep.** Indexes lag behind publication by weeks to months. When the year window reaches into the last six months, run a separate sweep over the most recent three months before screening ends. Use Crossref (`from-created-date`), the PubMed connector (`datetype=edat`), Europe PMC (`FIRST_PDATE`), alphaXiv (`published_after` with recency priority) and the bioRxiv/medRxiv connector (date and category). Record the sweep's date range in the search log and the methods, so the report states up to which date the search is complete instead of saying that recent months may be missing.

For broad topics with several independent facets, and when an agent or task tool is available, facets can be searched in parallel by helper agents. Give each helper the scope card, its facet's subquestions, the paper gate, the route notes above and a file path for its ledger rows. Merge and deduplicate their rows before screening.

## 5. Paper gate, deduplication and status labels

### The paper gate

A record enters the evidence ledger only if all of these hold.

1. It has a persistent identifier that came from a tool result in this session (DOI, PMID or PMCID, arXiv ID, OpenAlex or Semantic Scholar ID, or a handle or record URL in an institutional or government repository).
2. It is a research document, such as a journal or conference paper, preprint, review, thesis or dissertation, technical or working report, conference abstract or poster, or book chapter. Web pages, fact sheets, press releases, dashboards, datasets without a paper, and news items in journals do not pass.
3. Title, authors (or an issuing organization for reports), and year are present.
4. It satisfies the year rule from the scope card.
5. It satisfies the status and type filters.

Gray literature passes only as a complete document with a stated author or organization, a date and a stable location. A web page that summarizes a report fails, while the report itself can pass.

Never invent or reconstruct an identifier. A DOI, PMID or arXiv ID in the report must appear in a tool result from this session.

### Deduplication

Match on lowercased DOI first, then arXiv ID, then PMID, then normalized title with first author and year. Merge preprint and published versions into one entry. Cite the published version and note that a preprint exists. If the versions differ in results, say so.

### Status labels

Give every ledger entry exactly one label.

- **Peer-reviewed.** Version of record in a journal or refereed conference proceedings. Signals are an OpenAlex location with `version: publishedVersion` and a journal or conference source, a PubMed journal record, a Crossref `journal-article` or `proceedings-article`, or a known refereed venue.
- **Preprint.** arXiv, medRxiv, bioRxiv, SSRN, Research Square, OSF Preprints and similar, with no published version found. Signals are OpenAlex `type: preprint` or a repository source with `submittedVersion`, Semantic Scholar venue `arXiv.org`, Crossref `posted-content`.
- **Gray.** Reports, theses, working papers, conference abstracts, government or intergovernmental technical documents.
- **Status unclear.** Workshop papers, unrefereed proceedings, or venues whose review process cannot be confirmed. Keep the label visible instead of guessing.

Index metadata cannot prove peer review, so the label records the evidence used. Exclude retracted papers (OpenAlex `is_retracted`, a retraction notice on the record) and mention them only when the retraction itself matters to the question.

## 6. Screen, read and extract

### 6.1 Get an abstract for every record

Never exclude a record only because one index lacks its abstract. Before screening, recover missing abstracts in this order and stop at the first route that works.

1. PubMed connector `get_article_metadata` (convert a DOI first with `convert_article_ids`). Biomedical records only.
2. bioRxiv/medRxiv connector `get_preprint` for those preprints, and alphaXiv for arXiv papers.
3. Europe PMC with `resultType=core`, Semantic Scholar paper lookup with `fields=abstract`, OpenAlex `abstract_inverted_index` (rebuild the word order), and Crossref `/works/<doi>` (its `abstract` field).
4. The publisher's article page through the DOI, or the full text.

If every route fails, screen on title and full text. When no text at all can be reached for a record whose title fits the question, keep it in a "needs manual check" list in the report with its identifier, rather than dropping it.

Screen titles and abstracts against the scope card. Record a one-phrase reason for each exclusion in `screened_out.csv`.

### 6.2 Read full text wherever numbers matter

Abstract-level reading misses values that appear only in tables, such as accuracy per dataset, parameters, FLOPs, inference time or sample characteristics. Read the full text of every included paper that contributes a number to the report, and of the core papers in each facet. Try these routes in order.

1. PubMed Central through the PubMed connector (`get_full_text_article`), or Europe PMC at `https://www.ebi.ac.uk/europepmc/webservices/rest/<PMCID>/fullTextXML`.
2. arXiv through alphaXiv `get_paper_content` with `fullText=true`, or `https://arxiv.org/html/<id>`.
3. The open version listed in OpenAlex `best_oa_location` (`pdf_url` or `landing_page_url`), the Semantic Scholar `openAccessPdf`, or the PDF link from `get_preprint`.
4. The user's own copies. Make a short PDF request list of papers that are still closed, ordered by how much the report depends on them, and ask the user to attach them. If the user says their browser has institutional access, the paper may be read there.

Full texts are long and the fetch tool returns them in pages. Ask for the specific table or section by name, and continue with the offset when the needed part comes later. State full-text coverage as a number in the methods, for example "full text read for 41 of 48 included papers, including all 19 papers in Table 3".

### 6.3 Evidence ledger

Keep the evidence ledger in `evidence.csv` with one row per included paper:

`id, doi, pmid, citation, year, status, doc_type, title, abstract, abstract_source, abstract_status, design_or_method, population_or_data, sample_size, key_findings (with numbers and units as reported), limitations, subquestions_answered, locator (section, table or page), fulltext_source, values_checked, notes`

- **abstract** holds the complete abstract, word for word as the source gives it. Keep structured labels such as OBJECTIVE and METHODS, and turn line breaks into single spaces.
- **abstract_source** names where it came from (PubMed, Europe PMC, bioRxiv, medRxiv, arXiv, Crossref, OpenAlex, Semantic Scholar, user export or full text).
- **abstract_status** takes exactly one of four values. `verbatim` is the abstract word for word. `rebuilt` comes from the OpenAlex inverted index. `summary only` means the cell holds a summary that starts with "[Summary, not verbatim]" and notes give the abstract's URL. `none` means the cell is empty and notes list the routes tried. No other value is allowed, and an empty cell is allowed only with `none`.
- Write the file with a CSV library, quoting every field, in UTF-8 with a byte-order mark so that Excel shows accented characters correctly.

**Store abstracts as they arrive.** Verbatim abstracts come from connectors, user exports or shell calls, because the fetch tool paraphrases long passages. Connector replies live in the conversation, and they reach disk only when a reply is too large to show inline, in which case the tool output names the file it was saved to. A script that reads only those saved files misses every reply that was shown inline. Keep `abstracts.jsonl`, with one line per record (id, doi, pmid, abstract, source, status), and add to it right after each call that returns abstracts.

1. If the output says it was saved to a file, parse that file with a script.
2. Otherwise copy each abstract from the reply into `abstracts.jsonl` in the same step, word for word.
3. For abstracts read inside a full text (alphaXiv, PubMed Central), copy only the abstract paragraph, in the same way.

**Final abstract pass.** Before writing `evidence.csv`, compare the included records with `abstracts.jsonl` and fill every gap in this order.

1. Convert the DOIs of all included records that lack a PMID in one `convert_article_ids` batch. Many engineering, computing and data papers are also in PubMed or PubMed Central.
2. Fetch every PMID still missing with `get_article_metadata`, in batches of about 20.
3. Use `get_preprint` for bioRxiv and medRxiv DOIs (prefix 10.1101), and alphaXiv `get_paper_content` with `fullText=true` for arXiv IDs.
4. Only then fall back to a summary from Europe PMC, Semantic Scholar or the publisher page, marked `summary only`.

In a shell with network access, a script can fetch abstracts from the APIs and write them straight to the file, so the text does not pass through the conversation.

**Check before delivery.** Run a short script on `evidence.csv` that counts rows per `abstract_status`. It must fail when a status is outside the four values or when a cell is empty without `none`, and it should flag `verbatim` cells shorter than about 40 words for a second look. Fix every failure before delivering, and report the counts in the review notes of the chat reply (section 8.5), for example "verbatim abstracts for 58 of 64 papers, summaries for 4, none for 2".

Appraise quality briefly and in proportion to the question. Note study design (and for clinical evidence, where it sits among RCTs, cohorts, case series and so on), risk of bias signals, sample size, external validation, conflicts of interest when stated, and for computing work the benchmarks, baselines and availability of code. Weight conclusions toward stronger designs and say when the evidence is mostly weak.

## 7. Verify before writing the report

Draft the findings from the ledger, never from memory. Then run a separate verification pass.

- **Support.** Every factual sentence in the draft points to at least one ledger entry. Sentences without support are cut, rewritten as a stated gap, or marked as the reviewer's interpretation.
- **Consequential claims.** For numbers, effect sizes, "first" or "best" claims, rankings, and statements that settle a disagreement, reopen the cited record and confirm that the paper says this, in this population and setting. Check that the evidence distinguishes the claim from plausible alternatives (another dataset, another definition, a later correction).
- **Filters.** Recheck that every cited paper meets the year, status and type rules.
- **Requirements.** Walk the frozen requirements list from `plan.md` and confirm the report answers each item or explains why it cannot.
- **Balance.** No single paper should carry most of the report, and contradictory evidence must appear next to the evidence it contradicts.
- **Tables and compiled values.** Check every number in a comparison table or figure against the original paper's full text, and record the paper and locator for each cell (for example "Table 3, DRIVE row"). Mark values that could only be read in an abstract. Leave a value out of the table if it cannot be checked, and mention it in the text instead. State under each table what makes the values comparable or not (dataset, split, metric definition, input size, hardware for speed). Set the ledger column `values_checked` to yes, partial or no.

When an agent tool is available, give this pass to a fresh agent that receives only the draft, the ledger and the scope card, so the work is not grading itself. Otherwise do it as a distinct pass that rereads the ledger and sources, not the draft's own reasoning.

## 8. Write and deliver the report

Whatever the style, synthesize by theme, not paper by paper. Explain why studies disagree when they do (design, population, definitions, period), and give numbers exactly as the papers report them, with units and the comparison they belong to.

### 8.1 Report styles

The scope card's report style decides the structure. Phrases such as "as a review paper" or "academic format" mean the academic review, "short report" or "brief" mean the evidence brief, and "just the table" means the evidence table only.

- **Academic review** (default). A narrative review that a reader could submit with light editing, structured as in section 8.2 and written as in section 8.4.
- **Evidence brief.** A shorter working report, structured as in section 8.3. Lists are allowed, and process facts may appear in its methods.
- **Evidence table only.** `evidence.csv` with a one-page summary of the main findings and the full reference list, without a narrative report.
- **Custom.** The user's own outline, or the author guidelines of a journal the user names (for example "format it for Frontiers in Public Health"). Follow that order and those headings, and keep the rules of section 8.4 for citations, references and process facts.

### 8.2 Academic review structure

- **Title.** Specific and informative. Add "a narrative review" or "a scoping review" only when the methods justify the label.
- **Abstract.** 150 to 250 words, structured as Background, Methods, Results and Conclusions for biomedical topics and as one paragraph otherwise, followed by four to six keywords.

1. **Introduction**
   - 1.1 Context and importance. The problem, key definitions and why it matters for research or practice.
   - 1.2 Scope. What the review includes and excludes, in two or three sentences.
   - 1.3 Aim and central argument. The research questions, then one paragraph that states the main takeaway, debate or gap driving the review.
2. **Methods**, always with subsections.
   - 2.1 Information sources and search strategy. Databases by name (not by tool or connector), the search date, the year rule and the main search concepts. Full strings go to Supplementary S1.
   - 2.2 Eligibility criteria. Topic, status, document types and language.
   - 2.3 Study selection. Records identified, screened and included, with the main reasons for exclusion. At exhaustive depth, add a PRISMA-style flow figure or table.
   - 2.4 Data extraction and verification. What was extracted, full-text coverage as a number, how values were checked, and the marker used for values taken from abstracts only.
   - 2.5 Appraisal of the evidence. The quality signals assessed.
   - At quick depth, Methods may shrink to one paragraph at the end of the Introduction.
3. **Thematic sections**, one per facet, numbered 3.1, 3.2 and so on. Each follows the same arc in prose.
   - It opens with a sentence that links it to the previous theme, then states the core idea or pattern.
   - It compares the supporting studies on methods, data or populations, and key findings. A comparison table sits inside the theme it supports, with a note on comparability under it.
   - It closes with the tensions, contradictions or limitations across these studies, and with how strong the evidence for this theme is.
4. **Synthesis and research gaps**
   - 4.1 Cross-theme connections. How the themes interact and how the field changed over time.
   - 4.2 Unresolved questions and gaps. What the literature misses, overlooks or leaves contested.
   - 4.3 Strength of the evidence. Designs, sample sizes, validation and the share of preprints, across the whole review.
   - 4.4 Limitations of this review. Coverage stated as measured facts (full-text coverage, the recency sweep's end date, databases reached only through open indexes, papers that could not be obtained), each with what would remove it.
5. **Conclusion**
   - 5.1 Summary of findings. The current state of knowledge and the main arguments, in one or two paragraphs.
   - 5.2 Implications and next steps. For future research and for practice, and for the user's own study when the user has described one.

- **References.** One list that holds every work cited in the text or tables, and nothing uncited. Use numbered Vancouver style for biomedical topics and APA author-year otherwise, unless the user names a style. Each entry ends with its DOI, PubMed or arXiv link, and preprints and gray documents carry [Preprint] or [Gray] at the end.
- **Supplementary material.** S1 search strings for every database, including the subscription databases (section 3.7). S2 the search log. S3 the evidence table with abstracts. S4 excluded records with reasons, the manual-check list and the PDF request list.

### 8.3 Evidence brief structure

1. **Title**
2. **Summary.** The answer to the question in a short paragraph, with the strength of the evidence.
3. **Scope and methods.** The scope card, the search date, the databases, the year rule, and the counts of records identified, screened and included.
4. **Findings by facet.** Each facet states its main result first, then develops the dependent subquestions.
5. **Agreements, conflicts and open questions.**
6. **Evidence quality and gaps.**
7. **Limitations.** Coverage stated as measured facts, each with what would remove it.
8. **References.** Every cited work, with a working link and a status tag such as [Peer-reviewed], [Preprint] or [Gray], grouped by status when the user asked for more than one.
9. **Appendix.** The search log, the evidence table, the PDF request and manual-check lists, and the search strings for subscription databases.

### 8.4 Academic style

These rules apply to the academic review and to custom formats. The evidence brief keeps the citation and reference rules and may relax the rest.

- Write the body in paragraphs. Keep bullet lists for the supplementary material, with numbered research questions in 1.3 as the one exception.
- Use one citation style throughout and cite at the sentence that makes the claim. Refer to studies by author and year or by number, never by tool or database.
- Keep the working process out of the paper. Tools, connectors, the ledger, abstract storage and the verification routine belong in the review notes of the chat reply. The Methods describe only what a reader needs to understand and repeat the search.
- Mark values that come from abstracts only with a dagger (†) in text and tables, and explain the marker once in Methods 2.4.
- Define each dataset, metric and acronym at first use.
- Keep quotations rare and short, and paraphrase instead.
- Say plainly when the evidence is thin, mixed, or limited to preprints.
- Follow the user's stated writing preferences. When a scientific writing skill is available (for example writing-sci-skill), load it before drafting and apply it to the prose.

### 8.5 Delivery

Deliver the report in the environment's usual document format (a document artifact where the app offers one, otherwise Markdown, or Word or PDF when the user asks), with `evidence.csv`, `screened_out.csv` and `search_log.csv` alongside it. In the chat reply, give the main finding in two or three sentences, then short review notes with the process facts that stay out of the paper. These are full-text and abstract coverage counts, sources that failed, whether verification was independent, and what the user can supply to close gaps (exports, PDFs). Offer a BibTeX or RIS export of the references when the user is likely to cite them.

## 9. Things this skill never does

- Search the open web without an `allowed_domains` restriction, or cite any source that fails the paper gate, including for background facts. Background comes from reviews and textbooks with identifiers, or it is left out.
- Present a preprint or gray document as peer-reviewed, or hide the status label.
- Cite a paper without having seen at least its abstract in this session.
- Fill a gap with remembered citations, guessed DOIs or numbers recalled from training.
- Drop a requirement from the frozen list without telling the user.
- Exclude a relevant record only because an index lacks its abstract.
- Put a number in a table that was not checked against the paper it comes from.
- Paraphrase an abstract and label it verbatim.
- Leave an abstract cell empty because the abstract was seen earlier in the session but never saved.
- Mention a paper in the report without listing it in the references.