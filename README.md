# InsureIQ

InsureIQ is an insurance claims decision-support prototype. It combines a small local ML classifier with a Groq-powered analysis layer to classify claim type, extract useful details, highlight risk signals, and recommend next review actions for a human operator.

## Why I Built This

Insurance claim review involves routing, evidence gathering, risk assessment, and clear next steps. This project explores how a lightweight ML service and LLM-assisted extraction can support that workflow without pretending to make final claim decisions.

## Features

- Claim text input through a React/Vite frontend.
- Flask ML service that classifies claims as `Motor`, `Travel`, `Medical`, or `Home`.
- TF-IDF plus Multinomial Naive Bayes model trained from 40 local sample claims.
- Express gateway that coordinates the ML service and Groq API.
- Groq-powered structured analysis with:
  - Risk score from 1-10
  - Risk flags
  - Extracted date, amount, and location
  - Recommendation: `APPROVE`, `ESCALATE`, or `INVESTIGATE`
  - Short summary
  - Recommended next steps
- Dashboard-style result view with claim type confidence, risk meter, extracted fields, flags, summary, and actions.

## Preview

<img width="1532" height="1095" alt="InsureIQ preview" src="https://github.com/user-attachments/assets/32f63ef4-0c32-466e-a34b-a38cdeae3928" />

## Tech Stack

- **Frontend:** React 18, Vite, Tailwind CSS dependency, lucide-react, Axios
- **Gateway:** Node.js, Express, CORS, dotenv, Axios, Groq SDK
- **ML service:** Python, Flask, Flask-CORS, scikit-learn, joblib, NumPy
- **Model:** TF-IDF vectorizer plus Multinomial Naive Bayes
- **LLM:** Groq `llama-3.3-70b-versatile`

## My Role / Contribution

Solo engineering project built end-to-end across all three tiers:

- Built the React/Vite operator interface, Node.js/Express orchestration gateway, and Python/Flask ML microservice.
- Trained the scikit-learn TF-IDF + Multinomial Naive Bayes claim classifier and integrated Groq Llama 3.3 structured field extraction and rule-based risk scoring.

## Project Structure

```text
InsureIQ/
|-- README.md
|-- client/
|   |-- package.json
|   |-- vite.config.js
|   `-- src/
|       |-- App.jsx
|       |-- main.jsx
|       `-- App.css
|-- server/
|   |-- package.json
|   |-- package-lock.json
|   |-- .env.example
|   `-- index.js
`-- ml-service/
    |-- app.py
    |-- train_model.py
    `-- requirements.txt
```

## Getting Started

### Prerequisites

- Node.js 18+
- Python 3.10+
- Groq API key

### Installation

Clone the repository:

```bash
git clone https://github.com/Ph0enix19/InsureIQ.git
cd InsureIQ
```

Install ML service dependencies:

```bash
cd ml-service
python -m venv .venv
```

Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

Install backend dependencies:

```bash
cd ../server
npm install
```

Install frontend dependencies:

```bash
cd ../client
npm install
```

### Environment Variables

Create `server/.env` from `server/.env.example`:

```env
PORT=3000
ML_SERVICE_URL=http://localhost:5000
GROQ_API_KEY=your_groq_api_key_here
```

Do not commit real `.env` files. If a real key was ever committed, rotate it before relying on this repository publicly.

### Run Locally

Train the classifier:

```bash
cd ml-service
python train_model.py
```

Start the Flask ML service:

```bash
python app.py
```

Start the Express gateway:

```bash
cd ../server
npm start
```

Start the React client:

```bash
cd ../client
npm run dev
```

Open the Vite local URL, usually `http://localhost:5173`.

## Preview and Local Demo

The dashboard preview screenshot is shown in the Preview section above. Follow the Run Locally steps to exercise the three-tier claim analysis flow locally.

## Current Status

Prototype / decision-support app. It does not make final insurance decisions, does not persist claims, and does not include authentication, file upload, policy validation, or production-grade model evaluation. The current classifier is trained from a small local sample dataset and should be treated as a demo-scale model.

## Future Improvements

- Add tests for the Express route, Flask classifier endpoint, and frontend result rendering.
- Add input validation and safer JSON parsing around LLM output.
- Add claim persistence, audit trail, and reviewer notes.
- Add more realistic training data and model evaluation metrics.
- Add demo video and deployment instructions after services are hosted.

## What I Learned

- How to split an AI/ML application into frontend, gateway, and model-service layers.
- How a traditional ML classifier can work alongside an LLM analysis step.
- Why AI insurance workflows should be framed as decision support, not final automated adjudication.
- How important repo hygiene is when environment files and generated dependency folders are involved.
