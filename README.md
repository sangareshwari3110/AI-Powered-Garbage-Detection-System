# 🗑️ AI-Powered Garbage Detection System

An **AI-powered garbage detection system** that uses computer vision and deep learning to detect garbage in real-time from video or camera feeds. The system leverages a trained **YOLO model** to identify waste such as garbage, trash, and garbage bags, helping support smart city cleanliness and automated waste monitoring.

---

## ✨ Features

- 🎥 Camera / video-based garbage detection
- 🧠 **YOLO-based deep learning model** for waste detection
- ♻️ Detects multiple garbage categories (garbage, garbage bags, trash)
- 🎯 Confidence-based filtering for accurate detection
- 📹 Saves processed output video with bounding boxes
- ⚡ Lightweight and easy to run

---

## 🗂️ Project Structure

```
AI-Powered-Garbage-Detection-System/
│
├── garbage.py               # Main garbage detection script
├── garbage.pt               # Trained YOLO model
├── garbage.mp4              # Input video file
├── outputs/
│   └── output.mp4           # Output video with detections
└── README.md                # Project documentation
```

---

## 🛠️ Technologies Used

- **Python 3.x**
- **OpenCV** – video processing & visualization
- **Ultralytics YOLO** – object detection
- **NumPy** – numerical operations

---

## ⚙️ Installation

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/your-username/AI-Powered-Garbage-Detection-System.git
cd AI-Powered-Garbage-Detection-System
```

### 2️⃣ Create Virtual Environment (Recommended)
```bash
python -m venv venv
source venv/bin/activate   # Linux / Mac
venv\Scripts\activate     # Windows
```

### 3️⃣ Install Dependencies
```bash
pip install opencv-python ultralytics numpy
```

> ⚠️ Ensure the trained model file **`garbage.pt`** is present in the project directory.

---

## ▶️ How to Run

```bash
python garbage.py
```

### Notes:
- Update `garbage.mp4` path to use a webcam (`0`) if required
- Detection results are displayed live
- Output video is saved automatically to the **outputs/** folder

---

## 🖼️ Detection Workflow

```
Video Feed → YOLO Garbage Detection → Bounding Box Drawing → Output Video Generation
```

---

## 🚀 Future Enhancements

- Real-time alerts for unattended garbage
- Integration with **smart city dashboards**
- Multi-class waste segregation (plastic, paper, organic)
- CCTV & IP camera integration
- Cloud-based waste monitoring system

---

## 👩‍💻 Author

**Sangareshwari A**  
AI Engineer | Computer Vision | Smart City & Sustainability Systems

---

## ⭐ Support

If you find this project useful, please ⭐ star the repository!

---

## 📜 License

This project is intended for **educational, research, and safety-focused prototyping**.

