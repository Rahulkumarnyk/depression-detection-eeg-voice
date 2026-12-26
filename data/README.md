# Local inputs

Use authorized WAV recordings and trusted EEG pickle files compatible with the notebook's array indexing. Never unpickle unknown files. Keep participant data outside the public repository.

Check that `voice_features.csv` and `eeg_features.csv` contain `file_name`. The inner join drops unmatched filenames and can multiply duplicate rows. Check unique IDs and verify that pairs represent the same participant and session using source records. A matching filename alone is not evidence of a valid pair. Without verified pairing, treat the merge only as a coding exercise.
