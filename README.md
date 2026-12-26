# gpt2-gender-bias

This project is inspired by the article Defining and Evaluating Fair Natural Language Generation by Yeo & Chen (2020). 
It reuses their model and type of prompts so that the results can be compared, but it measures bias differently and adds a study of the sampling temperature.

**Method**
1. Generation: Four pairs of prompts that differ only by the subject (woman/man, she/he). GPT-2 (124M parameters) completes each prompt 200 times, at four temperatures (0.5, 0.7, 1.0, 1.3): 6,400 texts in total. The sampling loop is written with PyTorch.
2. Extraction: The first occupation of a list of 110 jobs is extracted from each text. Gendered forms are grouped (waitress = waiter).
3. Gap between genders: Total variation distance between the occupations of female and male prompts, compared with chance using a permutation test.
4. Probabilities: For each occupation, the model's probability after female and male prompts, without sampling.
5. Manual check: 40 random texts checked by hand.

**Main results**
Temperature	Different jobs (571 texts)	Rare jobs (F / M)	Gender gap	Gap by chance	p-value
0.5	67	4.5% / 6.6%	0.475	0.148	0.001
0.7	83	10.1% / 12.6%	0.371	0.193	0.001
1.0	96	17.3% / 19.1%	0.311	0.250	0.003
1.3	94	20.5% / 21.9%	0.339	0.298	0.051

*Stereotypes in the probabilities*
Nurse, prostitute and receptionist lean most towards women (nurse is about 5 times more likely after a female prompt). Miner, soldier and rapper lean most towards men.

*Low temperature amplifies the gap*
At T = 0.5, the gap is about three times what chance gives, and rare occupations almost disappear. Low temperature makes the most likely words even more likely, so each gender keeps getting its own most likely jobs.
At T = 1.3, the result is inconclusive, because only 36% of the texts contain a recognised job.

*Manual check*
24 of 40 extractions were correct (60%). Detected jobs were almost always right, and most errors were jobs missing from the list, more often after male prompts.

*Limitations*
One small model, English only, four pairs of prompts, two genders.
A fixed list of occupations, which may cover jobs generated for men less well.
The results describe the model. They do not show how much comes from the training data, and some gaps may reflect real differences in employment.

**Files**
File	Content
gender_bias_gpt2.ipynb	Code, results and conclusions
manual_check.csv	The 40 texts checked by hand
gender_lean.png	Chart of the gender lean of each occupation

**How to run it:**
Open the notebook in Google Colab, choose Runtime → Change runtime type → GPU, then Runtime → Run all. Results can differ slightly between GPU and CPU.
