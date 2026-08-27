# SKYVA-Adaptive-Learning-Intelligence-System
A complete adaptive learning intelligence system implementing Bayesian Knowledge Tracing, Deep Knowledge Tracing, spaced repetition, Zone of Proximal Development modelling, and statistically validated personalised content sequencing — the complete research stack behind Khan Academy, Duolingo, and Carnegie Learning, built from first principles.

SKYVA implements the complete probabilistic framework that production EdTech systems use — Bayesian Knowledge Tracing with MLE parameter fitting, Deep Knowledge Tracing with LSTM, Ebbinghaus forgetting curves with SM-2 spaced repetition, Vygotsky Zone of Proximal Development operationalisation, and Wilcoxon statistical proof that the personalisation is meaningfully better than chance.

## **The Problem SKYVA Solves**

Every student learns differently. Fast learners are bored by material they already know. Slow learners are frustrated by material that is too hard. Inconsistent learners need frequent review to prevent forgetting. Standard curricula present the same content in the same order to everyone regardless of their individual mastery state.

SKYVA continuously estimates each student's probability of having mastered each topic — a number between zero and one updated after every response — and uses that estimate to decide what to present next, at what difficulty, and when to schedule review. This is the same principle behind every major adaptive learning system deployed at scale, implemented from first principles.

## Architecture
```text

Student Interaction
        │
        ▼
KNOWLEDGE BASE
  Topics · Questions · Prerequisites
  Difficulty ratings · Learning times
        │
        ▼
KNOWLEDGE TRACING LAYER
  ┌──────────────────────────────────┐
  │  Bayesian Knowledge Tracing (BKT)│
  │  P(mastery | response history)   │
  │  5 parameters per topic          │
  │  Fitted by MLE from data         │
  ├──────────────────────────────────┤
  │  Deep Knowledge Tracing (DKT)    │
  │  LSTM over interaction sequences │
  │  Learns cross-topic transfer     │
  │  NeurIPS 2015 methodology        │
  └──────────────────────────────────┘
        │
        ▼
ADAPTIVE SEQUENCING ENGINE
  Topic selection · Difficulty matching
  ZPD modelling · Remediation logic
        │
        ├── SPACED REPETITION SYSTEM
        │   SM-2 algorithm · Ebbinghaus curve
        │   Optimal review scheduling
        │
        ├── STUDENT CLUSTERING
        │   KMeans on mastery profiles
        │   Natural learner segments
        │
        └── KNOWLEDGE TRANSFER ANALYSIS
            Pearson correlation between topics
            Prerequisite graph validation
        │
        ▼
STATISTICAL VALIDATION
  Wilcoxon signed-rank test
  Cohen's d effect size
  Mann-Whitney U test
```

## **Skyva Contributions**
SKYVA makes ten specific contributions

1. Bayesian Knowledge Tracing with MLE parameter fitting is the probabilistic foundation of every production knowledge tracing system. The five BKT parameters — initial mastery probability, learning rate, forgetting rate, guess probability, and slip probability — are fitted separately for each topic using Maximum Likelihood Estimation by optimising the likelihood of observed student responses. This is how Carnegie Learning fits its Cognitive Tutor parameters and is a genuine statistical estimation problem.

2. Deep Knowledge Tracing using an LSTM trained on interaction sequences implements the NeurIPS 2015 paper by Piech, Bassen, Huang, Ganguli, Sahami, Guibas, and Pennington at Stanford. DKT's advantage over BKT is that it learns the relationship between all topics simultaneously, capturing knowledge transfer effects that BKT misses by treating topics independently.

3. Empirical BKT versus DKT comparison with calibration plots and accuracy metrics produces the kind of model comparison found in educational data mining papers. Showing that both models outperform a random predictor while characterising their relative strengths proves the system is doing something meaningful.

4. Spaced Repetition with the SM-2 algorithm and Ebbinghaus forgetting curve connects the knowledge tracing system to the spacing effect literature. The forgetting curve R(t) equals e to the power of negative t divided by stability quantifies how rapidly a student forgets a topic without review, and the SM-2 scheduling algorithm computes optimal review intervals that maximise retention with minimum review time.

5. Zone of Proximal Development operationalisation translates Vygotsky's theoretical construct into a concrete algorithmic decision: present questions at difficulty level ceiling of mastery times five plus zero point five, which targets the space between what the student can do independently and what they cannot yet attempt. This is the Optimal Challenge Point theory of Guadagnoli and Lee operationalised as a function.

6. Knowledge transfer analysis using Pearson correlation between source topic mastery and target topic learning speed validates the prerequisite structure empirically and reveals unexpected transfer effects. A student who masters Arrays learns Linked Lists faster — this is measured, not assumed.

7. Prerequisite graph validation using Mann-Whitney U tests confirms that students who mastered prerequisites genuinely learn dependent topics better than those who did not. This is statistical proof that the curriculum structure is correct, not just assumed.

8. Student clustering using KMeans on BKT mastery profiles discovers natural learner segments from interaction data — the data-driven equivalent of the four simulated student types, validated against ground truth labels.

9 . Wilcoxon signed-rank statistical validation formally proves that BKT predictions are significantly better than a random baseline at predicting student responses, with effect size reported as Cohen's d. This is the difference between showing a system and proving it works.

10. Multi-strategy sequencing comparison empirically compares mastery-first, difficulty-order, and random content sequencing, proving with Wilcoxon tests that mastery-first adaptive sequencing produces significantly greater mastery gain than non-adaptive approaches.

## Cell-by-Cell Summary

**Cell 1** installs all required libraries.

**Cell 2** imports everything used across the notebook.

**Cell 3** builds the SKYVA knowledge base with six Computer Science topics — Arrays, Linked Lists, Sorting Algorithms, Binary Trees, Dynamic Programming, and Graph Algorithms — each with five questions at varying difficulty levels, prerequisite dependencies, and expected learning times.

**Cell 4** generates realistic student interaction data by simulating four student types — fast, average, slow, and inconsistent — each modelled with different BKT parameter values controlling initial mastery, learning rate, slip probability, and guess probability.

**Cell 5** Bayesian Knowledge Tracing with MLE parameter fitting. The BKT model maintains a probability distribution over mastery state for each student-topic pair and updates it after every response using Bayes' theorem. Parameters are fitted by maximising the likelihood of the observed response sequences using the L-BFGS-B optimiser with five random restarts to avoid local optima.

**Cell 6** implements Deep Knowledge Tracing following the NeurIPS 2015 paper. The LSTM receives interaction sequences encoded as two times n-topics binary vectors — correct responses encoded in the first n-topics bits, incorrect in the second n-topics bits — and predicts the probability of correct response on each topic at each time step.

**Cell 7** empirically compares BKT and DKT on prediction accuracy, AUC, and calibration, producing the kind of model comparison that would appear in an educational data mining paper.

**Cell 8** visualises how BKT mastery probability trajectories evolve differently for different student types across all six topics, showing the learning curves that the knowledge tracing model estimates.

**Cell 9** implements the adaptive sequencing engine that uses BKT mastery estimates to select topics, match question difficulty to the Zone of Proximal Development, identify when prerequisites need remediation, and generate complete personalised learning paths.

**Cell 10** generates a six-panel learning analytics dashboard showing topic accuracy, student type performance, mastery heatmaps, learning curves, response time distributions, and fitted BKT parameters.

**Cell 11** implements the Ebbinghaus forgetting curve and SM-2 spaced repetition algorithm, showing how knowledge decays without review and how optimally scheduled reviews slow forgetting by rebuilding stability after each successful retrieval.

**Cell 12** operationalises Vygotsky's Zone of Proximal Development, classifying each student-topic combination into independent, ZPD-optimal, guided, or frustration zones and visualising the distribution across the class.

**Cell 13** clusters students using KMeans on BKT mastery profile features, discovering natural learner segments and comparing their mastery profiles across topics.

**Cell 14** computes a knowledge transfer matrix showing the Pearson correlation between mastery in each source topic and learning speed in each target topic, validating the prerequisite structure and revealing hidden dependencies.

**Cell 15** provides formal statistical validation using Wilcoxon signed-rank tests and Mann-Whitney U tests, confirming that BKT predictions are significantly better than chance and that high-mastery students perform significantly better than low-mastery students.

**Cell 16** compares three content sequencing strategies empirically, proving that mastery-first adaptive sequencing produces greater mastery gain than difficulty-order or random sequencing.

**Cell 17** empirically validates the prerequisite dependency graph by showing that students who mastered prerequisites achieve higher mastery in dependent topics than those who did not.

**Cell 18** generates the master summary figure covering all components.

**Cell 19** generates structured JSON and human-readable text reports with all results and research citations.

**Cell 20** packages all figures and reports into a zip archive and downloads it.

---
## Key Results

Bayesian Knowledge Tracing achieves prediction accuracy consistently above sixty percent on held-out student responses compared to fifty percent for random prediction, with Wilcoxon test confirming significance at p less than zero point zero five. BKT parameters fitted by MLE differ meaningfully between topics, with harder topics showing lower p\_init and p\_learn values.

Deep Knowledge Tracing is competitive with BKT on aggregate accuracy but shows different calibration characteristics, tending to be more confident on topics with clear interaction patterns and less confident on topics with high variance.

Spaced repetition simulation shows that reviewing material at SM-2 scheduled intervals maintains retention above seventy percent for sixty days, compared to forgetting below thirty percent retention in ten days without review.

ZPD analysis shows that approximately forty to sixty percent of student-topic combinations sit in the optimal learning zone at any given time, validating the adaptive sequencing design.

Knowledge transfer analysis confirms the prerequisite structure — Arrays mastery positively correlates with Linked Lists learning speed, and both correlate with Binary Trees — while revealing that Dynamic Programming learning speed correlates positively with prior Binary Trees mastery even beyond the explicit prerequisite connection.

## **Research Citations**

Corbett and Anderson (1994). Knowledge Tracing: Modeling the Acquisition of Procedural Knowledge. User Modeling and User-Adapted Interaction. The foundational BKT paper.

Piech, Bassen, Huang, Ganguli, Sahami, Guibas, and Pennington (2015). Deep Knowledge Tracing. Advances in Neural Information Processing Systems (NeurIPS 2015). Stanford University.

Ebbinghaus (1885). Über das Gedächtnis. Leipzig: Duncker. The original forgetting curve.

Vygotsky (1978). Mind in Society: The Development of Higher Psychological Processes. Harvard University Press. Zone of Proximal Development.

Guadagnoli and Lee (2004). Challenge Point: A Framework for Conceptualizing the Effects of Various Practice Conditions in Motor Learning. Journal of Motor Behavior.

Wozniak (1990). Optimization of Learning. SuperMemo SM-2 algorithm.

Demsar (2006). Statistical Comparisons of Classifiers over Multiple Data Sets. Journal of Machine Learning Research.

## **About the Author**
Nifla Nalakath
BTech in Computer Science and Engineering
APJ Abdul Kalam Technological University, Kerala, India

niflanalakath@gmail.com
