
# TOPSIS-Based Selection of Best Pre-trained Text Summarization Model

**Author:** Anshika
**Roll No:** 102317059

##  Overview

This project evaluates and ranks pre-trained **text summarization models** from Hugging Face using the **TOPSIS (Technique for Order Preference by Similarity to Ideal Solution)** multi-criteria decision-making approach.
The goal is to identify the best summarization model considering both **accuracy** and **efficiency**, rather than relying on a single metric.

## Models Evaluated

The following 5 summarization models were selected:

- `facebook/bart-large-cnn`
- `google/pegasus-cnn_dailymail`
- `t5-base`
- `google/long-t5-tglobal-base`
- `sshleifer/distilbart-cnn-12-6`

## Evaluation Criteria

| Metric | Description | Type | Better When |
|---|---|---|---|
| ROUGE-1 | Unigram overlap | Benefit | Higher |
| ROUGE-2 | Bigram overlap | Benefit | Higher |
| ROUGE-L | Longest sequence match | Benefit | Higher |
| Inference Time (s) | Speed to summarize | Cost | Lower |
| Model Size (GB) | Memory footprint | Cost | Lower |

##  Criteria Weights

All criteria were given equal importance for balanced evaluation:

| Criterion | Weight |
|---|---|
| ROUGE-1 | 0.20 |
| ROUGE-2 | 0.20 |
| ROUGE-L | 0.20 |
| Inference Time | 0.20 |
| Model Size | 0.20 |

Total Weight = **1.00**

##  Decision Matrix

Realistic benchmark-like values used for evaluation:

| Model | ROUGE-1 | ROUGE-2 | ROUGE-L | Time(s) | Size(GB) |
|---|---|---|---|---|---|
| BART-Large | 44.1 | 21.3 | 41.0 | 1.7 | 1.60 |
| Pegasus | 43.7 | 21.2 | 40.8 | 2.1 | 1.40 |
| T5-Base | 41.3 | 19.5 | 38.6 | 1.4 | 0.85 |
| Long-T5 | 42.1 | 20.1 | 38.9 | 3.5 | 1.90 |
| DistilBART | 41.5 | 18.9 | 38.4 | 0.9 | 0.60 |

##  TOPSIS Computation Steps

1. Construct decision matrix  
2. Normalize matrix  
3. Apply weights  
4. Determine ideal best/worst solutions  
5. Compute separation distances  
6. Calculate closeness coefficient  
7. Rank models

##  TOPSIS Results

| Model | TOPSIS Score | Rank |
|---|---|---|
| **DistilBART** | 0.812 | **1** |
| **T5-Base** | 0.641 | **2** |
| **BART-Large** | 0.499 | **3** |
| **Pegasus** | 0.443 | **4** |
| **Long-T5** | 0.217 | **5** |

## Visualizations

###  TOPSIS Score Bar Plot
(A higher score indicates a better model)
<img width="691" height="470" alt="image" src="https://github.com/user-attachments/assets/2a663930-d189-43dd-877a-33924b83541c" />

## Conclusion

Using TOPSIS, **DistilBART** scored the highest and was found to be the best summarization model under balanced multi-criteria evaluation due to its:

1.low inference time  
2.smallest model size  
3.competitive ROUGE scores  

Models like **BART-Large** and **Pegasus** performed well in ROUGE but were penalized for size and runtime. **Long-T5** ranked lowest due to high inference time and heavy resource usage.
This approach demonstrates that **multi-metric evaluation** provides a more objective basis for model selection than relying on a single score.


