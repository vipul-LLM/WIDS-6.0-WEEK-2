# From audio features to recommendations

## 1. Feature vectors
Represent a song as x = [valence, energy, ...]. Start with the first two features; extend the vector only when you can define a meaningful target for each added feature. Track ID, name and artist are not numerical audio features.

## 2. Feature scaling
- Raw: x unchanged (tempo and loudness can dominate a mixed-unit distance).
- Min-max: (x - min) / (max - min), per feature.
- Standardization: (x - mean) / standard deviation, per feature.

Fit a scaler once on the reference catalogue; transform every query with that same scaler. Standardization does not imply a normal distribution.

## 3. Similarity
Euclidean distance: sqrt(sum((x_i - q_i)^2)); smaller is nearer.
Cosine similarity: dot(x, q) / (norm(x) * norm(q)); larger is nearer. It compares direction rather than magnitude; two vectors on the same ray may have very different moods by absolute intensity. A zero-norm query has undefined cosine direction; detect it explicitly.

For example, a target (0.8, 0.7) and two tracks (0.7, 0.8), (0.2, 0.3) have Euclidean distances about 0.141 and 0.721 in raw feature space.

## 4. Mood profiles (starting hypotheses)
| Mood | Valence | Energy |
|---|---:|---:|
| Happy | 0.8 | 0.75 |
| Sad | 0.2 | 0.25 |
| Calm | 0.6 | 0.2 |
| Energetic | 0.6 | 0.9 |

These are tunable choices, not labels or clinical emotion categories. Use your Week 1 insights to critique or revise them.

## 5. Ranking
1. Clean and deduplicate the track catalogue.
2. Select features and define a target in the same ordered feature space.
3. Scale features consistently.
4. Score each track against the target.
5. Sort by score, return k unique track IDs with metadata and score.
6. Inspect results and document limitations.

Avoid building an all-pairs N x N similarity matrix. One mood query only needs one score for each candidate. Do not label raw distances as probabilities or accuracy.

## 6. Preliminary evaluation
Compare top-k overlap (intersection / union for Jaccard), mean absolute energy/valence deviations in original units, unique artist count, runtime and a qualitative review. Deviation measures adherence to the assumed profile, not human mood accuracy. Compare all configurations with identical inputs. For a weighted Euclidean improvement, multiply scaled features by sqrt(weight) on both the target and tracks before measuring distance.
