# infosys-training  
# AI-Based Aadhaar Fraud Management System

An end-to-end machine learning and computer vision web application designed to detect tampered or fraudulent Aadhaar identification documents. Built during the **Infosys Springboard 5.0 Internship**, this system combines Optical Character Recognition (OCR), automated visual detection, and classification models inside a Flask backend to flag anomalies and verify document authenticity.

---

## Key Features

- **Document Detection & Classification:** Uses trained PyTorch models (`detection.pt` and `classification.pt`) to locate key Aadhaar card regions and classify documents as genuine or tampered.
- **OCR Text Extraction:** Extracts structured fields (name, date of birth, gender, Aadhaar number) from uploaded card images for consistency checks.
- **Fraud & Tampering Analysis:** Flags visual inconsistencies, mismatched text fields, and manipulated regions across uploaded document samples.
- **Web Interface & REST Endpoints:** Lightweight Flask web backend providing an upload interface and real-time verification results.

---

## Tech Stack

- **Backend:** Python, Flask
- **Deep Learning & Computer Vision:** PyTorch, OpenCV, Pillow (PIL)
- **OCR & Data Processing:** Tesseract OCR / EasyOCR, NumPy, Pandas
- **Database:** MongoDB
- **Frontend:** HTML5, CSS3, JavaScript

---

## Project Structure

```text
Infosys-Internship/
├── Flask Backend/
│   ├── app.py                  # Main Flask application and API routes
│   ├── models/                 # Model directory (weights excluded from Git)
│   ├── utils/                  # OCR, preprocessing, and inference helpers
│   ├── templates/              # HTML templates for document upload & results
│   └── static/                 # CSS, JS, and UI assets
├── requirements.txt            # Python dependencies
└── README.md                   # Project documentation
