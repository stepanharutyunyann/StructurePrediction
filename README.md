# Protein Secondary Structure Prediction

This project predicts a three-state DSSP label for each residue in a protein sequence. The notebook prepares the data, estimates amino acid pair probabilities, tunes a Histogram Gradient Boosting model, and saves a predictor that can be loaded for future sequences.

| Label | Meaning |
|---|---|
| `H` | Helix |
| `E` | Beta strand |
| `C` | Coil or other |

## How it works

1. Split proteins by PDB entry so that chains from the same entry stay together. Divide the training entries into separate subsets for estimating pair probabilities and fitting the classifier.
2. Build a sliding window around each residue. Each window position supplies a categorical amino acid identity. Each neighbor also supplies three smoothed estimates for the center label, based on its amino acid pair and signed sequence offset.
3. Compare 11-, 21-, and 31-residue windows and tune L2 regularization, tree complexity, learning rate, class weights, and boosting iterations. The classifier trains with multiclass log loss. The search ranks configurations by validation accuracy, with macro F1 as a tie-breaker.
4. Evaluate the selected model on held-out PDB entries and save the fitted model with the feature settings and pair tables.

The pair features were inspired by the idea of representing relationships between residues in [AlphaFold 3](https://www.nature.com/articles/s41586-024-07487-w). Here the features are empirical statistics for pairs within a sequence window. The output is a per-residue label string.

## Usage guide

### 1. Install dependencies

The notebook was tested with scikit-learn 1.8.0. Python 3.11 or newer is recommended.

```bash
python -m pip install jupyter numpy pandas scikit-learn==1.8.0 joblib threadpoolctl
jupyter notebook protein_secondary_structure.ipynb
```

### 2. Prepare the data

Place your data beside the notebook or edit `DATA_PATH` and `RAW_SEQUENCE_PATH` in the setup cell.

| Column | Expected value |
|---|---|
| `chain_id` | Protein chain identifier beginning with a four-character PDB entry ID |
| `input` | Amino acid sequence |
| `structure` | DSSP3 string with exactly one H, E, or C per amino acid |

If `proteins.csv` lacks `input`, provide the original sequence CSV with `chain_id` and `input`. The notebook checks `data.csv` first and then `data(1).csv`. You can also point `DATA_PATH` directly to a raw CSV with `chain_id`, `input`, and `dssp8` to use the notebook’s DSSP3 mapping. Obtain the training data separately.

### 3. Train and evaluate

Set `TRAIN_MODEL = True` and run the notebook from top to bottom. The search uses up to 50,000 training residues and the final configuration uses up to 200,000. Lower `SEARCH_SIZE` and `TRAIN_SIZE` for a quicker trial. The notebook prints the held-out metrics and writes `protein_predictor.joblib` to the notebook directory.

### 4. Predict a sequence

Edit `USER_SEQUENCE` in the final cell, then rerun that cell. It accepts plain amino acid letters or one FASTA record. It ignores case and whitespace and maps ambiguous letters to `X`. Use ungapped sequences and omit stop symbols.

With `predictor` loaded in the notebook, these calls return a DSSP3 string and an aligned table.

```python
labels = predictor.predict("MKALVEGTRPDLAVWY")
table = predictor.predict_table(">example\nMKALVEGTRPDLAVWY")
print(labels)
```

The table contains the 1-based residue position, the normalized amino acid, and the predicted label. Set `PREDICTION_CSV = "prediction.csv"` in the last cell to save it.

### 5. Reuse a saved model

Set `TRAIN_MODEL = False`, place your saved `protein_predictor.joblib` beside the notebook, and run all cells. The notebook skips dataset loading and fitting. Use the scikit-learn version that trained the artifact, and load only joblib files you created or trust.

## Reference results

| Metric | Held-out result |
|---|---:|
| Residue accuracy | 65.43% |
| Macro F1 | 0.639 |
| Beta-strand recall | 47.72% |

These results use 20,000 held-out residues from the project dataset and a selected 31-residue window. The PDB-entry split keeps chains from the same entry together, but related sequences can still occur in different entries. The comparison with earlier experiments combines changes in window size, sample size, feature encoding, and tuning. An ablation would be needed to measure the contribution of pair probabilities alone.
