# Surface Crack Detection – Image Preprocessing & KNN vs. CNN Comparison

A computer vision study evaluating how classical image preprocessing pipelines impact classification performance on concrete surface crack images, comparing **K-Nearest Neighbors (KNN)** and **Convolutional Neural Network (CNN)** models.

🔗 **Interactive Notebook:** [View on Kaggle](https://www.kaggle.com/code/ali04teymur/knn-cnn-surface-crack-detection-comparison)

---

## Project Overview

Automated crack detection on concrete surfaces is a core task in structural health monitoring and industrial quality inspection. While deep learning models (CNNs) learn spatial features directly from raw pixels, classical distance-based classifiers such as **KNN (`KNeighborsClassifier`)** rely heavily on pixel-level contrast, noise suppression, and edge representation.

This project benchmarks **9 distinct preprocessing pipelines** on a balanced subset of the **Surface Crack Detection** dataset (500 positive crack samples and 500 negative intact samples) and evaluates how preprocessing affects classification accuracy alongside a CNN comparison.

---

## Evaluated Preprocessing Pipelines

Using **OpenCV (`cv2`)**, the following image transformations were implemented and compared:

1. **Original (`Orijinal`):** Raw RGB image baseline
2. **Grayscale (`Gri`):** Single-channel luminance conversion
3. **CLAHE:** Contrast Limited Adaptive Histogram Equalization for local contrast enhancement
4. **Gaussian Blur (`Gaussian`):** $3 \times 3$ Gaussian smoothing for high-frequency noise reduction
5. **Sobel Filter (`Sobel`):** Gradient-based directional edge detection
6. **Canny Edge Detection (`Canny`):** Multi-stage gradient edge extraction
7. **CLAHE + Gaussian:** Contrast enhancement followed by smoothing
8. **Gaussian + Canny:** Noise-suppressed edge extraction
9. **Otsu Thresholding + Morphological Closing (`Otsu+Kapama`):** Binary segmentation combined with morphological closing to connect fragmented crack contours

---

## Tech Stack

- **Language:** Python 3
- **Computer Vision & Image Processing:** OpenCV (`cv2`), NumPy
- **Machine Learning & Deep Learning:** scikit-learn (`KNeighborsClassifier`), TensorFlow / Keras (CNN)
- **Data Analysis & Visualization:** Pandas, Matplotlib
- **Environment:** Kaggle Notebooks

---

## Repository Contents

- `knn-cnn-surface-crack-detection-comparison.ipynb` — Complete code, preprocessing pipelines, model training, accuracy metrics, and comparative visualizations.

---

## Author

**Muhammed Ali Teymur**  
Computer Engineering Student — Kırşehir Ahi Evran University  
- Kaggle: [ali04teymur](https://www.kaggle.com/ali04teymur)  
- GitHub: [AliTeymur04](https://github.com/AliTeymur04)
