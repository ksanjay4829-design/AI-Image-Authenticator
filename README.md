# AI Image Authenticator 🔍

An AI-powered web application that analyzes an uploaded image and predicts whether it is **AI Generated** or a **Real Image**.

The project uses a deep learning image-classification model built with **PyTorch and ResNet18**, exposed through a **FastAPI backend** and connected to a responsive HTML/CSS/JavaScript frontend.

---

## 🚀 Features

- Upload images directly from the browser
- Drag-and-drop image upload
- AI-generated vs real-image classification
- Confidence score for each prediction
- FastAPI REST API
- PyTorch deep learning model
- ResNet18 architecture
- Responsive web interface
- Separate frontend and backend architecture

---

## 🧠 Technology Stack

### Machine Learning
- Python
- PyTorch
- Torchvision
- ResNet18
- PIL

### Backend
- FastAPI
- Uvicorn
- Python
- REST API
- CORS

### Frontend
- HTML5
- CSS3
- JavaScript

### Development
- Visual Studio Code
- Git
- GitHub

---

## 📁 Project Structure

```text
AI-Image-Authenticator/
│
├── backend/
│   └── main.py
│
├── frontend/
│   ├── index.html
│   ├── analyze.html
│   ├── style.css
│   └── script.js
│
├── model/
│   ├── ai_image_authenticator.pth
│   ├── train.py
│   └── predict.py
│
├── forensic/
│
├── dataset/
│
├── requirements.txt
├── test_setup.py
├── .gitignore
└── README.md

## ▶️ Run Locally

```bash
git clone https://github.com/ksanjay4829-design/AI-Image-Authenticator.git
cd AI-Image-Authenticator
pip install -r requirements.txt
uvicorn backend.main:app --reload
```

The API starts at `http://127.0.0.1:8000`, with interactive docs at `/docs`.

The frontend calls the hosted backend by default. To use your local one, set `API_URL` in `frontend/script.js` to `http://127.0.0.1:8000`, then:

```bash
python -m http.server 5500 -d frontend
```

Open `http://127.0.0.1:5500`.

## 🔌 API

| Method | Path | Purpose |
|---|---|---|
| GET | `/health` | Check the model is loaded |
| POST | `/predict` | Upload a JPG, PNG or WEBP as `file`; returns prediction and confidence |

## 🧪 Training

Put images in one folder per class under `dataset/` and run `python model/train.py`. It fine-tunes a pretrained ResNet18 for 10 epochs with an 80/20 train/validation split. The API expects the classes in this order: AI first, real second.

To test a single image: `python model/predict.py path/to/image.jpg`
