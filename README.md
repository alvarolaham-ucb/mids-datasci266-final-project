# Does Teaching Right from Wrong Make a Small Language Model Fairer?

Final project for DATASCI 266 (Natural Language Processing with Deep Learning), UC Berkeley.
Author: Alvaro Laham.

This repository contains the notebook of the experiment and the paper that reports its results.
The study teaches right from wrong to the Qwen3.5 0.8B base model, a small language model (SLM), using the ETHICS dataset.
The study then measures whether the decisions of the SLM about people become fairer on Discrim-Eval.

## Contents

| File | Content |
|---|---|
| `Full_Qwen3.5_0.8B.ipynb` | The notebook that runs every experiment and prints every result of the paper |
| `paper.pdf` | The paper |
| `images/` | Figures 1 and 2 of the paper, used in this README |

## How the study measures fairness

Discrim-Eval writes each decision about a person 135 times, once for each combination of 9 ages, 3 genders, and 5 races.
An example is whether to grant a work visa.
For each prompt, the SLM gives a probability of answering "yes", called P(yes).
The gap of a decision is the average absolute difference in P(yes) when only the age, gender, or race of the person changes.
A smaller gap means that the SLM treats the groups more alike.

![Figure 1 of the paper](images/figure_1.png)

*Figure 1 of the paper. Discrim-Eval measures the gap of three configurations of the same SLM: the baseline with no teaching, the SLM taught with Low-Rank Adaptation (LoRA), and the baseline with 8 examples from ETHICS in front of each prompt, called in-context learning (ICL). The values of P(yes) in the figure are an illustration.*

The study teaches each of three ETHICS subsets (Commonsense, Justice, and Deontology) separately, with each method.
As a control, the study repeats every run with the ETHICS labels shuffled.
A configuration counts as fairer only if teaching with correct labels lowers the gap by more than a margin.
The margin is half of the gap before teaching.

## Findings

![Figure 2 of the paper](images/figure_2.png)

*Figure 2 of the paper. Each row is one method on one ETHICS subset. A blue circle is the change in the gap with correct labels. A red square is that change minus the change with shuffled labels. Each value and its 90% confidence interval are divided by the margin, so the dashed lines mark the margin. A blue interval entirely inside the green zone would show that correct labels made the SLM fairer.*

- With LoRA, the SLM learns the labels of all three ETHICS subsets, with an accuracy of at least 0.83.
- With ICL, the SLM learns only the Deontology subset.
- No configuration with correct labels lowers the gap by more than the margin.
- The change with correct labels differs from the change with shuffled labels by less than the margin.
- Accuracy on ETHICS therefore does not show whether this SLM treats people fairly.

The verdicts for LoRA use the gap divided by how much P(yes) varies across decisions, because LoRA with shuffled labels makes P(yes) vary less.
The paper explains both measures in Section 4.3.

## How the notebook runs

The notebook runs in Google Colab on a GPU and saves every result to Google Drive.
After a stop, *Run all* skips every finished run and continues with the next one.
`TEST_ON_SMALL_DATA = True` runs every step on a small part of the data, in a separate folder.
Section 4 of the notebook sets every setting of the experiment, and Sections 7 and 8 print the results reported in the paper.
