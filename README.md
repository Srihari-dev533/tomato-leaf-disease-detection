# 🍅 AI-Powered Tomato Leaf Disease Detection System

An AI-powered web application that detects tomato leaf diseases using Deep Learning. The system uses a two-stage classification approach with CNN and EfficientNet-B0 models to identify tomato leaves and classify their diseases.

## 🌐 Live Demo

**Website:** https://tomato-leaf-disease-detection-navy.vercel.app/

**GitHub Repository:** https://github.com/Srihari-dev533/tomato-leaf-disease-detection

## 📌 Project Overview

Tomato plants are affected by several leaf diseases that can reduce crop quality and agricultural productivity.

This project provides an automated solution for identifying tomato leaf diseases by uploading a leaf image. The trained deep learning models analyze the image and predict the disease category.

The application also provides voice assistance in Telugu and Tamil.

## ✨ Features

- Tomato leaf image upload.
- Automatic tomato and non-tomato classification.
- Tomato leaf disease detection.
- Two-stage deep learning architecture.
- CNN-based Stage 1 classification.
- EfficientNet-B0-based Stage 2 classification.
- Disease prediction with confidence score.
- Telugu and Tamil voice assistance.
- Web-based user interface.
- Online deployment.

## 🧠 Deep Learning Architecture

The system follows a two-stage classification approach.

**Stage 1: Tomato Leaf Detection**

A CNN model identifies whether the uploaded image contains a tomato leaf or a non-tomato leaf.

**Stage 2: Disease Classification**

If the image is identified as a tomato leaf, EfficientNet-B0 classifies the corresponding disease category.

**Workflow:**

Image Upload → Image Preprocessing → CNN Classification → Tomato / Non-Tomato → EfficientNet-B0 → Disease Prediction → Result Display

## 🛠️ Technologies Used

### Frontend
- Next.js
- React.js
- TypeScript
- Tailwind CSS

### Backend
- Python
- FastAPI
- Uvicorn

### Deep Learning
- PyTorch
- Torchvision
- CNN
- EfficientNet-B0
- Image Processing
- Pillow

### Voice Assistance
- Edge TTS

### Deployment and Version Control
- Git
- GitHub
- Vercel
- Render

## 📂 Project Structure

```text
AI-Powered-Tomato-Leaf-Disease-Detection-System/
│
├── frontend/
│   ├── app/
│   ├── components/
│   ├── public/
│   └── package.json
│
├── ml_service/
│   ├── app/
│   │   ├── main.py
│   │   ├── predictor.py
│   │   ├── model_loader.py
│   │   └── tts.py
│   └── requirements.txt
│
├── Models/
│   └── inference/
│       ├── stage1_cnn_inference.pth
│       ├── stage2_efficientnet_b0_inference.pth
│       └── class_labels.json
│
├── .gitignore
└── README.md
```

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/Srihari-dev533/tomato-leaf-disease-detection.git
```

### 2. Navigate to the project directory

```bash
cd tomato-leaf-disease-detection
```

### 3. Setup Frontend

```bash
cd frontend
npm install
npm run dev
```

Frontend runs at:

```text
http://localhost:3000
```

### 4. Setup Backend

Open another terminal:

```bash
cd ml_service
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

Start the backend from the project root:

```bash
cd ..
PYTHONPATH=ml_service python3 -m uvicorn app.main:app --reload --port 8000
```

Backend API:

```text
http://localhost:8000
```

API documentation:

```text
http://localhost:8000/docs
```

## 🔍 How to Use

1. Open the live website.
2. Navigate to the disease detection page.
3. Upload a tomato leaf image.
4. Click the prediction button.
5. The system processes the image using deep learning models.
6. View the predicted disease and confidence score.
7. Use voice assistance for supported language output.

## 🚀 Deployment

The project is deployed using:

- **Frontend:** Vercel
- **Backend API:** Render
- **Source Code:** GitHub

The frontend communicates with the deployed FastAPI backend for image prediction and voice assistance.

## 🔮 Future Enhancements

- Improve disease classification accuracy.
- Add more plant disease categories.
- Develop a mobile application.
- Integrate real-time leaf detection.
- Provide disease prevention and treatment recommendations.
- Expand multilingual voice assistance.

## 👨‍💻 Author

**Srihari**

Computer Science and Engineering

AI-Powered Tomato Leaf Disease Detection System

## 📄 License

This project is developed for educational and academic purposes.