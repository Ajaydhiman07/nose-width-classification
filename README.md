# Nose Width Classification using MediaPipe FaceMesh

This project classifies nose shape into **Narrow**, **Medium**, or **Wide** using the Nasal Index (NI).  
Facial landmarks are extracted using **MediaPipe FaceMesh**, and the output image is annotated with:

- Nose landmark points  
- Measurement lines  
- NH (Nasal Height)  
- NB (Nasal Breadth)  
- Nasal Index (NI)  
- Final classification label over the image  

---

## 🔧 Requirements

### Python Version
- Python **3.10+** is recommended

### Install Dependencies

```bash
pip install opencv-python mediapipe
```

Or install using:

```bash
pip install -r requirements.txt
```

---

## 🚀 How to Run (Single Image Example)

```python
from classify import classify_nose_width

image_path = "your_image.jpg"      # Path to input image
annotated, nose_type, NI = classify_nose_width(image_path)

print("Prediction:", nose_type)
print("Nasal Index:", NI)

# Save annotated output image
cv2.imwrite("output.jpg", annotated)
```

---

## 📊 Classification Thresholds

The classification is based on the Nasal Index (NI):

```
NI < 81        → NARROW  
81 ≤ NI ≤ 84   → MEDIUM  
NI > 84        → WIDE
```

These values can be fine-tuned depending on your dataset or anthropometric study requirements.

---

## 🧠 How It Works

1. MediaPipe FaceMesh detects 468 facial landmarks.  
2. Four specific nasal landmarks are used:
   - Nasion (LM 6)
   - Subnasale (LM 2)
   - Left Alare (LM 219)
   - Right Alare (LM 439)
3. Nasal Height (NH) and Nasal Breadth (NB) are measured directly from pixel distances.
4. Nasal Index (NI) is computed:

```
NI = (NB / NH) × 100
```

5. The image is annotated with lines, points, and classification labels.

---

## 📦 Output

The output includes:

- Fully annotated image (landmarks + lines + NI + classification)
- Classification label: **Narrow**, **Medium**, or **Wide**
- Numerical NI value

Sample output stored as:

```
output.jpg
```

---

## ✨ Author

**Ajay Kumar**  
2025

