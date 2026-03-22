# Facial Recognition using FaceNet

This project implements a **facial recognition system** based on the FaceNet architecture, using deep learning techniques to generate face embeddings and perform identity matching.

---

## 📌 Overview

The system detects faces, extracts **128-dimensional embeddings**, and performs:

* **Face Verification (1:1)** → Check if two faces belong to the same person
* **Face Identification (1:N)** → Identify a person from a database

The goal is to map faces into a feature space where:

* Same person → embeddings are close
* Different people → embeddings are far apart

---

## 🧠 Key Concepts

### 🔹 FaceNet

* Deep learning model for face recognition
* Outputs a **128-D embedding vector**
* Uses **Triplet Loss** for training

### 🔹 Triplet Loss

* Anchor (A): Image of a person
* Positive (P): Same person
* Negative (N): Different person

Objective:

```
Distance(A, P) < Distance(A, N)
```

---

## ⚙️ Pipeline

1. **Face Detection**

   * Detect faces using MTCNN / MediaPipe
   * Crop and align faces

2. **Preprocessing**

   * Resize to 160×160
   * Normalize pixel values

3. **Embedding Generation**

   * CNN model extracts 128-D feature vectors

4. **Face Matching**

   * Compare embeddings using:

     * Euclidean distance
     * Cosine similarity

5. **Recognition**

   * Verification (same/different)
   * Identification (who is the person)

---

## 📊 Features

* Face detection and alignment
* Embedding-based recognition
* Distance-based matching
* Scalable to real-time applications

---

## 📂 Dataset

* Custom dataset / LFW dataset (depending on implementation)
* Multiple images per person for better embedding learning

---

## 📈 Evaluation

* Verification Accuracy
* Identification Accuracy
* Distance threshold tuning

---

## ⚠️ Limitations

* Simplified FaceNet model (not full Inception-ResNet)
* Limited dataset size
* No large-scale training (like production systems)

---

## 🛠️ Technologies Used

* Python
* TensorFlow / Keras
* NumPy
* OpenCV
* MTCNN / MediaPipe

---

## 🚀 Future Improvements

* Implement full FaceNet (Inception-ResNet)
* Use larger datasets (VGGFace2)
* Add real-time webcam recognition
* Improve accuracy using better triplet mining

---

## 👨‍💻 Author

Rahul Mandal

---

## ⭐ If you like this project

Give it a ⭐ on GitHub!
