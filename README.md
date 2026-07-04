# 🎯 Object Detection with YOLOv8 (Pretrained Model)

## 📌 Project Overview

This project demonstrates real-time object detection on images using the **YOLOv8 Nano (YOLOv8n)** pretrained model from the **Ultralytics** library.

Unlike image classification, which predicts only the object category, object detection identifies **multiple objects**, predicts their **class names**, calculates **confidence scores**, and draws **bounding boxes** around each detected object.

This project uses a pretrained model trained on the **COCO dataset**, so no additional training is required.

---

## 🚀 Features

* Object Detection using YOLOv8
* Pretrained YOLOv8 Nano model
* Detect multiple objects in a single image
* Display object names
* Display confidence scores
* Extract bounding box coordinates
* Save the detected image
* Works inside Kaggle Notebook

---

## 🛠 Technologies Used

* Python
* Ultralytics YOLOv8
* PyTorch
* OpenCV
* Kaggle Notebook

---

## 🧠 Model

**Model:** `yolov8n.pt`

This project uses the **YOLOv8 Nano** pretrained model.

The model has already been trained on the **COCO (Common Objects in Context)** dataset containing 80 object classes, including:

* Person
* Car
* Dog
* Cat
* Bicycle
* Bus
* Chair
* Laptop
* Bottle
* Cell Phone

No custom training was performed.

---

## 📂 Workflow

```text
Input Image
      │
      ▼
Pretrained YOLOv8 Model
      │
      ▼
Object Detection
      │
      ├── Object Class
      ├── Confidence Score
      ├── Bounding Box
      ▼
Annotated Output Image
```

---

## 📊 Output

For every detected object, the model provides:

* Object Name
* Confidence Score
* Bounding Box Coordinates

Example:

```text
Object : Person
Confidence : 0.98
Coordinates : (120, 60, 300, 420)

Object : Dog
Confidence : 0.95
Coordinates : (350, 140, 520, 400)
```

---

## 📁 Project Structure

```text
YOLOv8-Object-Detection/
│
├── YOLOv8_Object_Detection.ipynb
├── README.md
├── input_images/
├── output_images/
└── requirements.txt
```

---

## ▶️ How to Run

1. Open the notebook in Kaggle.
2. Install the Ultralytics package.
3. Load the pretrained `yolov8n.pt` model.
4. Upload an image.
5. Run object detection.
6. View and save the output image.

---

## 📖 Concepts Learned

* Object Detection
* Bounding Boxes
* Confidence Score
* Class Prediction
* COCO Dataset
* Pretrained Models
* YOLOv8 Inference

---

## 📌 Future Improvements

* Object detection on videos
* Real-time webcam detection
* Vehicle counting
* People counting
* Helmet detection
* Face detection
* Custom YOLO model training

---

## 👨‍💻 Author

**Mudassar**

This project was developed as part of my Computer Vision learning journey using YOLOv8 and Kaggle.
