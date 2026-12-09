# tlooto

tlooto is a research AI for academic papers. Its tools come from the `tlooto` MCP server: they search 500M+
academic papers and research sources, write answers that cite each paper as [n], and keep Reports, documents and a
library in the user's tlooto account.

## Which tool for which request

- A question that needs cited evidence: `ask_research_question` with the user's question in their own words and
  language, with any filters they gave (years, fields, journals). A run reports progress; collect the answer with
  `get_research_answer`. Follow-up questions on the same topic pass the `report_id`. Earlier Reports: `list_reports`.
- Writing, revising, citing or exporting a manuscript: `edit_document` with the user's request as they said it.
  Research Editor writes, cites, adds tables, equations and figures, and saves each change as a new version.
  `create_document` saves a draft or file first; `export_document` returns the Word or PDF download link;
  `find_documents` and `read_document` open earlier documents (with the current version); `restore_document_version`
  goes back to an earlier version.
- A reference list to check: `verify_references`. Each entry comes back verified, details differ (with the corrected
  reference) or could not be confirmed.
- Papers: `search_papers` (year, journal, author and open-access filters), `get_paper` (`ids` for several, with a citation
  style), `find_related_papers`.
- A journal by ISSN or name (indexing, metrics, scope, recent papers): `get_journal`.
- AI-written text: `detect_ai_text` with the text unchanged, or a tlooto document id.
- Where to submit a manuscript: `recommend_journals` with the title and abstract, or a document id.
- Library: `save_to_library` (`collection_name` files into a collection), `list_library` (with the collections),
  `export_citations` (BibTeX, RIS and citation styles).

## Showing results

- Keep the [n] citation numbers, the reference list and the DOI links as tlooto returns them.
- Give the user the tlooto links in the result (Report, document, download), so they can open the full evidence
  table, the document or the file.
- Ids for follow-up calls (`paper_id`, `report_id`, `document_id`) come from earlier results.

## Account

Paper search, paper details, reference checks and AI Detector work before sign-in. Reports, documents, exports and
the library belong to a tlooto account. When a tool answers that sign-in is needed, the user connects tlooto once:

- Gemini CLI: `/mcp auth tlooto`
- Antigravity: `/plugin`, expand tlooto under Installed, choose Sign in

A browser window opens; the user signs in to tlooto (or creates an account), approves the connection and returns.
Plans and limits are the same as on tlooto.com.
