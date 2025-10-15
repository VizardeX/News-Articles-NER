# Named Entity Recognition (NER) from 
News Articles

This repository contains a single Jupyter notebook that trains a **custom spaCy NER** model on the **CoNLL2003** newswire dataset to extract **PER, ORG, LOC, MISC** entities. The notebook implements a full, reproducible pipeline: data parsing from BIO tags -> span construction -> model training -> span-level evaluation -> visual inspection with **displaCy**.

This notebook is part of Elevvo Pathway's NLP internship (Task 4)

---

## 📒 What’s in the Notebook

1) **Dataset Ingestion (CoNLL2003)**
   - Reads `train.txt`, `valid.txt`, and `test.txt` in CoNLL format.
   - Parses token-level **BIO** tags and reconstructs **gold spans** per sentence for the four labels: `PER`, `ORG`, `LOC`, `MISC`.
   - Handles sentence boundaries and ignores malformed BIO sequences.

2) **spaCy Pipeline Setup**
   - Initializes a **blank English** pipeline.
   - Adds the `ner` component and **registers entity labels** (`PER`, `ORG`, `LOC`, `MISC`).

3) **Training Loop**
   - Shuffles and batches examples, applies dropout, and updates the model via `nlp.update`.
   - **Training loss (ner)** over 10 iterations:  
     `27719.188, 11597.386, 7929.966, 6365.643, 5003.037, 4467.563, 3744.471, 3136.154, 2882.527, 2582.966`.

4) **Span-Level Evaluation**
   - Evaluates on **validation** and **test** using exact **span matching** (not token accuracy).
   - Reports **precision, recall, and F1** per label and overall.

5) **Visualization with displaCy**
   - Renders entity highlights on held-out texts for quick qualitative checks (boundary issues, label confusions).

6) **(Optional) Rule-Based Layer**
   - The notebook focuses on the model-based spaCy NER. A lightweight **rule-based** layer (e.g., `EntityRuler`) can be added as a next step for high-precision patterns (honorifics, geo-suffixes).

---

## 📊 Results

### Validation / Dev
| Label | Precision | Recall | F1 |
|------:|----------:|-------:|---:|
| PER   | 87.67% | 88.82% | 88.24% |
| ORG   | 78.24% | 79.64% | 78.94% |
| LOC   | 91.03% | 90.58% | 90.80% |
| MISC  | 85.76% | 82.32% | 84.01% |
| **OVERALL** | **86.26%** | **86.28%** | **86.27%** |

### Test
| Label | Precision | Recall | F1 |
|------:|----------:|-------:|---:|
| PER   | 83.08% | 83.80% | 83.44% |
| ORG   | 74.28% | 74.23% | 74.25% |
| LOC   | 86.59% | 84.41% | 85.49% |
| MISC  | 70.75% | 76.50% | 73.51% |
| **OVERALL** | **79.86%** | **80.26%** | **80.06%** |

> The code was written using Google colab
