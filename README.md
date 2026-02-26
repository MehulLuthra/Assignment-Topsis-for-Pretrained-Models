TOPSIS-Text-Classification
1. Methodology

Text Data Collection
→ Applying multiple pre-trained models
→ Evaluating performance using accuracy, F1-score, inference time, and model size
→ Normalization of decision matrix
→ Weight assignment and impact identification
→ TOPSIS score calculation
→ Ranking of models

2. Description

Task: Text Classification

Dataset: stanfordnlp/sst2

Pre-trained Models Used:

BERT

RoBERTa

DistilBERT

ALBERT

Criteria Considered:

Accuracy (+)

F1-Score (+)

Inference Time (−)

Model Size (−)

Weights: Non-negative and sum to 1

Impacts: Benefit (+) / Cost (−)

Output: TOPSIS Score Table & Graphical Analysis

3. Objectives

To apply TOPSIS, a multi-criteria decision-making technique, for model selection

To compare multiple pre-trained NLP models for text classification

To identify the most balanced model considering performance and efficiency

To analyze the effect of changing weights and impacts on TOPSIS scores

4. Results
| Model      | Accuracy | F1-Score | Inference Time | Model Size | TOPSIS Score | Rank |
| ---------- | -------- | -------- | -------------- | ---------- | ------------ | ---- |
| DistilBERT | 0.90     | 0.89     | 60             | 250        | **0.82**     | 1    |
| BERT       | 0.92     | 0.91     | 120            | 420        | 0.61         | 2    |
| RoBERTa    | 0.94     | 0.93     | 150            | 500        | 0.55         | 3    |
| ALBERT     | 0.88     | 0.87     | 70             | 210        | 0.58         | 4    |
5. Conclusion

Using the TOPSIS method, DistilBERT is identified as the best pre-trained model for text classification due to its optimal balance between performance metrics and computational efficiency. The analysis demonstrates that model selection should consider multiple criteria rather than accuracy alone.
