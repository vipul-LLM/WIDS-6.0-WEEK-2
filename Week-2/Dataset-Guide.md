# Dataset and preprocessing

Continue using the [Spotify Tracks Dataset](https://huggingface.co/datasets/maharshipandya/spotify-tracks-dataset), also on [Kaggle](https://www.kaggle.com/datasets/maharshipandya/-spotify-tracks-dataset). Review source terms before use or redistribution. Do not commit raw or cleaned data files.

Use your Week 1 audit and cleaning decisions. The starter's minimum cleaning is a reproducible fallback, not the only acceptable strategy.

| Column | Role |
|---|---|
| track_id | Unique recommendation identifier |
| track_name, artists, track_genre | Result metadata |
| energy, valence | Baseline mood coordinates; bounded 0–1 |
| danceability, acousticness | Optional additional bounded features |
| instrumentalness | Optional bounded feature |
| tempo, loudness | Optional features in BPM and dB; require sensible scaling |
| popularity | Optional popularity comparator, not a mood measurement |

Record rows before/after cleaning; convert chosen features to numeric, handle missing/infinite/out-of-range values, inspect duplicates and preserve original data. Duplicated track IDs may carry multiple genre labels; state how you retain or lose that information.

For fair comparisons, use the same candidate pool, queries and k. Fit scaling on the candidate/reference data and transform both tracks and targets with the same fitted scaler. If you introduce a held-out evaluation in Week 3, fit preprocessing only on the training/reference split.

There are no verified mood labels, listener preferences or audio files. Genre is metadata, not mood ground truth.
