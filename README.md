# Scientific Article Classifier

Classifies scientific articles by semantic similarity against user-defined criteria, using sentence embeddings from a pre-trained model.

## How it works

1. Loads articles from an `.xlsx` file (expects columns: `Document Title`, `Abstract`, `Author Keywords`, `IEEE Terms`)
2. Loads categories and criteria from `criteria.json`
3. Encodes articles and criteria anchors using [SPECTER](https://huggingface.co/sentence-transformers/allenai-specter), a transformer model trained on scientific papers
4. Computes cosine similarity between each article and each criterion anchor
5. Scales similarities to a 0–1 score and aggregates per category
6. Exports results to `classified_articles.xlsx` with per-criterion scores and conditional formatting

## Setup

```bash
pip install -r requirements.txt
```

Then open `classifier.ipynb` in Jupyter.

## Criteria configuration

Copy the example file and fill in your own categories and criteria:

```bash
cp criteria.example.json criteria.json
```

`criteria.json` is gitignored — your research criteria stay local.

### Format

```json
{
  "Category Name": [
    {
      "id": "CAT_1",
      "name": "Criterion Name",
      "anchor": "keyword1 keyword2 related terms and phrases for semantic matching"
    }
  ]
}
```

The `anchor` is a free-text string of keywords and phrases that describe the criterion. The richer and more specific it is, the better the similarity scores.

## Input file

Place your `.xlsx` file in the project folder and set `XLSX_FILE` in the config cell. The file must have a sheet named `Filtered by Abstract`.

## Output

- `classified_articles.xlsx` — two sheets:
  - **Results**: category scores, global score, primary category, and multi-label categories per article
  - **Criteria**: individual per-criterion scores (0–1) for every article
