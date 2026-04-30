# 🔍 GH Plagiarism Checker

**A full‑stack web application that detects plagiarism and AI‑generated text from research documents (PDF, DOCX, TXT) and generates IEEE‑format reports.**

![GitHub repo size](https://img.shields.io/github/repo-size/GitwithHaseeb/GH-Plagiarism-Checker)
![GitHub stars](https://img.shields.io/github/stars/GitwithHaseeb/GH-Plagiarism-Checker?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/GitwithHaseeb/GH-Plagiarism-Checker)
![License](https://img.shields.io/badge/license-MIT-green)

---

## 🚀 Features

- 📄 **Multi‑format input** – Paste text directly or upload `.pdf`, `.docx`, `.txt` files.
- 🔎 **Plagiarism detection** – Semantic similarity using `sentence-transformers` against a local corpus of research abstracts.
- 🧠 **Humanized text detection** – Uses `roberta-base-openai-detector` to estimate probability of human vs. AI writing.
- 📊 **Clear percentages** – Both plagiarism and human‑likeness scores shown with visual gauges.
- 📑 **IEEE‑style report** – Downloads a professional Word document that explains the methodology, results, and top matching sources.
- 🎨 **Modern UI** – Built with React + Tailwind CSS, responsive and clean.
- 🐍 **Python backend** – FastAPI with async support, ready for deployment.

---

## 🧰 Tech Stack

| Layer       | Technology                                                                 |
|-------------|----------------------------------------------------------------------------|
| Frontend    | React 18, Vite, Tailwind CSS, Axios                                       |
| Backend     | FastAPI, Uvicorn, Python 3.10+                                            |
| AI/ML       | sentence‑transformers (all‑MiniLM‑L6‑v2), Hugging Face RoBERTa detector   |
| File parsing| PyPDF2, python‑docx                                                        |
| Report gen  | python‑docx (IEEE style)                                                   |
| Version control | Git + GitHub                                                          |

---

## 📁 Project Structure
GH-Plagiarism-Checker/
├── backend/
│ ├── app/
│ │ ├── main.py # FastAPI endpoints
│ │ ├── plagiarism_detector.py # similarity & corpus
│ │ ├── human_detector.py # AI/human classifier
│ │ ├── text_extractor.py # PDF/DOCX reader
│ │ ├── report_generator.py # IEEE Word export
│ │ └── models.py # Pydantic schemas
│ ├── corpus/ # source documents (research abstracts)
│ ├── requirements.txt
│ └── precompute_embeddings.py
├── frontend/
│ ├── src/
│ │ ├── components/
│ │ │ ├── Logo.jsx # "GH" brand logo
│ │ │ ├── FileUpload.jsx
│ │ │ └── ResultDisplay.jsx
│ │ ├── App.jsx
│ │ └── api.js
│ ├── package.json
│ └── tailwind.config.js
└── README.md

---

## ⚙️ Installation & Setup

### Prerequisites
- Node.js 18+ & npm
- Python 3.10+
- Git

### Clone the repository
```bash
git clone https://github.com/GitwithHaseeb/GH-Plagiarism-Checker.git
cd GH-Plagiarism-Checker
Backend setup
cd backend
python -m venv venv
source venv/bin/activate   # Linux/Mac
# or venv\Scripts\activate  (Windows)

pip install -r requirements.txt
python precompute_embeddings.py   # builds corpus embeddings
uvicorn app.main:app --reload
Backend runs on http://localhost:8000
Frontend setup
cd frontend
npm install
npm run dev
Frontend runs on http://localhost:5173
 Usage
Open http://localhost:5173

Either type/paste your research text or upload a PDF/DOCX/TXT file.

Click “Analyze”.

View the plagiarism percentage and humanized text percentage.

Click “Download IEEE Report” to get a professionally formatted Word document.
How it works (Brief)
Plagiarism detection
The backend pre‑computes embeddings of all files in backend/corpus/ using all-MiniLM-L6-v2.

When a user submits text, we embed it and compute cosine similarity with each corpus embedding.

The plagiarism percentage = (max_similarity * 100) clamped to 0–100.

Humanized text detection
Uses the roberta-base-openai-detector (fine‑tuned RoBERTa) to classify the text.

Output is a probability P(AI‑generated).
Humanized percentage = (1 - P(ai)) × 100.

IEEE Report generation
python-docx creates a Word document with standard IEEE sections: Abstract, Methodology, Results, Discussion, References.

Includes the two percentages and names of top‑3 similar sources.
 Example API Response (JSON)
json
{
  "plagiarism_percentage": 34.2,
  "humanized_percentage": 87.5,
  "top_sources": [
    {"file": "abstract_01.txt", "similarity": 0.342},
    {"file": "abstract_42.txt", "similarity": 0.298}
  ]
}
Future Improvements
Add support for .doc and .rtf files.

Integrate external APIs (Google Search, Crossref) for live plagiarism checking.

User authentication & history dashboard.

Deploy using Docker + cloud (AWS/GCP).

👨‍💻 Author
Muhammad Haseeb
GitHub · LinkedIn https://www.linkedin.com/in/muhammad-haseeb-5a73bb317/

License
This project is licensed under the MIT License – see the LICENSE file for details.
Show your support
If this project helped you, please give a ⭐ on GitHub and share it with your research community!
