# AI-KYC-Streamlit-Demo

An AI-powered **KYC document verification and image understanding application** built using:

- LangChain
- Ollama
- Gemma3 Vision Model
- Streamlit

This project demonstrates how **Vision Large Language Models (LLMs)** can analyze images, understand visual content, verify documents, and answer questions based on images.

---

# 🚀 Projects Included

This repository contains two AI-powered Streamlit applications:

## 1. AI KYC Validator

An AI-based identity document verification application that analyzes uploaded documents and validates user-provided details.

## 2. Streamlit Image Processing Demo

An AI image understanding application that allows users to upload images and ask questions using natural language.

---

# 📌 Project 1: AI KYC Validator

## Overview

The AI KYC Validator uses the **Gemma3 Vision Model** through Ollama and LangChain to analyze identity documents and verify user-provided information.

The application accepts an identity document image along with user details and generates an AI-based verification response.

---

## Features

- Upload identity documents
  - JPG
  - JPEG
  - PNG
- Enter user information:
  - Name
  - Date of Birth
- Analyze document images using Gemma3 Vision Model
- Compare provided details with uploaded document
- Generate AI verification response

---

## Run KYC Validator

```bash
streamlit run kyc_validator.py
```

Application will open:

```
http://localhost:8501
```

---

## KYC Validator Example

### Upload Document

Example:

```
passport.jpeg
```

Enter details:

```
Name:
John Smith

Date of Birth:
15-08-1995
```

The AI model analyzes:

- Uploaded document image
- User-provided information

Example query:

```
Verify whether the name and date of birth match the uploaded identification document.
```

---

# 📌 Project 2: Streamlit Image Processing Demo

## Overview

The Streamlit Image Processing Demo is an AI-powered image analysis application.

Users can upload any image and ask questions. The Gemma3 Vision Model understands the image and generates responses.

---

## Features

- Upload images
- Ask questions about images
- Generate image descriptions
- Identify objects
- Understand scenes
- Analyze screenshots
- Perform visual question answering

---

## Run Image Processing Demo

```bash
streamlit run streamlit_images_demo.py
```

Application will open:

```
http://localhost:8501
```

---

# 🖼️ Image Processing Demo Examples

Sample images:

```
examples/
│
├── living_room.jpeg
├── website.jpeg
└── fridage.jpeg
```

---

## Example 1: Living Room Image

Upload:

```
living_room.jpeg
```

Ask:

```
Describe this image.
```

Other examples:

```
What objects are visible in this room?
```

```
Describe the interior design style.
```

```
How many chairs are present?
```

The AI provides detailed image understanding.

---

## Example 2: Website Screenshot Analysis

Upload:

```
website.jpeg
```

Ask:

```
Explain this website layout.
```

Other examples:

```
Identify the main sections of this webpage.
```

```
Describe the UI design.
```

```
What improvements can be made to this website?
```

The AI analyzes the webpage screenshot and provides UI insights.

---

## Example 3: Refrigerator Image Analysis

Upload:

```
fridage.jpeg
```

Ask:

```
What items are present inside the fridge?
```

Other examples:

```
List all visible items.
```

```
Is this fridge organized?
```

```
Describe the condition of the refrigerator.
```

The AI identifies objects and provides analysis.

---

# 🛠️ Tech Stack

## AI / LLM

- LangChain
- LangChain Ollama
- Ollama
- Gemma3 Vision Model

## Application

- Python
- Streamlit

## Image Processing

- Base64 image encoding
- Multimodal LLM image understanding

---

# 📂 Project Structure

```
AI-KYC-Streamlit-Demo
│
├── kyc_validator.py
│   └── AI KYC document verification application
│
├── streamlit_images_demo.py
│   └── AI image understanding application
│
├── examples
│   ├── living_room.jpeg
│   ├── website.jpeg
│   └── fridage.jpeg
│
├── requirements.txt
│
├── README.md
│
└── .gitignore
```

---

# ⚙️ Setup Instructions

## 1. Clone Repository

```bash
git clone https://github.com/<username>/AI-KYC-Streamlit-Demo.git

cd AI-KYC-Streamlit-Demo
```

---

## 2. Create Python Virtual Environment

```bash
python -m venv venv
```

Activate environment:

### Windows

```bash
venv\Scripts\activate
```

### Mac/Linux

```bash
source venv/bin/activate
```

---

## 3. Install Dependencies

```bash
pip install -r requirements.txt
```

---

# 🤖 Ollama Setup

## Install Ollama

Download Ollama:

```
https://ollama.com/
```

Verify installation:

```bash
ollama --version
```

---

## Start Ollama Server

Run:

```bash
ollama serve
```

Keep this terminal running.

---

## Download Gemma3 Vision Model

```bash
ollama pull gemma3:4b
```

Verify model:

```bash
ollama list
```

Expected:

```
gemma3:4b
```

---

# ▶️ Run Applications

## Application 1: AI KYC Validator

```bash
streamlit run kyc_validator.py
```

---

## Application 2: Image Processing Demo

```bash
streamlit run streamlit_images_demo.py
```

---

# 🧠 Architecture

## KYC Validator Flow

```
User Uploads Document
          |
          ↓
Image Converted To Base64
          |
          ↓
LangChain Prompt Creation
          |
          ↓
Gemma3 Vision Model
          |
          ↓
AI Verification Response
```

---

## Image Processing Flow

```
User Uploads Image
          |
          ↓
Image Converted To Base64
          |
          ↓
Image + User Question
          |
          ↓
Gemma3 Vision Model
          |
          ↓
AI Generated Answer
```

---

# 🔮 Future Enhancements

- OCR extraction using EasyOCR/Tesseract
- PAN/Aadhaar/passport validation
- Face matching verification
- Document fraud detection
- Image preprocessing using OpenCV
- FastAPI backend integration
- Docker deployment
- Cloud deployment

---

# 👨‍💻 Project Purpose

This project demonstrates practical implementation of:

- Vision LLM applications
- Multimodal AI workflows
- LangChain pipelines
- Local AI inference using Ollama
- AI-powered Streamlit applications
- Document verification using Generative AI
