# 🍔 Food-101 Image Classification

A deep learning project that classifies food images into multiple categories using **transfer learning** with **MobileNetV2**. The model takes an image of a dish and predicts which type of food it is.

---

## 📋 Overview

This project tackles the challenge of automatically recognizing food from images — a well-known computer vision problem with real-world applications in calorie-tracking apps, restaurant platforms, and smart ordering systems.

Built on the **Food-101 dataset** (101 food categories), the model leverages a pre-trained MobileNetV2 backbone to achieve solid classification performance with efficient training.

**Achieved accuracy: ~63%**

---

## 🎯 Problem Statement

Food image classification is challenging because:
- Many dishes look visually similar (e.g. different salads or pastries)
- The same dish appears under varying lighting, angles, and presentations
- A large number of categories (101) makes accurate classification harder

---

## 🛠️ Tech Stack

| Category | Tools |
|----------|-------|
| Language | Python |
| Deep Learning | TensorFlow, Keras |
| Pre-trained Model | MobileNetV2 |
| Technique | Transfer Learning |
| Data | TensorFlow Datasets (Food-101) |
| Utilities | NumPy, Matplotlib |

---

## 🔄 Workflow

1. **Environment & Libraries** — Imported core libraries (`os`, `NumPy`, `Matplotlib`) and deep learning frameworks (`TensorFlow`, `Keras`).

2. **Data Loading** — Loaded the Food-101 dataset using `tensorflow_datasets (tfds)`.

3. **Preprocessing** — Resized images to match MobileNetV2 input dimensions, normalized pixel values, and split data into training and test sets.

4. **Model Building (Transfer Learning)** — Used a pre-trained **MobileNetV2** as a feature extractor and added custom classification layers on top to specialize in food categories.

5. **Training** — Trained the model while monitoring accuracy and loss across epochs.

6. **Evaluation** — Evaluated on the test set, reaching **~63% accuracy**.

---

## 💡 Why MobileNetV2?

- **Lightweight & fast** — designed for mobile and resource-constrained devices, making it practical for real-world deployment
- **Efficient** — fewer parameters than heavier models like ResNet or VGG, with strong performance
- **Transfer-learning friendly** — delivers good results with shorter training time

---

## 📊 Results

The model achieved **~63% accuracy** across 101 food categories.

This is a meaningful result given that:
- Random guessing across 101 classes would yield under 1% accuracy
- Food-101 is a notoriously challenging benchmark, even for researchers, due to high inter-class similarity and noisy images

---

## 🚀 Future Improvements

- **Fine-tuning** the upper layers of MobileNetV2 on the food data
- **Data augmentation** (rotation, flipping, brightness shifts) to improve generalization
- Experimenting with stronger architectures like **EfficientNet**
- Increasing training epochs with **early stopping**

---

## 📁 Repository Structure
