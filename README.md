# Advanced Machine Learning Cheatsheets

Readable revision notes for **classical machine learning, deep learning, generative AI systems and AI agents**, plus **Python and SQL coding primers**.

**518 concepts · 36 diagrams · 4 parts · 33 worked coding examples**

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Read online](https://img.shields.io/badge/read-online-006c67.svg)](https://rishabhjain9196.github.io/advance-machine-learning-cheat-sheets/)

**Read online:** <https://rishabhjain9196.github.io/advance-machine-learning-cheat-sheets/>

<p align="center"><img src="assets/concept-card.png" alt="A concept card: definition, key points, a compact diagram, an example and a common trap" width="720"></p>

## Why these notes

Most cheatsheets are either too terse to learn from or too long to revise from. Each concept here is written so that someone new to the topic can understand it, and someone revising can scan it quickly:

| Part of a card | What it gives you |
|---|---|
| **Definition** | One or two plain sentences. |
| **Key points** | 3–4 full sentences: what it is, how it works, when to use it, and how it differs from its nearest neighbour. |
| **Numbers** | The formula with every symbol explained, then a small calculation worked step by step. |
| **Example** | A concrete, everyday scenario. |
| **Common trap** | The misunderstanding people most often have, and what is actually true. |
| **Diagram** | A compact figure inside the cards that need one: margins, attention, U-Net, RAG pipelines, agent loops and more. |

Every part also has comparison tables, a quick self-check per module, and a **two-page summary** that lists every topic in one line and links back to its full card.

## What's inside

| Part | Topics | Concepts | Read |
|---|---|---:|---|
| **1 · Advanced Machine Learning** | SVM and Naive Bayes · model selection and explainability · time series · recommendation systems | 124 | [Cheatsheet](https://rishabhjain9196.github.io/advance-machine-learning-cheat-sheets/01-advanced-machine-learning/cheatsheet.html) · [2-page summary](https://rishabhjain9196.github.io/advance-machine-learning-cheat-sheets/01-advanced-machine-learning/two-page-summary.html) · [PDF](01-advanced-machine-learning/two-page-summary.pdf) |
| **2 · Deep Learning for Generative AI** | Computer vision and CNNs · transformers · VAEs, GANs, diffusion and CLIP · responsible GenAI | 125 | [Cheatsheet](https://rishabhjain9196.github.io/advance-machine-learning-cheat-sheets/02-deep-learning-for-generative-ai/cheatsheet.html) · [2-page summary](https://rishabhjain9196.github.io/advance-machine-learning-cheat-sheets/02-deep-learning-for-generative-ai/two-page-summary.html) · [PDF](02-deep-learning-for-generative-ai/two-page-summary.pdf) |
| **3 · Designing GenAI Systems** | Prompting and system design · tool calling and LangChain · fine-tuning, LoRA and preference alignment · RAG architectures | 149 | [Cheatsheet](https://rishabhjain9196.github.io/advance-machine-learning-cheat-sheets/03-designing-genai-systems/cheatsheet.html) · [2-page summary](https://rishabhjain9196.github.io/advance-machine-learning-cheat-sheets/03-designing-genai-systems/two-page-summary.html) · [PDF](03-designing-genai-systems/two-page-summary.pdf) |
| **4 · Agentic AI Systems** | The agent loop and planning · state, memory and retrieval · workflows and multi-agent systems · evaluation and production safety | 120 | [Cheatsheet](https://rishabhjain9196.github.io/advance-machine-learning-cheat-sheets/04-agentic-ai-systems/cheatsheet.html) · [2-page summary](https://rishabhjain9196.github.io/advance-machine-learning-cheat-sheets/04-agentic-ai-systems/two-page-summary.html) · [PDF](04-agentic-ai-systems/two-page-summary.pdf) |

### Coding primers

| Primer | Covers | Read |
|---|---|---|
| **Python** | Slicing, loops and index ranges, palindromes, cleaning corrupted records, grouped aggregation, multi-key sorting, one winner per group | [Python primer](https://rishabhjain9196.github.io/advance-machine-learning-cheat-sheets/coding/python.html) |
| **SQL** | SELECT with WHERE, NULL handling, ORDER BY and LIMIT, GROUP BY and HAVING, CASE, joins, window functions | [SQL primer](https://rishabhjain9196.github.io/advance-machine-learning-cheat-sheets/coding/sql.html) |

Every Python example was run with its sample and edge-case inputs, and every SQL query was run against the included SQLite dataset, to check that the printed output and result tables are exactly right. Practice-task solutions stay hidden until you reveal them.

<p align="center"><img src="assets/two-page-summary.png" alt="A two-page summary: every topic of a part on one line, linked to its card" width="720"></p>

## Suggested study path

1. Read the parts in order. Part 1's ideas about validation, metrics and bias–variance are reused everywhere, and Part 2 explains the models that Parts 3 and 4 build on.
2. For each part, skim the **two-page summary** first to see the whole map.
3. Read the **Basics**, then each module. Work the **Numbers** on paper, and read the **Common trap** last.
4. Answer each module's **Quick check** before opening the answers, then re-read the cards for anything you missed.
5. Finish by re-reading the two-page summary. If you cannot explain a line in your own words, click it.

## Repository structure

```text
advance-machine-learning-cheat-sheets/
├── index.html                              Home page: study path and links to every part
├── 01-advanced-machine-learning/
│   ├── cheatsheet.html                     Full cheatsheet with diagrams and self-checks
│   ├── two-page-summary.html               Every topic in one line, linked to its card
│   └── two-page-summary.pdf                The same summary, print-ready on two A4 pages
├── 02-deep-learning-for-generative-ai/     Same three files
├── 03-designing-genai-systems/             Same three files
├── 04-agentic-ai-systems/                  Same three files
├── coding/
│   ├── python.html                         Python primer with traced, verified examples
│   └── sql.html                            SQL primer with a reusable practice dataset
├── assets/                                 README preview images
└── LICENSE                                 CC BY 4.0
```

## Using the pages

- **Online:** open the [GitHub Pages site](https://rishabhjain9196.github.io/advance-machine-learning-cheat-sheets/).
- **Offline:** clone or download the repository and open `index.html` in any browser. Every page is self-contained, with no external fonts, images or network requests.
- **Reading options:** every page has search, dark mode, compact text and a two-column layout for wide screens.
- **Printing:** use the page's *Print / PDF* button. Hidden answers open automatically when you print. The two-page summaries are sized to fit on two A4 pages; ready-made PDFs are in each part's folder.

## Corrections

Spotted a mistake or an unclear explanation? Please [open an issue](https://github.com/rishabhjain9196/advance-machine-learning-cheat-sheets/issues) with the part, the concept name and what should change.

## License

The text, diagrams and examples are licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE). You may share and adapt them, including commercially, as long as you give appropriate credit and link to the license.

© 2026 Rishabh Jain
