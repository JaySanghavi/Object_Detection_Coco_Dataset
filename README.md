# Object Detection and Tracking using COCO Dataset

## Overview

This project demonstrates how deep learning can be used to detect objects in images using the **COCO (Common Objects in Context) dataset**. Object detection is a fundamental computer vision task where a model identifies and localizes objects within an image by predicting bounding boxes and class labels.

The COCO dataset is widely used in computer vision research because it contains complex real-world scenes with multiple objects per image. It includes over **300,000 images and millions of labeled object instances across many categories**, making it a standard benchmark for object detection systems.

The implementation is provided through two Jupyter notebooks that demonstrate the workflow for training and testing object detection models.

---

## Project Workflow

The project follows the typical object detection pipeline:

```
Dataset (COCO)
      ↓
Image Preprocessing
      ↓
Feature Extraction
      ↓
Deep Learning Model
      ↓
Object Detection
      ↓
Bounding Box Prediction
      ↓
Bounding Box for Tracking
```

---

## Repository Structure

```
Object_Detection_Coco_Dataset/
│
├── Object_Detection_1.ipynb   # Training and dataset preparation
├── Object_Tracking.ipynb   # Model testing and visualization
└── README.md
```

---

## Notebook Structure

### 1. Object Detection Training

The first notebook focuses on preparing the COCO dataset and training the object detection model.

Typical steps include:

- Loading COCO dataset annotations
- Preprocessing images
- Preparing training data
- Configuring the deep learning model
- Training the object detection network
- Object tracking

---

### 2. Model Testing and Visualization

The second notebook demonstrates how to evaluate the trained model.

Key tasks include:

- Loading trained model weights
- Running inference on sample images
- Detecting objects within images
- Visualizing bounding boxes and predicted labels

The results display detected objects along with bounding boxes around them. It also tracks the object and model determines action and type of object.

---

## Technologies Used

- Python  
- Jupyter Notebook  
- NumPy  
- OpenCV  
- Deep Learning frameworks (TensorFlow / PyTorch)

---

## Installation

Install the required libraries:

```bash
pip install numpy opencv-python matplotlib torch torchvision
```

---

## Running the Project

Clone the repository:

```bash
git clone https://github.com/JaySanghavi/Object_Detection_Coco_Dataset.git
cd Object_Detection_Coco_Dataset
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open the notebooks and run them sequentially.

---

## Example Output

**Input image**

```
Image containing multiple objects
```

**Output**

```
Detected objects with bounding boxes and class labels
```

Example detections:

- Person → bounding box  
- Car → bounding box  
- Dog → bounding box  

Example Tracking:

- Person → Continuous bounding box for tracking in real time
- Car → Continuous bounding box for tracking in real time
- Dog → Continuous bounding box for tracking in real time 

---

## Applications

Object detection and tracking systems are widely used in:

- Autonomous vehicles  
- Surveillance systems  
- Retail analytics  
- Robotics  
- Image search and indexing  

---

## Future Improvements

Possible improvements include:

- Training advanced detection models such as **YOLO** or **Faster R-CNN**
- Improving accuracy using larger datasets
- Real-time object detection for video streams
- Deploying models using APIs or edge devices

---

## Author

Jay Sanghavi

GitHub: https://github.com/JaySanghavi