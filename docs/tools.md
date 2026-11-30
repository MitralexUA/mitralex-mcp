# Mitralex MCP tools

All 12 tools are read-only. Every result includes a Mitralex link (`mitralex_url`) to the exact article, paragraph or document it relies on (opens in the Mitralex app, sign-in required), plus official details such as act number, case number, court and date. Dates use the format `YYYY-MM-DD`.

Recommended order of use: find a document or decision with a search tool, then read it with the matching `get` or `lookup` tool.

## Legislation

### `mitralex_search_legislation`

Semantic search across Ukrainian legislation when the act or the article is not known yet. Returns relevant fragments of norms, not guaranteed full articles.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | yes | Search query in Ukrainian legal language: the act's title plus 2-5 key terms, or 2-5 legal terms if the act is unknown. |
| `nreg` | string[] | no | Limit the search to 1-20 acts by their identifiers, e.g. `["2755-17"]` for the Tax Code. |

### `mitralex_search_legislation_by_title`

Finds a legal act by its title or part of it. Returns the canonical title, status and the act identifier `nreg` needed by other tools.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | yes | Title or key part of the title, e.g. `Закон про оренду землі`. |
| `doc_type` | string | no | Exact document type in Ukrainian, e.g. `Кодекс України`, `Закон`. |
| `publisher` | string | no | Exact issuing body in Ukrainian, e.g. `Верховна Рада України`. |
| `doc_status` | enum | no | `in_force`, `expired`, `not_yet_in_force`, `partially_in_force`, `suspended` and other statuses. |
| `doc_date_from`, `doc_date_to` | date | no | Adoption date range of the act. |

### `mitralex_lookup_legislation`

Exact text of one article or clause of a legal act, in the current version or as in force on a given date.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `unit_number` | string | yes | Article or clause number without the word "article", e.g. `625`, `16-1`, `14.1.55`. |
| `unit_kind` | enum | yes | `article` or `non_article` (clause). |
| `nreg` | string | one of | Act identifier, e.g. `2755-17`. Preferred. |
| `document_title` | string | one of | Full official title, if `nreg` is unknown. |
| `section_path` | string | no | Location of a clause, e.g. `Підрозділ 10. Інші перехідні положення`. Recommended for clauses. |
| `edition_date` | date | no | Return the version in force on this date. Without it, the current version. |

### `mitralex_get_legislation_table_of_contents`

Structure of a legal act (sections, chapters, articles, annexes) with anchors, current or on a given date. Headings only, no text.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `nreg` | string | yes | Act identifier. |
| `edition_date` | date | no | Structure of the version in force on this date. |

### `mitralex_get_legislation_document`

Text of sections, chapters, annexes, transitional provisions or a whole act, current or on a given date.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `nreg` | string | yes | Act identifier. |
| `anchor_ranges` | string[] | no | Up to 10 ranges of anchors from the table of contents: `n85..n125`, `n269..`, `..n10`. Without it, the whole act within the size limit. |
| `edition_date` | date | no | Text of the version in force on this date. |

## Court decisions

### `mitralex_search_court_registry`

Search the Unified State Register of Court Decisions by details, not by text. All Ukrainian courts and decision forms since 2006. By case number it returns a case card: parties, subject, nearest hearing and decisions of all instances.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `case_number` | string | no | Case number as written, e.g. `760/8806/17`. |
| `court_codes` | integer[] | no | Up to 10 court codes from `mitralex_lookup_courts_and_judges`. |
| `judge_ids` | integer[] | no | Up to 10 judge IDs from `mitralex_lookup_courts_and_judges`. |
| `region_codes` | integer[] | no | Region codes 1-27. |
| `instances` | enum[] | no | `first`, `appeal`, `cassation`. |
| `judgment_forms` | enum[] | no | `vyrok`, `postanova`, `rishennia`, `sudovyi_nakaz`, `ukhvala`, `okrema_ukhvala`, `dodatkove_rishennia`, `okrema_dumka`. |
| `justice_kind` | enum | no | `civil`, `criminal`, `commercial`, `administrative`, `administrative_offense`. |
| `date_from`, `date_to` | date | no | Decision date range. |
| `limit` | integer | no | 1-100, default 100. |

### `mitralex_search_all_courts_fulltext`

Full-text search in decisions of all Ukrainian courts since 2018 by words and exact phrases. Returns details and matching fragments with paragraph anchors.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | yes for a new search | 2-5 words or an exact phrase in quotes; a minus excludes a word, e.g. `"віндикаційний позов" добросовісний набувач -прокурор`. |
| `search_mode` | enum | no | `all` (default), `all_but_one`, `any`. |
| `court_codes`, `judge_ids`, `region_codes`, `instances`, `judgment_forms`, `justice_kind`, `date_from`, `date_to` | | no | Filters as in `mitralex_search_court_registry`. |
| `limit` | integer | no | 1-20, default 10. |
| `cursor` | string | no | `next_cursor` from the previous response to get more results. |

### `mitralex_get_court_decision`

Text of any court decision by its ID, with paragraph anchors `[[oN]]` for precise links. Long decisions can be read in parts.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `decision_id` | integer | yes | Decision ID from a search result. Not the case number. |
| `from_anchor`, `to_anchor` | string | no | Paragraph range, e.g. `o120` to `o150`. |

### `mitralex_lookup_courts_and_judges`

Directory of Ukrainian courts and judges. Returns court codes and judge IDs for search filters. Does not search decisions.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `entity` | enum | yes | `court` or `judge`. |
| `name` | string | no | Part of a court name or the beginning of a judge's surname, at least 3 characters. |
| `region_code` | integer | no | Region code 1-27. |
| `court_code` | integer | no | For `judge`: list judges of this court. |
| `instance` | enum | no | `first`, `appeal`, `cassation`. |

## Supreme Court

### `mitralex_search_supreme_court_decisions`

Supreme Court rulings since 2018 by legal issue, norm or facts. Results include the legal position, its status (current, clarified, departed from), a case summary and a relevant fragment.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | yes for a new search | Legal issue in Ukrainian legal terms, 3-6 terms. |
| `search_mode` | enum | no | `all` (default) or `any`. |
| `case_number` | string | no | Exact case number filter. |
| `grand_chamber` | boolean | no | `true`: Grand Chamber rulings only. |
| `legal_position_presence` | boolean | no | `true`: only results with a legal position extracted by Mitralex. |
| `justice_kind` | enum | no | `civil`, `criminal`, `commercial`, `administrative`. |
| `date_from`, `date_to` | date | no | Ruling date range. |
| `limit` | integer | no | 1-50, default 10. |
| `cursor` | string | no | `next_cursor` from the previous response. |

### `mitralex_get_supreme_court_decision`

Full text of a Supreme Court ruling with official metadata.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `decision_id` | integer | one of | ID from `mitralex_search_supreme_court_decisions`. |
| `case_number` + `adjudication_date` | string + date | one of | Exact case number and ruling date. |

## Tax guidance

### `mitralex_search_tax`

Official State Tax Service guidance: answers of the ZIR knowledge base and individual tax consultations (IPK), with status and full text.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | yes | Tax query in Ukrainian, 3-4 key terms, e.g. `ФОП єдиний податок військовий збір`. |
| `source` | enum | no | `all` (default), `zir`, `ipk`. |
| `search_mode` | enum | no | `all` (default) or `any`. |
| `date_from`, `date_to` | date | no | Date of the consultation or answer. |
| `limit` | integer | no | 1-20, default 5. |

A "current" status means the State Tax Service has not marked the answer as outdated or the consultation has not been annulled in court. It is not a guarantee that the conclusion applies to your facts.
