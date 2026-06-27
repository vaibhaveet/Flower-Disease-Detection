# 🌸 Flower Disease Recognition using Deep Learning

## 📌 Project Overview
This project builds an **end-to-end flower recognition and disease detection system** using deep learning.  
Given an input image, the model predicts:
- **Flower species** (lily, rose, sunflower)
- **Health status** (healthy or diseased)

The system is designed for **quick screening and early disease detection**, reducing reliance on manual inspection.


## ⚙️ Data & Preprocessing
- Image dataset organized by **species** and **health condition**
- Invalid and corrupted images removed
- Images standardized to RGB format and resized
- **Targeted data augmentation** applied only to diseased images to address class imbalance


## 🧠 Modeling Approach
- **Transfer Learning** with a pre-trained **ResNet50V2** backbone
- **Multi-task learning architecture**:
  - Shared CNN feature extractor
  - Two output heads:
    - Species classification (3 classes)
    - Disease detection (2 classes)
- Two-phase training:
  - Frozen backbone training
  - Fine-tuning top layers with a low learning rate


## 📊 Results
- **Species classification accuracy:** ~84%
- **Disease detection accuracy:** ~98%
- Strong recall for diseased class, suitable for screening use cases
- Transfer learning significantly outperformed custom CNN baselines


## 🚀 Deployment
- Model integrated with a **Flask backend**
- Users upload an image via the front-end
- Backend returns predicted species and health status in real time


## 🛠️ Tech Stack
- **Programming Language:** Python  
- **Deep Learning Framework:** TensorFlow / Keras  
- **Image Processing:** OpenCV, Albumentations  
- **Backend / API:** Flask  
- **Visualization:** Matplotlib  
- **Development & Experimentation:** Jupyter Notebook  


## 📌 Key Takeaway
This project demonstrates how **deep learning and transfer learning** can be applied to real-world image classification problems, handling **class imbalance**, enabling **multi-task predictions**, and supporting **deployable ML systems**.
