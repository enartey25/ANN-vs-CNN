<!-- readme-art:start -->
<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/hero-dark.svg">
  <img src="assets/readme/hero-light.svg" width="100%" alt="ANN vs CNN: A dense network and a convolutional network go head to head on handwritten digits. The CNN wins.">
</picture>

<img src="https://img.shields.io/badge/status-notebook-2dd4bf?style=for-the-badge&labelColor=0a1416" alt="status: notebook"> <img src="https://img.shields.io/badge/framework-TensorFlow%20%2F%20Keras-2dd4bf?style=for-the-badge&labelColor=0a1416" alt="framework: TensorFlow / Keras">

</div>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/stats-dark.svg">
  <img src="assets/readme/stats-light.svg" width="100%" alt="0.9583 CNN test accuracy; 0.9278 ANN test accuracy; 10 digit classes">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/flow-dark.svg">
  <img src="assets/readme/flow-light.svg" width="100%" alt="How it works: Load → ANN → CNN → Compare">
</picture>

<p align="center"><img src="https://skillicons.dev/icons?i=python,tensorflow,sklearn&theme=dark" alt="Built with: python, tensorflow, sklearn"></p>
<!-- readme-art:end -->

## About

Does a convolutional network beat a plain dense network on small images? Both are trained on scikit-learn's `load_digits` (8×8 handwritten digits) in TensorFlow/Keras and compared on the same test set.

## Results

| Model | Architecture | Test accuracy |
|---|---|---|
| ANN | Dense 16 → 16 → 10 | 0.9278 |
| CNN | Conv2D → Dense 16 → 16 → 10 | **0.9583** |

The CNN wins because its filters learn local spatial patterns, such as strokes and loops, that a flattened dense input cannot see.

## Run it

Open `ANN_vs_CNN.ipynb` and run all cells. Requires `tensorflow` and `scikit-learn`.
