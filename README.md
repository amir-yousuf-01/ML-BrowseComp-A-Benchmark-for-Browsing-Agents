BrowseComp Analysis Project is a Python-based Jupyter notebook workflow for analyzing benchmark-style problems across domains (e.g., Art, Sports), extracting metadata, and producing concise, structured answers. It is designed to help beginners and intermediate practitioners work with encoded or obfuscated benchmark data safely while enforcing safeguards that prevent leakage of sensitive or canary content.

Key Features
Structured problem parsing: Loads and processes tabular problem datasets with fields like problem, answer, topic, and length.

Safety-first handling: Detects and avoids revealing benchmark or canary data in plain text; focuses on metadata-driven summaries.

Task-oriented evaluation: Supports per-topic analysis (e.g., Art, Sports) and length-aware scoring/aggregation.

Reproducible notebook workflow: Clear, stepwise cells for data loading, validation, processing, and reporting.

Extensible design: Easy to plug in new topics, new encodings, or custom scoring logic.

What the Project Does
Ingests a dataset of problems and answers where content may be encoded or compressed to prevent plain-text leakage.

Validates the presence of columns such as:

problem

answer

problem_topic

canary

problem_length

Performs topic-wise filtering and descriptive statistics (counts, lengths, distribution).

Generates safe summaries and high-level insights without decoding or exposing protected text.

Provides hooks to compute metrics (e.g., average problem length per topic) and to export reports.

Intended Use Cases
Building safe evaluation pipelines for question–answer or reasoning benchmarks.

Performing exploratory analysis of benchmark structure (topics, lengths, coverage) without accessing raw contents.

Preparing dashboards or reports that track dataset composition and changes over time.

Repository Structure (suggested)
notebooks/

BrowseComp-Analysis-Project.ipynb — main analysis notebook

data/

input/ — source CSV/Parquet files (not committed)

output/ — generated summaries and reports

src/

data_io.py — loaders and validators

analysis.py — topic-wise stats and metrics

reporting.py — safe summarization/export utilities

README.md — project overview and setup

requirements.txt — Python dependencies

Getting Started
Clone the repo and open the notebook:

Use Jupyter or VS Code with the Python extension.

Create and activate a virtual environment.

Install dependencies:

pip install -r requirements.txt

Place input data in data/input/ with required columns.

Run the notebook cells from top to bottom to:

Validate data schema

Explore topic distributions

Generate safe summaries and metrics

Export results to data/output/

Data Requirements
Tabular file (CSV/Parquet) with columns:

problem (encoded/obfuscated)

answer (encoded/obfuscated)

problem_topic (e.g., Art, Sports)

canary (flag or marker text to prevent leakage)

problem_length (integer)

Do not commit raw benchmark data to the repository.

Safety and Compliance
The notebook is designed to avoid revealing “BENCHMARK DATA SHOULD NEVER APPEAR AS PLAIN TEXT” content.

All analysis is performed on metadata or encoded content; decoding steps are intentionally omitted.

Users should review outputs before publication to ensure no sensitive content is exposed.

Customization
Add new topics: extend filters and grouping keys.

Add metrics: implement functions for topic-level statistics in src/analysis.py.

Reporting: customize export formats (CSV/JSON) and summaries in src/reporting.py.

Example Outputs
Topic coverage table (counts per topic).

Length distribution per topic (min/mean/max).

Safe summary files describing dataset composition without revealing raw items.
