# Week 2 assignment — Build your first recommender

Every participant completes the baseline and experiments. Work in pairs to discuss ideas, but record individual contributions. Do not copy another participant's conclusions.

## Required tasks

1. Reproduce your Week 1 cleaning and report rows retained, selected features, ranges and duplicate policy.
2. Implement a top-k content-based mood recommender. Return unique IDs, track names, artists, feature values and scores. Test all four starter moods with k=10 (or fewer if the candidate pool is too small).
3. Compare raw Euclidean, standard-scaled Euclidean, min-max Euclidean and min-max cosine similarity on the same candidate set and targets. Explain why raw and min-max may be similar for bounded features and why cosine can behave differently.
4. Extend the feature set with tempo or loudness (plus meaningful, justified target values for each mood). Compare raw and scaled Euclidean on the same expanded-feature catalogue. Do not mix metrics across different candidate pools without noting the difference.
5. For task 3, report top-k Jaccard overlap vs baseline, mean absolute valence and energy deviations in raw units, unique artist count and qualitative observations. Include a labelled comparison plot; discuss at least one unexpected recommendation.
6. Independently implement one improvement (e.g. feature weights, revised profiles, artist diversity, a genre preference filter). Compare before/after under consistent conditions and discuss trade-offs.
7. Test invalid mood, invalid k, missing/invalid data, ties and duplicate IDs. Verify ranking direction and output length.
8. Propose a Week 3 experiment involving clustering or better evaluation.

## Submit
- A runnable notebook named Week-2.ipynb or equivalent Python implementation with instructions.
- Completed [submission template](Submission-Template.md).
- A pull request from your fork/personal branch with files in `submissions/<github-username>/`.

Do not upload datasets, private keys or environments. Include data-source link, dependency versions, cleaning steps and any limitations. Restart the kernel and run all completed cells before submitting.

## Suggested review rubric (100 points)
| Item | Points |
|---|---:|
| Preprocessing and reproducibility | 20 |
| Correct baseline and edge cases | 25 |
| Controlled comparisons and visualizations | 25 |
| Independent improvement and evidence | 20 |
| Documentation and limitations | 10 |

This is a suggested mentor rubric. Accuracy, precision and recall against true mood labels are not meaningful here without trustworthy labels.
