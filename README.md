<div align="center">

# 🪡 Craftel
### *AI-Driven Market Linkage & Smart Cataloging for Marginalized Artisans*

[![FastAPI](https://img.shields.io/badge/FastAPI-0.100+-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![Flutter](https://img.shields.io/badge/Flutter-3.13+-02569B?style=for-the-badge&logo=flutter&logoColor=white)](https://flutter.dev/)
[![Node.js](https://img.shields.io/badge/Node.js-Express-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![CatBoost](https://img.shields.io/badge/CatBoost-ML_Pricing-FFCC00?style=for-the-badge&logo=python&logoColor=black)](https://catboost.ai/)
[![OpenCV](https://img.shields.io/badge/OpenCV-Computer_Vision-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)](https://opencv.org/)
[![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](LICENSE)

<p align="center">
  <b>Empowering traditional weavers, craftspeople, and micro-entrepreneurs to transition from seasonal physical fairs (Shilp Samagam, Surajkund Mela, Dilli Haat) into year-round global digital commerce.</b>
</p>

---

</div>

## 🎬 Demo

https://github.com/user-attachments/assets/8dd6a7f2-1704-46d1-8d8c-fde613050aec

[Download the video](WhatsApp%20Video%202026-12-18%20at%2017.13.30.mp4)

---

## 📌 Executive Summary

Government programs actively uplift marginalized communities by offering financial assistance and periodic exhibitions. However, once exhibitions conclude, micro-entrepreneurs face severe sales drop-offs. Transitioning to modern e-commerce platforms (ODOP, GeM, Amazon Karigar, Etsy) remains out of reach due to:
- **Digital Literacy & Language Barriers**: Inability to write optimized e-commerce product titles and descriptions in English/Hindi.
- **Sub-Par Visuals**: Inability to capture studio-grade product photos with clean backgrounds and correct lighting.
- **Pricing Asymmetry**: Underpricing handcrafted goods or struggling to calculate competitive margins based on raw materials, craft hours, and market demand.

**Craftel** acts as a pocket-sized **Virtual Business Manager**. Through a voice-first, low-literacy mobile experience, artisans can photograph an item, describe it in their native tongue, receive studio-quality catalog images, generate bilingual SEO listings, and obtain fair market pricing recommendations in seconds.

---

## ✨ Key Features

### 1. 📸 AI Studio & Image Enhancer
A computer-vision pipeline that upgrades amateur smartphone camera snapshots into e-commerce-ready studio assets:
- **Sharpness & Blur Validation**: Uses OpenCV Laplacian variance testing to flag blurry images before processing.
- **Intelligent Lighting & Contrast**: Low-light enhancement (Zero-DCE inspired) to bring out intricate textures in handlooms and handicrafts.
- **Neural Background Removal**: Automatic foreground isolation using high-precision segmentation (`rembg`).
- **Standardized E-Commerce Canvas**: Centers the product onto a clean 1080×1080 canvas with soft drop-shadows conforming to marketplace standards.

### 2. 🎙️ Multilingual Voice-to-Catalog Engine
Designed specifically for non-literate and low-literacy artisans:
- **Regional Speech-to-Text**: Powered by Groq Whisper ASR; artisans can speak naturally in regional dialects.
- **Visual Attribute Extraction**: Vision LLMs scan the uploaded product image to infer craft category, primary colors, pattern, and texture.
- **Guided Q&A Assistant**: Identifies missing product details and prompts the artisan with simple voice questions.
- **Bilingual SEO Listings**: Synthesizes inputs into persuasive, professional titles, bullet points, story origins, and care instructions in both **English** and **Hindi**.

### 3. 🏷️ Dynamic ML Pricing Assistant
Protects artisans from exploitation and ensures fair compensation:
- **CatBoost & Gradient Boosting Engine**: Trained on 8,000+ real-world artisan trade datapoints.
- **Multi-Factor Valuation**: Accounts for raw material expenditure, production time (days), craft type, state/region of origin, demand index, and current market trends.
- **Instant Price Guidance**: Delivers real-time recommendations (Recommended, Minimum Floor, and Premium Market Value) in INR (₹).

### 4. 📱 Accessible, Icon-Driven Mobile Interface
- Minimalist, high-contrast Flutter UI tailored for low-literacy users.
- Large tactile buttons, audio prompts, and color-coded statuses.
- Offline-resilient queueing for areas with intermittent rural connectivity.

---

## 🏛️ System Architecture

```mermaid
flowchart TD
    subgraph Mobile Client [Flutter Mobile App]
        Artisan([Artisan User]) --> UI[Minimalist Voice & Camera UI]
        UI --> Cam[Camera Capture]
        UI --> Mic[Voice Note Recording]
    end

    subgraph API Gateway [Node.js / Express Backend]
        Cam & Mic --> Gateway[Express API Gateway]
        Gateway --> Auth[Auth & Session Management]
        Gateway --> DB[(PostgreSQL Database)]
        Gateway --> Dispatch[Async Task Dispatcher]
    end

    subgraph AI Microservice [Python FastAPI Service]
        Dispatch --> FastAPIServer[FastAPI Engine]

        subgraph Vision Pipeline [Computer Vision Studio]
            FastAPIServer --> BlurCheck[Blur & Sharpness Filter]
            BlurCheck --> LightEnhance[Lighting Correction]
            LightEnhance --> RemBG[Background Removal]
            RemBG --> CanvasGen[1080x1080 Canvas & Drop Shadows]
        end

        subgraph NLP Pipeline [Multilingual Cataloger]
            FastAPIServer --> WhisperASR[Groq Whisper Speech-to-Text]
            WhisperASR --> Translator[Neural Translation Engine]
            Translator --> VisionExtract[Multimodal Vision Feature Extractor]
            VisionExtract --> DescriptionGen[Bilingual SEO Generator (EN/HI)]
        end

        subgraph Pricing Engine [ML Pricing Assistant]
            FastAPIServer --> CatBoostModel[CatBoost Pricing Regressor]
        end
    end

    CanvasGen --> FastAPIServer
    DescriptionGen --> FastAPIServer
    CatBoostModel --> FastAPIServer
    FastAPIServer --> Gateway
    Gateway --> UI
```

---

## 🛠️ Technology Stack

| Layer | Technologies Used |
| :--- | :--- |
| **Mobile App (Frontend)** | Flutter 3.x, Dart, Cupertino & Material Icons, HTTP Client |
| **Backend & Gateway** | Node.js, Express 5, Multer, PostgreSQL (`pg`), Sharp, Axios, CORS |
| **AI Microservices** | Python 3.10+, FastAPI, Uvicorn, Pydantic |
| **Computer Vision** | OpenCV (`cv2`), `rembg`, Pillow (`PIL`), NumPy |
| **Speech & NLP** | Groq SDK (Whisper ASR), Google GenAI / LLM APIs, Custom Validators |
| **Machine Learning** | CatBoost, XGBoost, Scikit-Learn, Pandas, Joblib |

---

## 📂 Project Structure

```text
Craftel/
├── ai/                              # Python AI & Machine Learning Microservices
│   ├── cataloger/                   # Speech-to-text, translation, vision & catalog API
│   │   ├── main.py                  # FastAPI Application Entrypoint
│   │   ├── speech_to_text.py        # Groq Whisper integration
│   │   ├── extractor.py             # Multimodal visual attribute extractor
│   │   ├── question_generator.py    # Dynamic artisan interactive questions
│   │   ├── validator.py             # User response validator
│   │   ├── translator.py            # Regional translation service
│   │   └── final_description.py     # Bilingual SEO listing generator
│   ├── image_enhancer/              # Computer Vision Studio Pipeline
│   │   ├── blurr_tester.py          # Laplacian variance blur detection
│   │   ├── background_remover.py    # Rembg foreground cutout
│   │   ├── formatter.py             # 1080x1080 canvas & drop shadow composition
│   │   └── image_enhancer.py        # Zero-DCE lighting & contrast correction
│   └── pricing/                     # ML Pricing Recommendation Engine
│       ├── catboost_pricing_model.pkl # Trained CatBoost regression model
│       ├── craftel-ml.py            # Training & validation pipeline
│       └── artisan_pricing_sample_8000.csv # Artisan training dataset
├── backend/                         # Node.js Express Gateway
│   ├── index.js                     # Server entrypoint & routing
│   ├── controllers/                 # Controllers (image, voice, pricing, products)
│   ├── routes/                      # API route definitions
│   └── package.json                 # Node dependencies
├── app/                             # Flutter Mobile Application
│   ├── lib/                         # Application source code
│   ├── assets/                      # Static icons, illustrations, and audio cues
│   └── pubspec.yaml                 # Flutter packages & configuration
└── requirements.txt                 # Python dependencies
```

---

## 🚀 Getting Started

### Prerequisites
- **Python**: `3.10` or higher
- **Node.js**: `v18` or higher & `npm`
- **Flutter SDK**: `3.13` or higher
- **API Keys**: Groq API Key and Google GenAI API Key

---

### Step 1: Set Up Python AI Microservice

1. Open a terminal in the root directory and install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. Configure your environment variables in a `.env` file inside `ai/cataloger/`:
   ```env
   GROQ_API_KEY="your_groq_api_key_here"
   GEMINI_API_KEY="your_google_genai_key_here"
   ```
3. Copy or verify the trained model is located in the working path:
   ```bash
   cp ai/pricing/catboost_pricing_model.pkl ai/cataloger/catboost_pricing_model.pkl
   ```
4. Start the FastAPI microservice:
   ```bash
   cd ai/cataloger
   uvicorn main:app --reload --host 0.0.0.0 --port 8000
   ```
   *FastAPI docs will be live at `http://localhost:8000/docs`.*

---

### Step 2: Set Up Backend Gateway

1. Open a new terminal and navigate to the backend directory:
   ```bash
   cd backend
   npm install
   ```
2. Configure your environment variables in `backend/.env`:
   ```env
   PORT=5000
   FASTAPI_URL="http://localhost:8000"
   DATABASE_URL="postgresql://user:password@localhost:5432/craftel"
   ```
3. Start the Express server:
   ```bash
   node index.js
   ```
   *Backend will run on `http://localhost:5000`.*

---

### Step 3: Run the Flutter Mobile App

1. Navigate to the mobile app directory:
   ```bash
   cd app
   flutter pub get
   ```
2. Launch on an Android/iOS emulator or connected device:
   ```bash
   flutter run
   ```

---

## 📡 Key API Endpoints (FastAPI Microservice)

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/` | Health check endpoint |
| `POST` | `/api/process-product-image` | Full CV pipeline: blur test, lighting, cutout, 1080x1080 canvas |
| `POST` | `/api/transcribe-audio` | Transcribes regional voice audio into text via Whisper |
| `POST` | `/api/extract-visuals` | Vision LLM extraction of product material, craft, and colors |
| `POST` | `/api/generate-questions` | Generates targeted artisan questions for missing attributes |
| `POST` | `/api/validate-answer` | Validates transcribed answer against the asked question |
| `POST` | `/api/translate` | Translates regional language inputs into English / Hindi |
| `POST` | `/api/generate-description` | Produces finalized, SEO-optimized bilingual listings |
| `POST` | `/api/predict-price` | Computes fair market selling price via CatBoost regressor |

---

## 🎯 Socio-Economic Impact & SDG Goals

- 📈 **Continuous Year-Round Income**: Shifts artisans from 3–4 exhibitions a year to uninterrupted digital marketplace sales.
- 🤝 **Democratizing E-Commerce**: Eliminates dependency on costly middle-men, photography studios, and digital agencies.
- 🇮🇳 **Promoting Indian Heritage**: Brings authentic GI-tagged and indigenous crafts to global consumers with accurate provenance stories.
- 🌐 **United Nations Sustainable Development Goals (SDGs)**:
  - **SDG 1**: No Poverty (Livelihood enhancement)
  - **SDG 8**: Decent Work and Economic Growth
  - **SDG 10**: Reduced Inequalities (Empowering marginalized rural artisans)

---

## 👥 Contributors & Acknowledgements

Developed with passion for the **Smart India Hackathon (SIH)**. Special thanks to the Ministry and artisan communities whose valuable feedback guided our design principles.

<div align="center">
  <sub>Crafted with ❤️ for India's Artisans by Team Craftel</sub>
</div>
