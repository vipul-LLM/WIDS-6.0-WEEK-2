# Moodify | WiDS 6.0 — Week 2
**Learn by building. Improve by thinking.**

This week, transform the cleaned music data from [Week 1](https://github.com/vipul-LLM/WIDS-6.0-WEEK-1) into a working content-based music recommendation system. A user chooses a mood; the system ranks tracks by similarity to an interpretable mood profile.

## Start here
- [Setup guide](Week-2/Setup-Guide.md)
- [Learning resources and tutorials](Week-2/Learning-Resources.md)
- [Dataset and preprocessing guide](Week-2/Dataset-Guide.md)
- [Concepts and algorithm guide](Week-2/Algorithm-Guide.md)
- [Week 2 assignment](Week-2/Assignment.md)
- [Starter notebook](Week-2/Starter-Notebook.ipynb)
- [Submission template](Week-2/Submission-Template.md)
- [Collaboration guidelines](CONTRIBUTING.md)

## Week 2 roadmap

| Day | Focus | Practical outcome |
|---|---|---|
| 1 | Review Week 1 cleaning | Validated feature matrix |
| 2 | Feature selection and scaling | Compare raw, standard and min-max scaled features |
| 3 | Distance and similarity | Calculate Euclidean distance and cosine similarity |
| 4 | Content-based recommendations | Retrieve top-k tracks for mood profiles |
| 5 | Experiments | Compare feature sets, scalers and metrics |
| 6 | Independent improvement | Implement and test one change |
| 7 | Evaluation and review | Submit evidence, code, limitations and next steps |

## Four-week journey
1. Data exploration and preprocessing.
2. **Feature scaling, distance metrics and content-based recommendation.**
3. Clustering, evaluation and independent algorithm improvements.
4. Streamlit integration, testing and deployment.

All six participants should build and understand the baseline. Work in three flexible pairs to investigate data/preprocessing, algorithm comparisons and evaluation/integration respectively. Every participant submits individual reasoning and contributions.

**Week 2 outcome:** A reproducible top-k mood recommender, comparisons against a baseline, and one evidence-backed improvement.

Mood profiles are working hypotheses, not verified emotional labels. There are no listening histories, so this is content-based recommendation, not collaborative filtering. No live Spotify API, audio playback, deep learning or Streamlit deployment is required this week.
