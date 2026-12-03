# Mitralex MCP tools

Tools as of 2026-12-03. New tools are added as Mitralex adds data: an MCP client always receives the current list from the server.

All tools read data and do not change it, with one exception: `mitralex_get_counterparty` with `refresh=true` updates a company card from the state register and can cost credits. The assistant names the price and refreshes only after the user agrees.

Results include a Mitralex link (`mitralex_url`) to the exact article, paragraph or document they rely on (opens in the Mitralex app, sign-in required), plus official details such as act number, case number, court and date. Dates use the format `YYYY-MM-DD`.

Recommended order of use: find a document or decision with a search tool, then read it with the matching `get` or `lookup` tool.

## Legislation

A paragraph of an act that ends with an `[[attachment: ID]]` marker refers to an attached file (a form, table, list or treaty text). Read it with `mitralex_get_legislation_attachment`.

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

### `mitralex_get_legislation_attachment`

Reads and searches files attached to Ukrainian legal acts: annexes (forms, tables, lists, sanctions lists) and texts of international treaties (translations and originals). One mode per call: read the file in text pages of 50,000 characters, or search for an exact phrase and get the page numbers of the first 20 matches.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `attachment_id` | string | yes | ID from the `[[attachment: ID]]` marker in the text of the act. |
| `page` | integer | no | Text page to read, default 1. Not together with `query`. |
| `query` | string | no | Exact phrase to find, up to 500 characters: best one or two words or an identifier such as a surname or a registration code. Not together with `page`. |

The tool returns no `mitralex_url`: link to the paragraph of the act that holds the marker.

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

## Companies and sole proprietors

### `mitralex_search_counterparties`

Search the Unified State Register (ЄДР) for a company, a sole proprietor (FOP) or a person. Results come in blocks: the companies and FOPs themselves, and companies where the name or code was found in a role (founder, beneficial owner, manager and others). The search is free. Search by name runs in the data stored in Mitralex; search by code runs in the register.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `subject_type` | enum | yes for a new search | `legal_entity` (companies) or `natural_person` (FOPs and a person's roles in companies). |
| `query` | string | one of | Company name, a person's full name or surname. Text only, no codes. |
| `code` | string | one of | Registration code: 8-digit ЄДРПОУ for `legal_entity`, 10-digit РНОКПП for `natural_person`. Not together with filters. |
| `region_codes` | integer[] | no | Region codes 1-27, with `query` only. |
| `states` | enum[] | no | Registration status as in the register, e.g. `зареєстровано`, `припинено`, `в стані припинення`. With `query` only. |
| `registration_date_from`, `registration_date_to` | date | no | Registration date range, with `query` only. |
| `limit` | integer | no | Rows per block, 1-20, default 10. |
| `cursor` | string | no | `next_cursor` of a block from the previous response. |

Rows are candidates: the same name does not prove it is the same person. Each row shows whether Mitralex has a stored card, when it was last updated from the register and what a refresh would cost.

### `mitralex_get_counterparty`

Card of one company or FOP: names, status, address, managers, founders, beneficial owners and other sections, each with the date of its data. Without `refresh` the call is free and returns the card stored in Mitralex. With `refresh=true` the card is updated from the register and can cost credits: the assistant names the price first and refreshes only after the user agrees.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `subject` | object | yes | `{type, record_id}` from a search result, passed unchanged. `record_id` is the register record number, not ЄДРПОУ or РНОКПП. |
| `refresh` | boolean | no | `true`: update the card from the register. Default `false`. |
| `confirmed_price_credits` | integer | no | The price in credits the user has just agreed to. Starts a paid refresh. |
| `delivery_receipt` | string | no | Receipt from a paid card, sent back to confirm delivery. |

The card contains no bankruptcy case details and no personal tax numbers.

## Construction standards

### `mitralex_search_standards`

Finds Ukrainian building codes and standards: ДБН, ДСТУ, ДСТУ-Н and СНиП. Search by code or title, or by words in the text, also across all chapters of one known document. Results include the matching chapter and fragments with paragraph anchors.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | yes for a new search | Code or title (with `search_in: title`) or 2-5 words from the text (with `search_in: text`). |
| `search_in` | enum | no | `title` or `text`. |
| `search_mode` | enum | no | `all` (default) or `any`. |
| `doc_id` | string | no | Search within one document. |
| `doc_type` | enum[] | no | `dbn`, `dstu`, `dstu_n`, `snip`. |
| `doc_status` | enum[] | no | `in_force`, `expired`, `not_yet_in_force`, `partially_repealed`. |
| `limit` | integer | no | 1-20, default 10. |
| `cursor` | string | no | `next_cursor` from the previous response. |

### `mitralex_get_standard`

Card, table of contents and text of one standard: chosen chapters or paragraphs by anchors, or the full text up to 150,000 characters. Images are returned by the ID from an `[[image:ID]]` marker in the text.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `doc_id` | string | yes | Document ID from a search result. |
| `anchor_ranges` | string[] | no | Up to 10 paragraph ranges: `o374..o564`, `o374..`, `..o564`. The end anchor is not included. |
| `full_text` | boolean | no | `true`: full text up to 150,000 characters. |
| `image_id` | string | no | UUID from an `[[image:ID]]` marker of this document. |
