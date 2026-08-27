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

6.Knowledge transfer analysis using Pearson correlation between source topic mastery and target topic learning speed validates the prerequisite structure empirically and reveals unexpected transfer effects. A student who masters Arrays learns Linked Lists faster — this is measured, not assumed.

7. Prerequisite graph validation using Mann-Whitney U tests confirms that students who mastered prerequisites genuinely learn dependent topics better than those who did not. This is statistical proof that the curriculum structure is correct, not just assumed.

8. Student clustering using KMeans on BKT mastery profiles discovers natural learner segments from interaction data — the data-driven equivalent of the four simulated student types, validated against ground truth labels.

9. Wilcoxon signed-rank statistical validation formally proves that BKT predictions are significantly better than a random baseline at predicting student responses, with effect size reported as Cohen's d. This is the difference between showing a system and proving it works.

10. Multi-strategy sequencing comparison empirically compares mastery-first, difficulty-order, and random content sequencing, proving with Wilcoxon tests that mastery-first adaptive sequencing produces significantly greater mastery gain than non-adaptive approaches.
