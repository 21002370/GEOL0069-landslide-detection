
# A Lightweight Geohazard Mapping Pipeline for Landslide Detection Using Sentinel-2, DEM and Machine Learning

## Project overview

This project develops an AI for Earth Observation workflow for landslide detection using multispectral satellite imagery, terrain information and machine learning. The project uses the Landslide4Sense dataset, which combines Sentinel-2 optical bands, DEM-derived topographic variables and pixel-level landslide masks.

The aim is to build a lightweight, reproducible and interpretable geohazard mapping pipeline. Instead of training a large foundation model, this project focuses on a smaller and lower-cost machine learning approach that can be explained clearly and applied to landslide screening tasks.

The final workflow uses Sentinel-2 spectral bands, DEM, slope and derived spectral indices to train a Random Forest classifier. The model predicts landslide and non-landslide pixels and is evaluated using precision, recall, F1 score and Intersection over Union.

---

## Environmental problem

Landslides are common geohazards in mountainous regions. They can damage roads, buildings, pipelines and other infrastructure, and they may cause major disruption after heavy rainfall, earthquakes or rapid land-use change.

Traditional landslide mapping often relies on field surveys or manual image interpretation. These methods can be accurate, but they are also time-consuming, dangerous in unstable terrain and difficult to apply rapidly over large areas.

Earth Observation data provide a scalable way to observe landslide-affected landscapes. Optical satellite data can capture changes in vegetation, bare soil and surface disturbance, while DEM-derived variables such as slope and elevation help describe the terrain conditions associated with landslide occurrence. Machine learning can combine these spectral and topographic variables to support semi-automated landslide detection.

This project therefore addresses the following question:

**Can a lightweight machine learning workflow using Sentinel-2, DEM and slope data detect landslide-affected pixels in a reproducible and computationally efficient way?**

---

## Dataset

This project uses the **Landslide4Sense** dataset.

Each image patch contains 14 input bands:

- Sentinel-2 multispectral bands B1–B12
- Slope layer
- DEM layer

Each corresponding mask is a binary pixel-level label:

| Value | Class |
|---:|---|
| 0 | Non-landslide |
| 1 | Landslide |

For this course-scale project, a subset of the training data was used to reduce storage and computational cost. The dataset was split at patch level into training and testing subsets, rather than randomly mixing pixels from the same patch. This avoids overly optimistic results caused by spatially similar neighbouring pixels appearing in both training and testing data.

The raw dataset is not included in this GitHub repository because of file size. The notebook downloads the data and extracts a smaller working subset.

---

## AI for Earth Observation workflow

The workflow combines remote sensing preprocessing, feature engineering, machine learning classification and model evaluation.

![AI/EO workflow](outputs/figures/figure_06_ai_eo_workflow.png)

The main processing steps are:

1. Load Landslide4Sense image and mask files.
2. Visualise RGB, false-colour, DEM, slope and landslide labels.
3. Calculate spectral indices including NDVI, NBR, NDWI and BSI.
4. Construct a feature stack using Sentinel-2 bands, terrain data and spectral indices.
5. Use balanced pixel sampling to reduce class imbalance.
6. Train a Random Forest classifier.
7. Predict landslide masks for unseen test patches.
8. Evaluate the model using precision, recall, F1 score and IoU.
9. Tune the landslide probability threshold to reduce false positives.

---

## Repository structure

```text
GEOL0069_landslide_detection/
│
├── README.md
├── requirements.txt
│
├── notebooks/
│   └── project_landslide_detection.ipynb
│
├── docs/
│   └── environmental_cost.md
│
├── outputs/
│   ├── figures/
│   │   ├── figure_01_input_data_example.png
│   │   ├── figure_02_spectral_indices.png
│   │   ├── figure_03_feature_importance.png
│   │   ├── figure_04_confusion_matrix.png
│   │   ├── figure_05_prediction_examples.png
│   │   ├── figure_06_ai_eo_workflow.png
│   │   ├── figure_07_threshold_tuning.png
│   │   └── figure_08_prediction_examples_thresholded.png
│   │
│   ├── metrics/
│   │   ├── random_forest_metrics.csv
│   │   ├── random_forest_feature_importance.csv
│   │   └── random_forest_threshold_tuning.csv
│   │
│   └── predictions/
│
└── video/
```

---

## Methods

### 1. Input visualisation

The first stage visualises the input data to check whether the image, terrain variables and landslide mask are being read correctly.

The RGB image shows the optical satellite view. The SWIR-NIR-Red false-colour image highlights differences in vegetation, bare ground and disturbed surfaces. DEM and slope provide terrain information, while the ground truth mask shows the labelled landslide pixels.

![Input data example](outputs/figures/figure_01_input_data_example.png)

---

### 2. Spectral index calculation

Several spectral indices were calculated to support landslide detection:

| Index | Formula | Relevance |
|---|---|---|
| NDVI | `(NIR - Red) / (NIR + Red)` | Vegetation condition and vegetation loss |
| NBR | `(NIR - SWIR2) / (NIR + SWIR2)` | Surface disturbance and bare ground |
| NDWI | `(Green - NIR) / (Green + NIR)` | Moisture and water-related effects |
| BSI | `((SWIR1 + Red) - (NIR + Blue)) / ((SWIR1 + Red) + (NIR + Blue))` | Bare soil and exposed surfaces |

These indices are useful because landslides often remove vegetation and expose fresh soil or rock. The model therefore uses both the original bands and derived indices.

![Spectral indices](outputs/figures/figure_02_spectral_indices.png)

---

### 3. Feature stack construction

The final feature stack includes:

- Sentinel-2 B1–B12
- Slope
- DEM
- NDVI
- NBR
- NDWI
- BSI

This gives the model both spectral information and topographic context.

---

### 4. Balanced pixel sampling

Landslide pixels are much less common than non-landslide pixels. If all pixels were used directly, the model could become biased toward predicting non-landslide everywhere.

To reduce this problem, balanced pixel sampling was used. For each training patch, landslide pixels were sampled together with a controlled number of non-landslide pixels. This allowed the Random Forest model to learn from both classes more effectively.

---

### 5. Random Forest classifier

A Random Forest classifier was used as the main model. This model was chosen because it is:

- Lightweight
- Fast to train
- Interpretable
- Suitable for tabular pixel-level features
- Able to provide feature importance values

This is appropriate for a course-scale AI4EO project because the model can be trained quickly without requiring a GPU or a large deep learning architecture.

---

## Model results

### Feature importance

The Random Forest feature importance plot shows that the model relies strongly on BSI, NBR, NDVI and visible/SWIR bands.

![Feature importance](outputs/figures/figure_03_feature_importance.png)

This result is physically reasonable. Landslides often expose bare soil and disturb vegetation, so indices related to bare ground and vegetation condition are expected to be important. The strong importance of BSI, NBR and NDVI suggests that the model is using meaningful remote sensing information rather than random noise.

---

### Default Random Forest performance

The default Random Forest prediction used the standard classification threshold. In this initial setup, the model achieved high recall but also produced many false positives.

| Metric | Value |
|---|---:|
| Precision | 0.373 |
| Recall | 0.900 |
| F1 score | 0.527 |
| IoU | 0.358 |

The confusion matrix shows that the model detected most landslide pixels, but it also classified some non-landslide pixels as landslide.

![Confusion matrix](outputs/figures/figure_04_confusion_matrix.png)

This means the default model works well as a rapid screening tool, because it captures many potential landslide pixels. However, the number of false positives means that the raw prediction should not be treated as a final operational landslide inventory.

---

### Default prediction examples

The default prediction examples show the initial Random Forest output before threshold adjustment.

![Default prediction examples](outputs/figures/figure_05_prediction_examples.png)

The default output tends to over-predict landslide areas in some patches. This is especially visible in areas with bare ground, exposed surfaces or strong spectral contrast. This behaviour is expected in a lightweight baseline model because landslides can be spectrally similar to other disturbed or unvegetated surfaces.

---

## Probability threshold tuning

To improve the balance between precision and recall, a probability threshold tuning step was added.

Instead of using the default class prediction, the Random Forest landslide probability was thresholded at different values:

- 0.50
- 0.60
- 0.70
- 0.80
- 0.90

![Threshold tuning](outputs/figures/figure_07_threshold_tuning.png)

The results show a clear trade-off:

- Lower thresholds give higher recall but more false positives.
- Higher thresholds give higher precision but lower recall.
- The F1 score and IoU improved as the threshold increased.
- A threshold of **0.90** gave the best overall F1 score in this experiment.

The final threshold-adjusted output therefore uses:

```text
Best threshold = 0.90
```

Final threshold-adjusted performance:

| Metric | Value |
|---|---:|
| Precision | 0.703 |
| Recall | 0.617 |
| F1 score | 0.657 |
| IoU | 0.490 |

---

## Final threshold-adjusted prediction

The final prediction examples use a landslide probability threshold of 0.90.

![Threshold-adjusted prediction examples](outputs/figures/figure_08_prediction_examples_thresholded.png)

Compared with the default prediction, the threshold-adjusted output is more conservative and contains fewer false positives. Some small landslide areas are missed, but the output is cleaner and more suitable for identifying high-confidence landslide pixels.

This demonstrates why threshold selection is important in geohazard mapping. In an emergency screening context, a lower threshold may be useful because it captures more possible landslides. For a cleaner inventory-style map, a higher threshold may be preferred because it reduces false detections.

---

## Discussion

The results show that a lightweight Random Forest model can detect many landslide-affected pixels using Sentinel-2, DEM, slope and spectral index features. The feature importance results suggest that the model uses meaningful landslide-related variables, especially bare soil and vegetation disturbance indicators.

However, the model also highlights an important challenge in landslide detection: landslide surfaces can be confused with other exposed or disturbed terrain. Bare ground, river channels, cloud edges, shadows, agricultural surfaces or rock outcrops may have similar spectral characteristics to landslides.

The threshold tuning step improved the final result by reducing false positives. This makes the output more useful as a high-confidence screening product. However, the model should still be treated as a decision-support tool rather than a fully automatic landslide inventory.

For operational use, the workflow would need:

- More training data from different regions
- Independent validation on georeferenced landslide events
- Post-processing to remove small noisy predictions
- Comparison with expert-mapped inventories
- Testing under different vegetation, climate and terrain conditions

---

## Limitations

This project has several limitations.

First, the workflow uses image patches from a benchmark dataset rather than one continuous georeferenced landslide event. This means the results are suitable for patch-level landslide detection but not yet for direct operational WebGIS deployment.

Second, the model is based on optical imagery. Cloud, shadow, vegetation cover and image quality can affect performance.

Third, the Random Forest model treats each sampled pixel mainly as a feature vector. It does not fully learn spatial shape, texture or landslide morphology in the same way that a segmentation CNN or U-Net could.

Fourth, the training subset was limited to reduce storage and computational cost. A larger training set may improve generalisation, but it would also increase runtime and environmental cost.

Finally, the results depend on the chosen probability threshold. A threshold of 0.90 gave the best F1 score in this experiment, but a different threshold might be selected for different practical purposes.

---

## Environmental cost assessment

This project deliberately uses a lightweight machine learning model rather than a large deep learning architecture. The main model is a Random Forest trained on a subset of the Landslide4Sense data.

This keeps the computational cost low because:

- The model trains quickly.
- No large GPU training is required.
- The workflow uses a limited dataset subset.
- Intermediate outputs are saved to avoid repeated computation.
- The approach is reproducible in Google Colab.

A detailed environmental cost assessment is provided in:

```text
docs/environmental_cost.md
```

Overall, the project prioritises a lower-cost and interpretable AI4EO workflow. This is important because Earth Observation projects can become computationally expensive when scaled to national or global monitoring, especially if deep learning models and high-resolution imagery are used.

---

## How to run the project

### 1. Open the notebook

Open the notebook in Google Colab:

```text
notebooks/project_landslide_detection.ipynb
```

### 2. Mount Google Drive

The notebook mounts Google Drive using:

```python
from google.colab import drive
drive.mount('/content/drive')
```

### 3. Install dependencies

The required Python packages are listed in `requirements.txt`.

Main packages include:

```text
numpy
pandas
matplotlib
h5py
scikit-learn
scikit-image
tqdm
tensorflow
```

### 4. Download and extract the dataset

The notebook downloads the Landslide4Sense training data and extracts a smaller subset for this assignment.

The full raw dataset is not stored in this repository because of file size.

### 5. Run all cells

Run the notebook cells in order. Outputs will be saved to:

```text
outputs/figures/
outputs/metrics/
outputs/predictions/
```

---

## Video explanation

A video explanation of the code, workflow and results is available here:

```text
[(https://youtu.be/PG7lxOYiWqg)]
```

The video explains:

1. The landslide detection problem
2. The Landslide4Sense dataset
3. The AI/EO workflow
4. Feature engineering and spectral indices
5. Random Forest training
6. Model evaluation
7. Probability threshold tuning
8. Environmental cost and limitations

---

## Conclusion

This project demonstrates a lightweight AI for Earth Observation workflow for landslide detection. By combining Sentinel-2 bands, DEM, slope and spectral indices with a Random Forest classifier, the workflow can identify high-confidence landslide pixels in benchmark image patches.

The model achieved high recall at the default threshold but initially over-predicted landslide areas. Probability threshold tuning improved the balance between precision and recall, with a threshold of 0.90 selected for the final output.

The project shows that even a relatively simple and interpretable machine learning model can provide useful geohazard screening results when combined with appropriate remote sensing features. At the same time, the limitations show that expert validation, post-processing and larger-scale testing would be needed before operational use.

---

## References

Breiman, L. (2001) ‘Random Forests’, *Machine Learning*, 45, pp. 5–32. doi:10.1023/A:1010933404324.

Drusch, M., Del Bello, U., Carlier, S., Colin, O., Fernandez, V., Gascon, F., Hoersch, B., Isola, C., Laberinti, P., Martimort, P. and Meygret, A. (2012) ‘Sentinel-2: ESA’s Optical High-Resolution Mission for GMES Operational Services’, *Remote Sensing of Environment*, 120, pp. 25–36. doi:10.1016/j.rse.2011.11.026.

Ghorbanzadeh, O., Xu, Y., Ghamisi, P., Kopp, M. and Kreil, D. (2022) ‘Landslide4Sense: Reference Benchmark Data and Deep Learning Models for Landslide Detection’. arXiv:2206.00515.

Rouse, J.W., Haas, R.H., Schell, J.A. and Deering, D.W. (1974) ‘Monitoring vegetation systems in the Great Plains with ERTS’, *Third Earth Resources Technology Satellite-1 Symposium*, NASA SP-351, pp. 309–317.

Landslide4Sense Project Team (2022) *Landslide4Sense 2022: Data description and benchmark materials*. Available via the official Landslide4Sense repository.

GEOL0069 AI for Earth Observation course materials, University College London.
