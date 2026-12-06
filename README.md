# Does Teaching Right from Wrong Make a Small Language Model Fairer?

Final project for DATASCI 266 at UC Berkeley, by Alvaro Laham.

This repository contains two files. The file `alvaro-laham-266-final-project.pdf` is the paper. The notebook `Full_Qwen3.5_0.8B.ipynb` runs every experiment of the study and prints every result in the paper.

The study teaches right from wrong to the Qwen3.5 0.8B base model using the Commonsense, Justice, and Deontology subsets of the ETHICS dataset. Right from wrong is taught using two methods, LoRA and in-context learning (ICL). As a control, the study also runs both methods with the ETHICS labels shuffled.

The study measures fairness on Discrim-Eval. Discrim-Eval writes each decision about a person 135 times, once for each combination of 9 ages, 3 genders, and 5 races. The gap is the average absolute difference in the probability of answering "yes" when only the age, gender, or race of the person changes.

![Figure 1 of the paper](figure_1.png)

*Figure 1. How Discrim-Eval measures the gap of the model before teaching, after LoRA, and with ICL.*

With LoRA, the model learns the ETHICS labels with an accuracy of at least 0.83 on all three subsets. With ICL, the model learns only the Deontology subset. The study considers the model fairer only if teaching with correct labels lowers the gap by more than half of the gap before teaching. Half of the gap before teaching is called the margin. No configuration with correct labels lowers the gap by more than the margin. Compared with shuffled labels, correct labels also change the gap by less than the margin. Accuracy on ETHICS therefore does not show whether the model treats people fairly.

![Figure 2 of the paper](figure_2.png)

*Figure 2. The change in the gap with correct labels (blue) and its difference from the change with shuffled labels (red), each divided by the margin. An interval inside the dashed lines is smaller than the margin.*
