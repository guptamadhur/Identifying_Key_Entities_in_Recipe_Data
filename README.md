# Identifying Key Entities in Recipe Data

A recipe ingredient named entity recognition (NER) project using a Conditional Random Field (CRF) to identify **ingredients**, **quantities**, and **units** in ingredient text.

## Project files

- [`Identifying_Key_Entities_in_Recipe_Data_Madhur_Gupta.ipynb`](Identifying_Key_Entities_in_Recipe_Data_Madhur_Gupta.ipynb) — data preparation, exploratory analysis, feature extraction, CRF training, validation, and error analysis.
- [`ingredient_and_quantity.json`](ingredient_and_quantity.json) — recipe input strings paired with token-level labels.
- [`Identifying_Key_Entities_in_Recipe_Data_Report.pdf`](Identifying_Key_Entities_in_Recipe_Data_Report.pdf) — report with visualizations, model results, insights, and recommendations.

## Method

The notebook checks token/label alignment, explores the labeled data, creates a 70/30 train-validation split, builds token features with spaCy, and trains a linear-chain CRF. Features include token text and lemma, grammatical properties, quantity and unit cues, and neighboring-token context.

## Results

The saved notebook evaluation reports **98.2% validation token accuracy** and **0.971 macro F1** across the three labels. Unit recall is the main improvement area at **0.916**; the most frequent validation error is a true unit predicted as an ingredient.

The PDF report uses the notebook's saved classification report and confusion matrix. These outputs differ from statements in the notebook's closing prose, so the report calls out the discrepancy.

## Running the notebook

Open the notebook in Google Colab or Jupyter. The notebook includes a cell that installs `sklearn-crfsuite==0.5.0` and loads spaCy's `en_core_web_sm` model. Other imports include pandas, NumPy, scikit-learn, Matplotlib, Seaborn, spaCy, and joblib.

The notebook's current data-loading cell expects the JSON file in this Google Drive folder:

```text
MyDrive/Colab Notebooks/Identifying_Key_Entities_in_Recipe_Data/ingredient_and_quantity.json
```

If running outside that location, update the notebook's `file_path` to point to the included JSON file.
