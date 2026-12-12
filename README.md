# AI-Assisted Exam Grading Assistant

Project for the course "Introduction to Artificial Intelligence" (FoAI)
Author: Meirambekkyzy Saltanat
Submission deadline for sections 1-3: 31 December 2026

---

## 1. Description of the Real-World Problem

### Goal
To build an AI assistant that reads students' short written exam answers and suggests a predicted grade. The teacher reviews every suggestion and makes the final decision.

### Motivation
At universities, many students take the same exam, but usually only one or two teachers check all the papers. Checking a large number of papers takes a lot of time and is physically tiring. When teachers are tired, they may miss important parts of an answer, and grading can become less consistent. An AI assistant can read all the answers quickly and give a first grade, so the teacher can spend time on reviewing and correcting it instead of starting from zero.

The teacher keeps the final decision for three reasons. First, AI can make mistakes. Second, AI can grade some answers unfairly, for example answers written in a different language or in an unusual style. Third, a grade affects a student's future, so the responsibility for it must stay with a human.

### Input data
- The text of the student's answer.
- The exam question.
- A grading guide (a rubric or a model answer).

The output is a predicted score and a confidence level. The predicted score is evaluated by comparing it with the grades given by human teachers to the same answers.

### AI domain and task type
The topic belongs to natural language processing (NLP), a part of machine learning that works with text. The task is regression (predicting a score) or classification (predicting a grade category).

---

## 2. State of the Art

Automatic grading of short student answers (automatic short answer grading, ASAG) is an active research area. A recent survey of 57 studies describes the main computational methods used for it [1]. In this project, existing approaches are grouped into three types that use different AI methods: text similarity methods, machine learning models trained on graded answers, and large language models used with a grading rubric.

### 2.1 Keyword and text similarity methods

**How it works.** These methods compare the student's answer with a reference (model) answer written by the teacher. The simplest version counts how many important keywords from the reference answer appear in the student's answer. A more advanced version uses TF-IDF weighting and cosine similarity: rare, meaningful words get a higher weight, common words get a lower weight, and the similarity between the two texts is measured as a number [2]. The survey found that vector-based similarity measures are the most popular approach among the reviewed ASAG projects [1].

**Strengths.** The method is simple, fast and cheap, and it does not need a large amount of training data. It is also easy to explain, because the teacher can see which words matched.

**Weaknesses.** The method mostly measures surface similarity, so a correct answer written with different words can get a low score. Treating grading as a similarity task also does not handle partial credit and does not give feedback [3]. In one study, a semantic method clearly outperformed simple lexical matching [4].

### 2.2 Machine learning models trained on graded answers

**How it works.** Instead of writing rules, these methods learn from examples. The model is trained on many student answers that were already graded by teachers, and it learns which patterns of text lead to which score. Modern systems often start from a pretrained language model such as BERT and fine-tune it on graded answers [5]. For example, a BERT-based scoring model reached a quadratic weighted kappa (QWK) of 0.722 on the public ASAP-SAS dataset, and the same work studied human-in-the-loop frameworks that balance scoring cost and quality [6].

**Strengths.** The model learns the grading style of real teachers from data, and it can recognise correct answers written with different words better than keyword matching.

**Weaknesses.** It needs many graded examples. Because the rubric and the reference answer differ for each question, a new model usually has to be trained for every new question [7]. It is also hard to explain why the model gave a certain score.

### 2.3 Large language models with a rubric

**How it works.** A large language model (LLM) receives the exam question, a grading rubric and the student's answer, and it is asked to give a score and an explanation. No training on graded answers is needed. For example, one study asked LLMs to grade 2,358 short answers from dental students using a 12-point rubric, without any example answers (zero-shot) [10].

**Strengths.** The method does not need a new training dataset for every question: changing the rubric is enough. The model can understand the meaning of an answer and can explain its score in words.

**Weaknesses.** LLM grades can differ systematically from human grades. In a study with 557 medical short answers, ChatGPT gave lower marks than humans (mean difference of -1.34 on a 10-point scale) and the agreement with human graders was poor for subjective rubric items [9]. LLM graders can also be sensitive to synonym substitutions in the student's answer [8]. Because of this, research suggests using LLMs together with uncertainty estimation and human review rather than as a replacement for teachers [8].

### 2.4 Summary

| Approach | AI method | Main strength | Main weakness |
|---|---|---|---|
| 2.1 Keyword and text similarity | TF-IDF, cosine similarity | Simple, fast, easy to explain | Only surface similarity; no partial credit or feedback |
| 2.2 Models trained on graded answers | Machine learning, fine-tuned BERT | Learns the teachers' grading style | Needs many graded examples for each question |
| 2.3 LLM with a rubric | Large language model | No training needed per question; gives explanations | Can differ from human grades; sensitive to wording |

None of the approaches is perfect. This is one more reason why the system in this project only suggests a grade, and the teacher keeps the final decision.

---

## 3. Description of the Chosen Concept

### 3.1 Overview

The chosen concept is an exam grading assistant for short written answers. It does not replace the teacher. For every student answer, the system gives three things: a predicted score, a confidence value, and a flag "needs the teacher's attention" when the confidence is low. The teacher reviews all suggestions, starts with the flagged answers, and makes the final decision about every grade.

The concept uses a supervised machine learning model (approach 2.2) combined with the human-in-the-loop idea: the system decides which answers it is unsure about and sends them to a human [6].

### 3.2 Data

The concept uses the public ASAP-SAS dataset (Automated Student Assessment Prize, Short Answer Scoring), released in a Kaggle competition [11]. It contains about 17,000 English short answers to 10 different questions. Each answer was scored by two human graders, and the dataset also includes scoring rubrics for every question. The scores are small integers (for example 0 to 3). The dataset is widely used in research, so the results can be compared with other studies [6].

The dataset is available through Kaggle. Before using it, the terms of use of the competition must be checked.

The data have limits. The answers were written by school students (grades 8 and 10), not university students, and they are in English. For this reason the dataset is used as a representative example of the real problem, not as a copy of a university exam.

In the real world, the university would need a sample of answers to each exam question that were already graded by teachers. This sample is used to train the model for that question.

### 3.3 Output of the algorithm

For each student answer, the system returns:
- a predicted score (for example 0, 1, 2 or 3);
- a confidence value from 0% to 100%;
- a flag "needs the teacher's attention" if the confidence is below a chosen threshold.

The teacher sees these results in a simple list, can sort it by confidence, and can change any score.

### 3.4 Method

The method is a simple supervised machine learning pipeline. A separate model is trained for each exam question.

1. Text preparation: the answer text is converted to lowercase and cleaned from punctuation.
2. TF-IDF: each answer is converted into a list of numbers. Words that are meaningful for the question get a higher weight than very common words [2].
3. Classifier: a logistic regression model is trained on the answers graded by teachers. For a new answer, it gives a probability for every possible score.
4. Prediction and confidence: the predicted score is the score with the highest probability. The confidence is that probability.
5. Flagging rule: if the confidence is lower than a threshold, the answer is flagged for the teacher. The threshold is chosen on validation data, as a balance between the share of answers that are checked automatically and the number of errors.

This method was chosen because it is simple, fast, free to run, easy to explain (the most important words for each score can be shown to the teacher), and it directly gives the probabilities needed for the flagging rule. In a future version, the TF-IDF step can be replaced by a pretrained language model such as BERT [5].

### 3.5 What is needed to implement it in the real world

- Digital answers: an online exam system, or scanned papers with text recognition.
- A sample of teacher-graded answers for every exam question, and retraining when the question changes [7].
- A simple teacher interface: a list of answers with predicted scores and confidence, flagged answers first, and the possibility to change every score.
- Data protection: student answers must be stored and processed securely, for example on university servers, following data protection rules.
- Legal rules: in the European Union, AI systems used to evaluate learning outcomes are classified as high-risk, so human oversight and documentation are needed [12].
- Oral exams (future extension): speech-to-text converts the spoken answer into text, and the same pipeline is used.

### 3.6 Testing procedure

1. Training and testing: the model is trained on the training part of the data and evaluated on a separate test part that it has never seen.
2. Agreement with humans: the predicted scores are compared with human scores using quadratic weighted kappa (QWK) [6]. QWK is 1 for perfect agreement and 0 for agreement by chance.
3. Baseline: the result is compared with the simple keyword and similarity method (approach 2.1).
4. Confidence test: the answers are sorted by confidence. We measure how the agreement with human scores changes when only the most confident answers are accepted automatically, and check if the flagged answers contain most of the errors [6].
5. Error analysis: the errors are analysed for each question and for short and long answers.

### 3.7 Challenges and limitations

- The model needs graded examples for each new question [7].
- The dataset contains English answers from school students, so the results may not transfer to university exams or to other languages, for example Kazakh.
- The dataset has no information about student groups, so fairness cannot be fully tested. Students who write in an unusual style or are not native speakers may be graded less accurately.
- A simple model mostly sees words, not meaning. A correct answer written with different words can get a low score. The confidence value and the teacher review are meant to catch such cases.
- Automation bias: teachers may trust the suggested grade too much. The interface must always show the confidence and keep the final decision with the teacher.
- Legal and ethical rules for high-risk AI systems in education must be followed [12].
- Detecting cheating and grading oral exams are outside the scope of the proof of concept.

---

## 4. Proof of Concept

_To be done in January 2027._

---

## 5. Use of AI Tools

I used Claude (Anthropic) as an AI tool during this project to discuss ideas, to explain unfamiliar terms, to find sources, and to suggest first drafts of sections 1 and 2. I rewrote the text in my own words and checked the sources myself.

---

## References

[1] J. Lu, B. K. Balasubramanian, M. Joy, Q. Xu. Survey and Analysis for the Challenges in Computer Science to the Automation of Grading Systems. ACM Computing Surveys, 58(1), Article 3, 2025. https://doi.org/10.1145/3748521

[2] C. D. Manning, P. Raghavan, H. Schutze. Introduction to Information Retrieval. Cambridge University Press, 2008.

[3] G. Kolappan. Computer Assisted Short Answer Grading with Rubrics using Active Learning. Technical Report 01-2023, Hochschule Bonn-Rhein-Sieg, 2023. https://pub.h-brs.de/files/7499/brsu_techreport_01_2023_Kolappan_pdf1-4.pdf

[4] P. Selvi, A. K. Banerjee. Automatic Short-Answer Grading System (ASAGS). arXiv:1011.1742. https://arxiv.org/abs/1011.1742

[5] C. Ormerod. Short-answer scoring with ensembles of pretrained language models. arXiv:2202.11558, 2022. https://arxiv.org/abs/2202.11558

[6] H. Funayama, T. Sato, Y. Matsubayashi, T. Mizumoto, J. Suzuki, K. Inui. Balancing Cost and Quality: An Exploration of Human-in-the-loop Frameworks for Automated Short Answer Scoring. arXiv:2206.08288, 2022. https://arxiv.org/abs/2206.08288

[7] H. Funayama, Y. Asazuma, Y. Matsubayashi, T. Mizumoto, K. Inui. Reducing the Cost: Cross-Prompt Pre-Finetuning for Short Answer Scoring. arXiv:2408.13966, 2024. https://arxiv.org/abs/2408.13966

[8] H. Deng, C. Farber, J. Lee, D. Tang. Rubric-Conditioned LLM Grading: Alignment, Uncertainty, and Robustness. arXiv:2601.08843, 2026. https://arxiv.org/abs/2601.08843

[9] T. Jade, A. Yartsev. ChatGPT for Automated Grading of Short Answer Questions in Mechanical Ventilation. arXiv:2505.04645, 2025. https://arxiv.org/abs/2505.04645

[10] F. E. A. Hassanein, R. R. Hussein, Y. Ahmed, J. El-Guindy, D. E. Ahmed, A. Abou-Bakr. Calibration of AI large language models with human subject matter experts for grading of clinical short-answer responses in dental education. BMC Oral Health, 26, 286, 2026. https://doi.org/10.1186/s12903-026-07665-4

[11] Kaggle. The Hewlett Foundation: Short Answer Scoring (ASAP-SAS) competition, 2012. https://www.kaggle.com/c/asap-sas

[12] European Union. Artificial Intelligence Act, Annex III: High-risk AI systems (education and vocational training). https://artificialintelligenceact.eu/annex/3/
