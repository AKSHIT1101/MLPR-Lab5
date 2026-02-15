# Face Detection and Distance-Based Classification

## Overview

This project demonstrates face detection and distance-based classification using K-Means clustering. Faces are detected from a group image, features are extracted using HSV color space, and clustering is performed based on Hue and Saturation values. A template image is then classified into one of the learned clusters.

---

## Aim

- Detect faces using Haar Cascade.
- Extract Hue and Saturation features.
- Cluster faces using K-Means.
- Classify a new template image.
- Visualize clustering results.

---

## Methodology

### 1. Face Detection

Faces were detected using OpenCV’s Haar Cascade classifier.

**Faculty Image (Detected Faces):**

![Faculty Face Detection](faculty_detected.png)

**Template Image – Dr. Shashi Tharoor (Detected Face):**

![Template Face Detection](shashi_tharoor_detected.png)

---

### 2. Feature Extraction and Clustering

Each detected face was converted to HSV color space.  
Mean Hue and Saturation values were extracted and used for K-Means clustering (k = 2).

**Cluster Visualization:**

![Graph 1](graph1.png)

**Graph 2: Cluster Separation**

![Graph 2](graph2.png)

**Graph 3: Clusters with Centroids**

![Graph 3](graph3.png)

**Graph 4: Template Classification Result**

![Graph 4](graph4.png)

---

## Key Findings

- K-Means grouped faces based on color similarity.
- The template image was successfully assigned to a cluster.
- Model performance depends on feature selection and choice of K.

---

## Conclusion

This project demonstrates the fundamentals of distance-based classification using K-Means clustering. While HSV-based features provide basic clustering capability, real-world face recognition systems require more advanced feature extraction techniques.