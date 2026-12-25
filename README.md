# Machine Learning: Step by Step

Notebooks, labs and data for the course *Machine Learning: Step by Step*. Each name below opens the notebook in Colab.

## How to run

**On Colab:** open a notebook and run the cells from the top. The first code cell brings the files of the chapter and installs scikit-learn 1.10.

**On your own computer** (Python 3.12 or newer):

```
git clone https://github.com/thtv231/machine-learning-step-by-step.git
cd machine-learning-step-by-step
pip install -r requirements.txt
jupyter lab
```

The course used scikit-learn 1.10, NumPy 2.5 and pandas 3.1. With other versions the last digits can differ.

**The labs:** work in the file with `start` in its name, and open `solution` only at the end. In chapter 14, open `hotel_sealed.csv` only when the notebook tells you to.

## Notebooks

**Chapter 1: Your first model: the perceptron**

- [ch01_lab_solution.ipynb](https://colab.research.google.com/github/thtv231/machine-learning-step-by-step/blob/main/ch01/ch01_lab_solution.ipynb): Chapter 1 lab, solution: is this score any good?
- [ch01_lab_start.ipynb](https://colab.research.google.com/github/thtv231/machine-learning-step-by-step/blob/main/ch01/ch01_lab_start.ipynb): is this score any good?
- [ch01_loop.ipynb](https://colab.research.google.com/github/thtv231/machine-learning-step-by-step/blob/main/ch01/ch01_loop.ipynb): one full loop
- [ch01_perceptron.ipynb](https://colab.research.google.com/github/thtv231/machine-learning-step-by-step/blob/main/ch01/ch01_perceptron.ipynb): a perceptron on the Iris flowers
- [ch01_three_kinds.ipynb](https://colab.research.google.com/github/thtv231/machine-learning-step-by-step/blob/main/ch01/ch01_three_kinds.ipynb): Lesson 1.6 (optional): three kinds of learning

**Chapter 2: Gradient descent**

- [ch02_adaline.ipynb](https://colab.research.google.com/github/thtv231/machine-learning-step-by-step/blob/main/ch02/ch02_adaline.ipynb): learning by walking downhill
- [ch02_lab_solution.ipynb](https://colab.research.google.com/github/thtv231/machine-learning-step-by-step/blob/main/ch02/ch02_lab_solution.ipynb): Chapter 2 lab, solution: is it trained, or does it only move?
- [ch02_lab_start.ipynb](https://colab.research.google.com/github/thtv231/machine-learning-step-by-step/blob/main/ch02/ch02_lab_start.ipynb): is it trained, or does it only move?

**Chapter 3: Logistic regression**

- [ch03_lab_solution.ipynb](https://colab.research.google.com/github/thtv231/machine-learning-step-by-step/blob/main/ch03/ch03_lab_solution.ipynb): Chapter 3 lab, solution: how sure is too sure?
- [ch03_lab_start.ipynb](https://colab.research.google.com/github/thtv231/machine-learning-step-by-step/blob/main/ch03/ch03_lab_start.ipynb): how sure is too sure?
- [ch03_probabilities.ipynb](https://colab.research.google.com/github/thtv231/machine-learning-step-by-step/blob/main/ch03/ch03_probabilities.ipynb): probabilities, not just labels

**Chapter 4: SVM, decision trees and k-nearest neighbors**

- [ch04_curved.ipynb](https://colab.research.google.com/github/thtv231/machine-learning-step-by-step/blob/main/ch04/ch04_curved.ipynb): curved boundaries
- [ch04_entropy.ipynb](https://colab.research.google.com/github/thtv231/machine-learning-step-by-step/blob/main/ch04/ch04_entropy.ipynb): Lesson 4.7 (optional): entropy, another way to score a question
- [ch04_lab_solution.ipynb](https://colab.research.google.com/github/thtv231/machine-learning-step-by-step/blob/main/ch04/ch04_lab_solution.ipynb): Chapter 4 lab, solution: which model for which table?
- [ch04_lab_start.ipynb](https://colab.research.google.com/github/thtv231/machine-learning-step-by-step/blob/main/ch04/ch04_lab_start.ipynb): which model for which table?

**Chapter 5: Data preprocessing, pipelines and data leakage**

- [ch05_lab_solution.ipynb](https://colab.research.google.com/github/thtv231/machine-learning-step-by-step/blob/main/ch05/ch05_lab_solution.ipynb): Chapter 5 lab, solution: find the leak
- [ch05_lab_start.ipynb](https://colab.research.google.com/github/thtv231/machine-learning-step-by-step/blob/main/ch05/ch05_lab_start.ipynb): find the leak
- [ch05_minmax.ipynb](https://colab.research.google.com/github/thtv231/machine-learning-step-by-step/blob/main/ch05/ch05_minmax.ipynb): Lesson 5.5 (optional): min-max or standardize?
- [ch05_real_data.ipynb](https://colab.research.google.com/github/thtv231/machine-learning-step-by-step/blob/main/ch05/ch05_real_data.ipynb): real data, and the leak you cannot see

**Chapter 6: Cross-validation and hyperparameter tuning**

- [ch06_halving.ipynb](https://colab.research.google.com/github/thtv231/machine-learning-step-by-step/blob/main/ch06/ch06_halving.ipynb): Lesson 6.6 (optional): a tournament for settings, successive halving
- [ch06_honest_score.ipynb](https://colab.research.google.com/github/thtv231/machine-learning-step-by-step/blob/main/ch06/ch06_honest_score.ipynb): an honest score
- [ch06_lab_solution.ipynb](https://colab.research.google.com/github/thtv231/machine-learning-step-by-step/blob/main/ch06/ch06_lab_solution.ipynb): Chapter 6 lab, solution: a number you can defend
- [ch06_lab_start.ipynb](https://colab.research.google.com/github/thtv231/machine-learning-step-by-step/blob/main/ch06/ch06_lab_start.ipynb): a number you can defend

**Chapter 7: Metrics: precision, recall, F1 and ROC**

- [ch07_lab_solution.ipynb](https://colab.research.google.com/github/thtv231/machine-learning-step-by-step/blob/main/ch07/ch07_lab_solution.ipynb): Chapter 7 lab, solution: choose the number, then the line
- [ch07_lab_start.ipynb](https://colab.research.google.com/github/thtv231/machine-learning-step-by-step/blob/main/ch07/ch07_lab_start.ipynb): choose the number, then the line
- [ch07_macro_micro.ipynb](https://colab.research.google.com/github/thtv231/machine-learning-step-by-step/blob/main/ch07/ch07_macro_micro.ipynb): Lesson 7.6 (optional): macro or micro, whose mistakes count?
- [ch07_right_number.ipynb](https://colab.research.google.com/github/thtv231/machine-learning-step-by-step/blob/main/ch07/ch07_right_number.ipynb): the right number for the job

**Chapter 8: Feature selection, PCA and LDA**

- [ch08_features.ipynb](https://colab.research.google.com/github/thtv231/machine-learning-step-by-step/blob/main/ch08/ch08_features.ipynb): fewer, better features
- [ch08_l1_picture.ipynb](https://colab.research.google.com/github/thtv231/machine-learning-step-by-step/blob/main/ch08/ch08_l1_picture.ipynb): Lesson 8.7 (optional): why does L1 make zeros?
- [ch08_lab_solution.ipynb](https://colab.research.google.com/github/thtv231/machine-learning-step-by-step/blob/main/ch08/ch08_lab_solution.ipynb): Chapter 8 lab, solution: fewer numbers, same answer
- [ch08_lab_start.ipynb](https://colab.research.google.com/github/thtv231/machine-learning-step-by-step/blob/main/ch08/ch08_lab_start.ipynb): fewer numbers, same answer
- [ch08_tsne.ipynb](https://colab.research.google.com/github/thtv231/machine-learning-step-by-step/blob/main/ch08/ch08_tsne.ipynb): Lesson 8.6 (optional): t-SNE pictures, and what not to read from them

**Chapter 9: Ensembles: random forests and boosting**

- [ch09_ensembles.ipynb](https://colab.research.google.com/github/thtv231/machine-learning-step-by-step/blob/main/ch09/ch09_ensembles.ipynb): many models are better than one
- [ch09_lab_solution.ipynb](https://colab.research.google.com/github/thtv231/machine-learning-step-by-step/blob/main/ch09/ch09_lab_solution.ipynb): Chapter 9 lab, solution: is the team worth it?
- [ch09_lab_start.ipynb](https://colab.research.google.com/github/thtv231/machine-learning-step-by-step/blob/main/ch09/ch09_lab_start.ipynb): is the team worth it?

**Chapter 10: Regression: predicting numbers**

- [ch10_house_prices.ipynb](https://colab.research.google.com/github/thtv231/machine-learning-step-by-step/blob/main/ch10/ch10_house_prices.ipynb): predicting numbers
- [ch10_lab_solution.ipynb](https://colab.research.google.com/github/thtv231/machine-learning-step-by-step/blob/main/ch10/ch10_lab_solution.ipynb): Chapter 10 lab, solution: what is this home worth?
- [ch10_lab_start.ipynb](https://colab.research.google.com/github/thtv231/machine-learning-step-by-step/blob/main/ch10/ch10_lab_start.ipynb): what is this home worth?
- [ch10_look_first.ipynb](https://colab.research.google.com/github/thtv231/machine-learning-step-by-step/blob/main/ch10/ch10_look_first.ipynb): Lesson 10.9 (optional): look first. Scatter plots and the correlation matrix
- [ch10_ransac.ipynb](https://colab.research.google.com/github/thtv231/machine-learning-step-by-step/blob/main/ch10/ch10_ransac.ipynb): Lesson 10.3 (optional): one strange home and the line, RANSAC

**Chapter 11: Text classification: tf-idf and embeddings**

- [ch11_big_data.ipynb](https://colab.research.google.com/github/thtv231/machine-learning-step-by-step/blob/main/ch11/ch11_big_data.ipynb): Chapter 11, optional: a file that is too big for memory
- [ch11_embeddings_llm.ipynb](https://colab.research.google.com/github/thtv231/machine-learning-step-by-step/blob/main/ch11/ch11_embeddings_llm.ipynb): Lesson 11.4: sentence embeddings, and an LLM as a baseline
- [ch11_lab_solution.ipynb](https://colab.research.google.com/github/thtv231/machine-learning-step-by-step/blob/main/ch11/ch11_lab_solution.ipynb): Chapter 11 lab, solution: text you have not seen yet
- [ch11_lab_start.ipynb](https://colab.research.google.com/github/thtv231/machine-learning-step-by-step/blob/main/ch11/ch11_lab_start.ipynb): text you have not seen yet
- [ch11_stemming.ipynb](https://colab.research.google.com/github/thtv231/machine-learning-step-by-step/blob/main/ch11/ch11_stemming.ipynb): Lesson 11.7 (optional): stemming, one column for run, runs, running
- [ch11_text.ipynb](https://colab.research.google.com/github/thtv231/machine-learning-step-by-step/blob/main/ch11/ch11_text.ipynb): text as a table
- [ch11_topics.ipynb](https://colab.research.google.com/github/thtv231/machine-learning-step-by-step/blob/main/ch11/ch11_topics.ipynb): Chapter 11, optional: topics without labels

**Chapter 12: Clustering: k-means, hierarchical, DBSCAN**

- [ch12_clustering.ipynb](https://colab.research.google.com/github/thtv231/machine-learning-step-by-step/blob/main/ch12/ch12_clustering.ipynb): no labels, clustering
- [ch12_heatmap.ipynb](https://colab.research.google.com/github/thtv231/machine-learning-step-by-step/blob/main/ch12/ch12_heatmap.ipynb): Lesson 12.6 (optional): a tree beside a heat map
- [ch12_lab_solution.ipynb](https://colab.research.google.com/github/thtv231/machine-learning-step-by-step/blob/main/ch12/ch12_lab_solution.ipynb): Chapter 12 lab, solution: groups that nobody labeled
- [ch12_lab_start.ipynb](https://colab.research.google.com/github/thtv231/machine-learning-step-by-step/blob/main/ch12/ch12_lab_start.ipynb): groups that nobody labeled
- [ch12_soft.ipynb](https://colab.research.google.com/github/thtv231/machine-learning-step-by-step/blob/main/ch12/ch12_soft.ipynb): Lesson 12.5 (optional): soft clustering, a point may belong to two groups

**Chapter 13: A neural network from scratch**

- [ch13_lab_solution.ipynb](https://colab.research.google.com/github/thtv231/machine-learning-step-by-step/blob/main/ch13/ch13_lab_solution.ipynb): Chapter 13 lab, solution: your own network, and gradients you cannot trust
- [ch13_lab_start.ipynb](https://colab.research.google.com/github/thtv231/machine-learning-step-by-step/blob/main/ch13/ch13_lab_start.ipynb): your own network, and gradients you cannot trust
- [ch13_network.ipynb](https://colab.research.google.com/github/thtv231/machine-learning-step-by-step/blob/main/ch13/ch13_network.ipynb): a neural network from scratch

**Chapter 14: Your final project**

- [ch14_final_job.ipynb](https://colab.research.google.com/github/thtv231/machine-learning-step-by-step/blob/main/ch14/ch14_final_job.ipynb): a complete job
- [final_job_solution.ipynb](https://colab.research.google.com/github/thtv231/machine-learning-step-by-step/blob/main/ch14/final_job_solution.ipynb): Your final job, solution: which bookings will be canceled?
- [final_job_start.ipynb](https://colab.research.google.com/github/thtv231/machine-learning-step-by-step/blob/main/ch14/final_job_start.ipynb): Your final job: which bookings will be canceled?

`ch11_embeddings_llm.ipynb` needs a GPU: choose Runtime, Change runtime type, T4 GPU.

## Where the code and the data come from

Many notebooks are adapted from the code of Sebastian Raschka's machine learning book, [rasbt/machine-learning-book](https://github.com/rasbt/machine-learning-book) (MIT licence, see `LICENSE-machine-learning-book.txt`). Cells and lines with `# course:` are new or changed. He did not make this course and does not endorse it.

Data in this repository, all under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/):

- `iris.data`: R. Fisher, Iris, UCI Machine Learning Repository, https://doi.org/10.24432/C56C76
- `wine.data`: S. Aeberhard, M. Forina, Wine, UCI Machine Learning Repository, https://doi.org/10.24432/C5PC7J
- `wdbc.data`: W. Wolberg, O. Mangasarian, N. Street, W. Street, Breast Cancer Wisconsin (Diagnostic), UCI Machine Learning Repository, https://doi.org/10.24432/C5DW2B
- `sms_spam.txt`: T. Almeida, J. Hidalgo, SMS Spam Collection, UCI Machine Learning Repository, https://doi.org/10.24432/C5CC84
- `bank-additional-full.csv`: S. Moro, P. Rita, P. Cortez, Bank Marketing, UCI Machine Learning Repository, https://doi.org/10.24432/C5K306
- `hotel_bookings.csv`, `hotel_sealed.csv`: N. Antonio, A. de Almeida, L. Nunes, Hotel booking demand datasets, Data in Brief 22 (2019), https://doi.org/10.1016/j.dib.2018.11.126. Changed for this course: only the resort hotel, one date column for the arrival, sorted by arrival, split into two files.

Not in this repository, the notebooks download them:

- Ames Housing, D. De Cock, Journal of Statistics Education 19 (2011)
- MNIST, from OpenML
- Large Movie Review Dataset, A. Maas and others, ACL 2011, https://ai.stanford.edu/~amaas/data/sentiment/
