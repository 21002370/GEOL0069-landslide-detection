# Data folder

The raw Landslide4Sense dataset is not included in this repository because of file size.

The notebook downloads the Landslide4Sense training data directly and extracts a smaller working subset for the assignment.

Expected local structure after running the notebook:

```text
data/
├── raw/
│   └── TrainData_subset_500/
│       └── TrainData/
│           ├── img/
│           └── mask/
└── processed/
```

Only code, figures and metrics are included in the GitHub repository.