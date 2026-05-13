
# Environmental Cost Assessment

## Computational setup

This project was developed in Google Colab using a lightweight machine learning workflow. The main model is a Random Forest classifier trained on a subset of the Landslide4Sense dataset.

The training time for the Random Forest model was approximately 165.29 seconds.

## Why the computational cost is low

The project does not train a large foundation model or a large deep learning architecture. Instead, it uses:

- A subset of the full training dataset
- Engineered spectral and topographic features
- A Random Forest classifier
- CPU-based training
- Short training time

This makes the workflow computationally efficient and suitable for a course-scale AI for Earth Observation project.

## Approximate energy estimate

A rough energy estimate can be made using:

Energy = power demand × runtime

Assuming an approximate CPU/cloud notebook power demand of 50 W during model training:

- Power demand: 50 W = 0.05 kW
- Training time: 165.29 seconds = 0.045913 hours
- Estimated training energy: 0.00229566 kWh

This is a very small amount of energy compared with large deep learning models that may require GPU training for many hours or days.

## Wider environmental reflection

Although the model training itself has low environmental cost, AI for Earth Observation still has environmental impacts. These include cloud storage, repeated data downloads, remote server use and the production of satellite datasets.

If this workflow were scaled to national or global landslide monitoring, the computational and storage demands would increase. Higher-resolution imagery and deep learning segmentation models may improve accuracy, but they would also increase energy demand and carbon emissions.

## Mitigation strategies

The environmental cost can be reduced by:

- Reusing existing open datasets
- Avoiding unnecessary repeated downloads
- Starting with lightweight baseline models
- Saving intermediate outputs
- Using small test subsets during development
- Only scaling up after the workflow has been validated

Overall, this project prioritises a lightweight and reproducible approach rather than computationally expensive model training.
