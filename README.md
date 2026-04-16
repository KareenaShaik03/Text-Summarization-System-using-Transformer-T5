# 📝 Text Summarizer using FastAPI & Transformers

## 🚀 Overview

This project is an **Abstractive Text Summarization Web Application** built using **FastAPI** and **Hugging Face Transformers (T5 model)**.
It allows users to input long text or dialogue and generates a concise summary using a trained NLP model.

---

## ✨ Features

* 🔹 Abstractive text summarization using T5 model
* 🔹 FastAPI backend for high-performance API handling
* 🔹 Interactive frontend using HTML, CSS, and JavaScript
* 🔹 Real-time summarization via REST API
* 🔹 Clean and simple UI for user input

---

## 🛠️ Tech Stack

* **Backend:** FastAPI, Python
* **Frontend:** HTML, CSS, JavaScript
* **NLP Model:** Hugging Face Transformers (T5)
* **Libraries:** PyTorch, Pydantic, Jinja2

---

## 📂 Project Structure

```
Text_summarizer/
│
├── app.py
├── templates/
│   └── index.html
├── static/ (optional)
├── requirements.txt
└── README.md
```

---

## ⚙️ Installation & Setup

### 1️⃣ Clone the repository

```
git clone <your-repo-link>
cd Text_summarizer
```

### 2️⃣ Create virtual environment

```
python -m venv venv
venv\Scripts\activate   # Windows
```

### 3️⃣ Install dependencies

```
pip install -r requirements.txt
```

---

## ▶️ Run the Application

```
uvicorn app:app --reload
```

Open in browser:

```
http://127.0.0.1:8000/
```

---

## 📡 API Endpoint

### 🔹 Summarize Text

**POST** `/summarize/`

#### Request Body:

```json
{
  "dialogue": "Enter your text here"
}
```

#### Response:

```json
{
  "summary": "Generated summary text"
}
```

---

## 🧪 Example Input

```
Alice: Hey, did you finish the project report?
Bob: Not yet, I’m still working on it...
```

### Output:

```
Bob is still working on the project report and plans to complete it soon.
```

---

## 📌 Future Improvements

* 🔹 Add file upload (PDF, DOCX)
* 🔹 Improve UI/UX design
* 🔹 Deploy application online (Render/Railway)
* 🔹 Add authentication system
* 🔹 Optimize model performance

---

## 👩‍💻 Author

**Shaik Kareena**

---

## ⭐ Acknowledgements

* Hugging Face Transformers
* FastAPI Documentation
