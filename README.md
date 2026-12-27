# AI Requirements Review Assistant

An ML-powered web application that analyzes Software Requirement Specifications (SRS) and identifies requirement quality issues using Natural Language Processing and a fine-tuned transformer model.

The application combines multi-label text classification, rule-based linguistic analysis, and LLM-assisted recommendations to help improve software requirements before development begins.

## Key Features

- **ML-Based Classification:** Detects seven categories of requirement smells using a fine-tuned RoBERTa model.
- **Confidence Scores:** Displays prediction confidence for identified issues.
- **Rule-Based Analysis:** Extracts linguistic evidence using predefined patterns and keywords.
- **NLP Analysis:** Uses spaCy to identify comparative expressions and passive voice.
- **AI Recommendations:** Generates clarification questions and rewrite suggestions using the Groq API.
- **Interactive Dashboard:** Review detected issues, mark requirements as resolved, and export analysis results as CSV.

## Requirement Smell Categories

| Category | Description |
|---|---|
| Subjective | Opinion-based or subjective wording |
| Ambiguous | Multiple possible interpretations |
| Vague | Imprecise terms or quantities |
| Non-verifiable | Difficult to objectively test |
| Negative | Requirements expressed primarily as prohibitions |
| Comparative / Superlative | Comparisons without a defined baseline |
| Passive Voice | Unclear responsibility or actor |

## Tech Stack

| Component | Technologies |
|---|---|
| Machine Learning | Python, PyTorch, RoBERTa |
| NLP | Hugging Face Transformers, spaCy |
| Backend | FastAPI, Pydantic |
| Frontend | React.js, Vite |
| LLM Integration | Groq API |
| Model Hosting | Hugging Face Hub |

## System Architecture

```text
       React Frontend
             |
             v
        FastAPI Backend
             |
       Requirement Text
             |
       +-----+------+
       |            |
       v            v
   RoBERTa       Rule-Based
  Classifier      Analysis
       |            |
       +-----+------+
             |
             v
       Analysis Results
             |
             v
       Groq API (LLM)
             |
             v
    Clarification Questions
     and Rewrite Suggestions
             |
             v
       React Dashboard
```

## Model

The fine-tuned classification model is hosted separately on Hugging Face.

**Model Repository:** [SRS Requirement Smell Detector](https://huggingface.co/divyanshaagarwal/srs-requirement-smell-detector)

The backend uses `huggingface_hub` to download the model and its configuration files during initialization.

## Evaluation

The model achieved a **0.715 macro F1-score** on a held-out test split of 140 samples from a 1,394-sample dataset. The dataset was primarily LLM-generated and contained no uploaded real-world requirements in this training run. These preliminary results should not be interpreted as real-world SRS performance or accuracy.

See [evaluation/metrics.md](evaluation/metrics.md) for per-category precision, recall, F1-scores, and evaluation limitations.

## Screenshots

<img width="2936" height="1428" alt="image" src="https://github.com/user-attachments/assets/d74a12dd-967b-4256-abcb-ce22f04646fc" />
<img width="2932" height="1434" alt="image" src="https://github.com/user-attachments/assets/bf122b43-8c9d-4216-8946-8b75949368ea" />

## Local Setup

**Prerequisites:** Python, Node.js, npm, and access to the Hugging Face model repository.

### 1. Clone the repository

```bash
git clone https://github.com/Divyansha-Ag/smell-detection.git
cd smell-detection
```

### 2. Set up the backend

```bash
cd backend
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python -m spacy download en_core_web_sm
```

### 3. Authenticate with Hugging Face

```bash
hf auth login
```

Use an account with access to the model repository.

### 4. Configure environment variables

Create `backend/.env`:

```env
GROQ_API_KEY=your_groq_api_key
GROQ_MODEL=openai/gpt-oss-120b
```

### 5. Start the backend

```bash
uvicorn main:app --reload
```

Backend: `http://127.0.0.1:8000`

API documentation: `http://127.0.0.1:8000/docs`

### 6. Start the frontend

Open another terminal:

```bash
cd frontend
npm install
npm run dev
```

Open the local Vite URL displayed in the terminal.

## Future Improvements

- Evaluate on manually reviewed, real-world SRS requirements.
- Improve model generalization across different SRS datasets.
- Support batch document analysis.
- Explore additional requirement quality detection techniques.

## Author

**Divyansha Agarwal**

Computer Science Engineering | Artificial Intelligence & Machine Learning

[GitHub](https://github.com/Divyansha-Ag)

---

*Developed as an applied AI project combining machine learning, NLP, and full-stack development.*
