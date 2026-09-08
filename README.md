# 🔥 Wild Fire Detection

A real-time forest fire and smoke detection system using deep learning and computer vision.

## 📌 About the Project

Wild Fire is an AI-powered forest fire detection system designed to identify fire and smoke from images, videos, and live webcam feeds.

The project uses the YOLOv8 object detection model to detect fire and smoke and provides a web-based dashboard for monitoring detected fires.

## ✨ Features

- 🔥 Fire detection
- 💨 Smoke detection
- 📷 Image detection
- 🎥 Video detection
- 📹 Real-time webcam detection
- 📊 Detection dashboard
- 📈 Fire detection statistics
- 🔔 Telegram notifications
- 🚨 Loud alarm for detected fire
- 🌐 Flask-based web interface

## 🛠️ Technologies Used

- Python
- YOLOv8
- Ultralytics
- OpenCV
- Flask
- NumPy
- Pandas
- PyTorch

## 🧠 Model

The system uses **YOLOv8** for object detection.

The model was trained to detect:

- Fire
- Smoke

The dataset used for training is **D-Fire**, containing more than 21,000 images in YOLO format.


## 🚀 How to Run
1. Clone the repository
git clone https://github.com/YOUR-USERNAME/forest-fire.git
cd forest-fire
2. Install dependencies
pip install -r requirements.txt
3. Run the application
python app.py
4. Open the application

Open the local Flask server in your browser.

## 📊 Applications

This system can be used for:

Forest fire monitoring
Early fire detection
Surveillance systems
Disaster management
Remote fire monitoring
## 🔮 Future Improvements
Integration with weather data
Improved detection accuracy
GPS-based fire location
Mobile application
Cloud deployment
Automated emergency response\

## 👩‍💻 Developed By
Syeda Mariya
Information Science Engineering | 2026

## 🏗️ Project Structure

```text
Wild-Fire/
│
├── weights/
│   └── best.pt
│
├── templates/
├── static/
├── app.py
├── requirements.txt
└── README.md



