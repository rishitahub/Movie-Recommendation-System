# 🎬 TMDB Movie Recommendation System

An End-to-End Movie Recommendation System built using **Natural Language Processing (NLP), TF-IDF, Python, and FastAPI**.

This project recommends movies based on content similarity. It uses TF-IDF vectorization to process movie information and identify movies with similar content.

## 🚀 Features

- **Content-Based Recommendations:** Suggests movies based on similarity between movie content.
- **NLP:** Uses Natural Language Processing techniques to process movie data.
- **TF-IDF Vectorization:** Converts textual movie information into numerical feature vectors.
- **Cosine Similarity:** Measures similarity between movies.
- **FastAPI:** Provides a backend API for movie recommendations.
- **Pickle Files:** Stores preprocessed data and trained objects for reuse.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| FastAPI | Backend API development |
| NumPy | Numerical operations |
| Pandas | Data manipulation |
| SciPy | Scientific computing |
| Scikit-learn | TF-IDF and machine learning |
| NLP | Text processing |
| Joblib | Model/object utilities |
| Pickle | Saving and loading processed objects |

## 📁 Project Structure

```text
TMDBMOVIE/
│
├── .venv/               # Virtual environment
├── .env                 # Environment variables
├── .gitignore           # Git ignored files
│
├── app.py               # Application code
├── main.py              # Main Python file
│
├── df.pkl               # Processed movie dataset
├── indices.pkl          # Movie index mapping
├── tfidf_matrix.pkl     # TF-IDF feature matrix
├── tfidf.pkl            # TF-IDF vectorizer
│
├── requirements.txt     # Project dependencies
└── README.md            # Project documentation
```

## ⚙️ Installation & Setup

### 1. Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Navigate to the project directory

```bash
cd TMDBMOVIE
```

### 3. Create a virtual environment

```bash
python -m venv .venv
```

### 4. Activate the virtual environment

**Windows PowerShell:**

```powershell
.\.venv\Scripts\Activate.ps1
```

### 5. Install dependencies

```bash
python -m pip install -r requirements.txt
```

### 6. Configure environment variables

Create a `.env` file and add the environment variables required by the application.

Do not upload API keys or secret credentials to GitHub.

## ▶️ Running the Project

Start the FastAPI server using:

```bash
uvicorn main:app --reload
```

Open the following URL in your browser:

```text
http://127.0.0.1:8000/docs
```

This opens the interactive FastAPI Swagger documentation.

*If your FastAPI application instance is defined in `app.py` instead of `main.py`, use `uvicorn app:app --reload`.*

## 🧠 How It Works

1. **Data Processing:** Movie information is loaded and processed using Pandas.
2. **Text Processing:** Relevant movie text is prepared for NLP.
3. **TF-IDF Vectorization:** Text data is converted into numerical vectors.
4. **Similarity Calculation:** Similarity between movie vectors is calculated.
5. **Recommendation:** Movies with similar content are selected and recommended.
6. **API Integration:** FastAPI provides an interface to access the recommendation functionality.

## 📦 Pickle Files

The project uses serialized Python objects:

- `df.pkl` – Stores the processed movie dataset.
- `indices.pkl` – Stores movie index mappings.
- `tfidf_matrix.pkl` – Stores the TF-IDF feature matrix.
- `tfidf.pkl` – Stores the fitted TF-IDF vectorizer.

These files help avoid repeating the preprocessing and vectorization steps every time the application runs.

## 🎯 Learning Outcomes

Through this project, I am learning:

- Practical implementation of Natural Language Processing.
- Content-based recommendation systems.
- TF-IDF text vectorization.
- Similarity-based movie recommendations.
- Working with Pandas and Scikit-learn.
- Building backend APIs using FastAPI.
- Managing Python dependencies and virtual environments.
- Saving and loading machine learning objects using Pickle.

## 👨‍💻 Author

**Rishita Gupta**

GitHub: https://github.com/rishitahub

---

⭐ If you find this project interesting, consider giving it a star!
