# Web Mining and Applied NLP Project Report

Web Mining and Applied NLP | Project 06 | Abdelhafidh Mahouel | 2026-11

## Opening

Can a simple, inspectable NLP pipeline show what a research paper is about
before anyone reads it?

In this project I adapted the course EVTAL pipeline
(Extract, Validate, Transform, Analyze, Load)
to analyze a manufacturing research paper instead of the original example.
I chose manufacturing because of my interest in
continuous improvement and industrial operations,
and I compared the results with the original example paper.

## Data

- **Custom source:** [Large Language Models for Manufacturing](https://arxiv.org/abs/2410.21418)
  (arXiv 2410.21418, submitted 28 Oct 2024, 24 authors,
  Computer Science > Artificial Intelligence).
- **Comparison source (original example):** [Agents of Chaos](https://arxiv.org/abs/2602.20021)
  (arXiv 2602.20021).

Each source is a public arXiv abstract page.
The pipeline extracts the title, authors, abstract,
subject, submission date, and arXiv ID.

## Techniques Applied

- **Requests** retrieves the HTML page and saves the raw document.
- **BeautifulSoup** validates the page structure and extracts fields
  using tags such as `h1.title`, `div.authors`, and `blockquote.abstract`.
- **Text cleaning:** lowercasing, punctuation removal,
  whitespace normalization, and spaCy stopword removal.
- **spaCy** (`en_core_web_sm`) tokenizes the text and flags stopwords and punctuation.
- **Feature engineering:** word count, token count, unique token count,
  type-token ratio (TTR), and author count.
- **collections.Counter**, **Matplotlib**, and **WordCloud**
  analyze and visualize token frequencies.
- **Pandas** structures the results and saves them to CSV.

## Methods and Settings

- Source URL set in `src/nlp/config.py`: `https://arxiv.org/abs/2410.21418`
- Output files renamed from `case_` to `mahouel_`.
- Top tokens displayed in the bar chart: 20.
- Stopword removal enabled (see the experiment below for the effect of disabling it).

## Verification

The pipeline ran with:

    uv run python -m nlp.pipeline_web_html

It finished with `Pipeline executed successfully!` and created:

- `data/raw/mahouel_raw.html` - original HTML document.
- `data/processed/mahouel_processed.csv` - processed NLP dataset.
- `data/processed/mahouel_top_tokens.png` - token frequency chart.
- `data/processed/mahouel_wordcloud.png` - word cloud.

Validation confirmed the title, authors, abstract, subjects,
and dateline were all found.
The automated tests (`uv run python -m pytest`) passed with 82% coverage.

## Results

| Metric | Manufacturing paper (custom) | Agents of Chaos (example) |
|---|---|---|
| Abstract word count | 186 | 177 |
| Token count (clean) | 125 | 138 |
| Unique tokens | 108 | 118 |
| Type-token ratio | 0.864 | 0.9077 |
| Author count | 24 | 38 |
| Top tokens | manufacturing (6), llms (5), potential (3) | report, agents, system (3 each) |

### Top Tokens

![Top Tokens](images/mahouel_top_tokens.png)

### Word Cloud

![Word Cloud](images/mahouel_wordcloud.png)

## Observations

- "manufacturing" and "llms" clearly dominate the custom abstract,
  so the main topic is visible from the frequency chart alone.
- The custom abstract is longer than the example (186 vs 177 words)
  but has fewer cleaned tokens (125 vs 138),
  because more of its words were stopwords and punctuation.
- Its TTR (0.864) is lower than the example (0.9077),
  meaning it repeats its key terms more often.
- Words such as "processes", "control", "data", and "drive"
  point to process and quality control themes
  that connect to continuous improvement.

## Interpretation and Insights

The manufacturing abstract is more focused than the example.
It repeats a small set of core terms,
while the Agents of Chaos abstract spreads its vocabulary
across more varied ideas such as reporting, agents, and systems.

For a continuous improvement analyst,
this shows that a lightweight pipeline can quickly surface
the main themes of a technical document
and help decide which papers are worth reading in detail.

## Experiment: Disabling Stopword Removal

As a small technical modification on the original example,
I removed `token.is_stop` from the cleaning filter.
Tokens increased from 138 to 188, TTR dropped from 0.9077 to 0.7819,
and the top tokens became "of", "and", and "the".
This confirmed that stopword removal is essential
for meaningful frequency analysis.
Stopword removal was enabled again for the custom analysis.

## Limitations

- Only one abstract was analyzed, so counts are small
  and most tokens appear only once.
- Abstracts summarize a paper; they do not represent the full text.
- Hyphenated terms and acronyms (for example, "LLMs")
  are split or lowercased, which can change their meaning.
- Unigram frequency ignores word order and context.

## Next Steps

- Analyze several manufacturing and continuous improvement abstracts
  and compare them as a corpus.
- Add domain-specific stopwords (for example, "paper") and test their effect.
- Add bigrams to capture phrases like "quality control" and "language models".
- Use spaCy named entity recognition to find tools, companies, and methods.

## Documentation Index

- **Home** - this landing page
- [**Project Instructions**](project-instructions.md)
- [**Glossary**](glossary.md)
- [**NLP Evolution**](nlp-evolution.md)

## Project Links

- [GitHub Repository](https://github.com/AbdelhafidhMahouel/nlp-06-nlp-pipeline)
- [Pipeline](https://github.com/AbdelhafidhMahouel/nlp-06-nlp-pipeline/blob/main/src/nlp/pipeline_web_html.py)
- [Configuration](https://github.com/AbdelhafidhMahouel/nlp-06-nlp-pipeline/blob/main/src/nlp/config.py)
- [Transform Stage](https://github.com/AbdelhafidhMahouel/nlp-06-nlp-pipeline/blob/main/src/nlp/stage03_transform.py)
- [Analyze Stage](https://github.com/AbdelhafidhMahouel/nlp-06-nlp-pipeline/blob/main/src/nlp/stage04_analyze.py)
- [Adapted Example (denisecase/nlp-06-nlp-pipeline)](https://github.com/denisecase/nlp-06-nlp-pipeline)
- [Data Source (arXiv 2410.21418)](https://arxiv.org/abs/2410.21418)

## Project Resources

- [Professional Python Guide](https://denisecase.github.io/pro-analytics-02/)
- [Professional Python Project Explainer](https://pup-pack.github.io/professional-python-project-explainer/)
