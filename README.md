# tlooto for Gemini CLI and Antigravity

tlooto is a research AI built for one purpose: your research paper. This extension connects Gemini CLI and
Antigravity to tlooto, so you can search academic papers, review literature, manage citations and develop your
manuscript from the terminal. Trusted by 2M+ monthly active users and 100+ universities and research institutions.

- **Research AI.** Ask a research question and tlooto searches 500M+ academic papers and research sources, analyzes
  the literature and writes an evidence-based answer that cites each paper as [n], with DOI links. Every answer is
  saved as a Report in your tlooto account, with its evidence table and the papers it screened.
- **Research Editor.** Save a draft, or a Word or PDF file, as a tlooto document. Research Editor finds evidence for
  each claim and cites it, writes tables and equations, draws figures and keeps every version. Export the manuscript
  as Word or PDF in academic paper layout with a formatted bibliography.
- **Evidence & Citations.** Paste a reference list and tlooto checks each entry against its index by DOI and title:
  verified, details differ (with the corrected reference) or could not be confirmed. Get citations in APA, MLA,
  Chicago, Harvard, Vancouver and more, and keep papers in a library with collections and BibTeX / RIS export.
- **AI Detector.** Paste a passage or name a tlooto document: a verdict, its AI probability and the passages that
  need attention, in 9 languages.
- **AI Journal Finder.** From a title and abstract, the journals that fit, with their indexing, metrics and the
  closest published papers.

## Install

Gemini CLI:

```bash
gemini extensions install https://github.com/CODECRAIN-LLC/tlooto-gemini
```

Antigravity CLI:

```bash
agy plugin install https://github.com/CODECRAIN-LLC/tlooto-gemini
```

The extension adds the tlooto MCP server (`https://tlooto.com/mcp`, Streamable HTTP) and a short context file that
tells the agent which tlooto tool fits each request.

## Connect your tlooto account

Paper search, paper details, reference checks and AI Detector work right away. Reports, documents, exports and your
library belong to your tlooto account:

- Gemini CLI: run `/mcp auth tlooto`. A browser window opens; sign in to tlooto (or create an account), approve the
  connection and return to the terminal.
- Antigravity: open `/plugin`, expand tlooto under Installed and choose Sign in.

Plans and limits are the same as on [tlooto.com](https://tlooto.com/pricing?utm_source=gemini_extension&utm_medium=listing&utm_campaign=mcp_launch).
To end access, open tlooto → Settings → Connected AI apps → Disconnect.

## Try it

```text
Answer with cited papers: does remote work reduce employee turnover?
Save this draft to tlooto, add citations for every claim in the introduction, then give me the Word file.
Check this reference list against tlooto and fix what's wrong.
Find the most-cited papers since 2020 on large language models in education and save the top five to my library.
Which journals fit this title and abstract?
```

## Gemini app

In the Gemini web app, add tlooto as a custom app: Settings → Connected Apps → Add a custom app → enter
`https://tlooto.com/mcp`, then sign in to tlooto when asked.

## Links

- Guide: https://tlooto.com/connect/guide?utm_source=gemini_extension&utm_medium=listing&utm_campaign=mcp_launch
- Privacy policy: https://tlooto.com/privacy-policy/en-US
- Terms of use: https://tlooto.com/terms-of-use/en-US
- Support: contact@tlooto.com

## License

MIT
