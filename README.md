# 🎬 TMDB Movie Recommendation System

A content-based movie recommendation system built using Python, Natural Language Processing (NLP), TF-IDF Vectorization and Cosine Similarity.

The project uses movie metadata to recommend similar movies based on their overviews, genres and taglines. The recommendation model was initially developed in Google Colab and its processed data and model objects were exported using Pickle for local development.

## 🚀 Project Overview

The system analyzes movie information and recommends movies with similar content.

Instead of relying on user ratings or viewing history, it compares textual information about movies to identify similarities and generate recommendations.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Google Colab | Initial development and experimentation |
| Pandas | Data loading and manipulation |
| NumPy | Numerical operations |
| NLTK | Natural Language Processing |
| Scikit-learn | TF-IDF and similarity calculations |
| TF-IDF | Text feature extraction |
| Cosine Similarity | Measuring movie similarity |
| Pickle | Saving processed objects |
| FastAPI | Backend API development |

## 📊 Dataset

The project uses the `movies_metadata.csv` dataset.

The original dataset contains 45,466 movie records and 24 columns.

For recommendation purposes, the following columns were selected:

- `title`
- `overview`
- `genres`
- `tagline`
- `vote_average`
- `popularity`

## 🧠 Development Workflow

### Phase 1: Data Analysis and Preprocessing (Google Colab)

The initial development was performed in Google Colab.

1. Loaded the movie dataset using Pandas.
2. Explored the dataset using `head()`, `info()`, `shape` and other functions.
3. Checked missing values and duplicate records.
4. Removed duplicate records.
5. Selected relevant movie features.
6. Handled missing values in titles, overviews and taglines.
7. Extracted genre names from the dataset using Python's `ast` module.

### Phase 2: Feature Engineering

Created a new column called `tags` by combining:

- Movie overview
- Movie genres
- Movie tagline

This combined textual information serves as the input for the recommendation model.

### Phase 3: Natural Language Processing (NLP)

Applied text preprocessing using NLTK and Python:

- Converted text into lowercase.
- Removed special characters and numbers using regular expressions.
- Tokenized text into words.
- Removed English stopwords.
- Applied WordNet Lemmatization.

### Phase 4: TF-IDF Vectorization

Implemented `TfidfVectorizer` from Scikit-learn.

Configuration:

- Maximum features: 50,000
- N-gram range: (1, 2)
- Stopwords: English

The processed movie tags were converted into numerical feature vectors.

### Phase 5: Cosine Similarity

Used Cosine Similarity to calculate how similar movies are based on their TF-IDF vectors.

The recommendation function:

1. Accepts a movie title.
2. Finds its corresponding index.
3. Calculates similarity scores against all movies.
4. Sorts the similarity scores.
5. Returns the top 10 similar movies.

### Phase 6: Saving Processed Objects

Used Python Pickle to save the processed objects for reuse.

The following files were generated:

| File | Description |
|---|---|
| `df.pkl` | Processed movie dataset |
| `indices.pkl` | Movie title-to-index mapping |
| `tfidf_matrix.pkl` | TF-IDF feature matrix |
| `tfidf.pkl` | Fitted TF-IDF vectorizer |

### Phase 7: Local Development

Moved the saved Pickle files into the local project environment in VS Code to continue development and work on application integration.

## 📈 Model Results

The following results were obtained during the Google Colab implementation:

| Metric | Result |
|---|---|
| Original dataset records | 45,466 |
| Records after duplicate removal | 45,453 |
| Records after title cleaning | 45,447 |
| TF-IDF maximum features | 50,000 |
| TF-IDF matrix dimensions | 45,447 × 50,000 |
| Recommendations per query | 10 |

**Example:** When the input movie is `Toy Story`, the system returns similar movies such as:

- Toy Story 2
- Toy Story 3
- Small Fry
- What's Up, Tiger Lily?
- Group Sex

## 📁 Project Structure

```text
TMDBMOVIE/
│
├── .venv/
├── .env
├── .gitignore
│
├── app.py
├── main.py
├── p.py
│
├── df.pkl
├── indices.pkl
├── tfidf_matrix.pkl
├── tfidf.pkl
│
├── requirements.txt
└── README.md
```

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/rishitahub/Movie-Recommendation-System.git
```

### 2. Navigate to the project folder

```bash
cd TMDBMOVIE
```

### 3. Create a virtual environment

```bash
python -m venv .venv
```

### 4. Activate the environment (Windows)

```powershell
.\.venv\Scripts\Activate.ps1
```

### 5. Install dependencies

```bash
pip install -r requirements.txt
```

### 6. Run the application

The application entry point and run command will depend on the completed FastAPI integration.

For a FastAPI application with `app = FastAPI()` in `main.py`:

```bash
uvicorn main:app --reload
```

## 🎯 Learning Outcomes

Through this project, I am gaining practical experience in:

- Data analysis and preprocessing.
- Natural Language Processing.
- Text cleaning and lemmatization.
- TF-IDF feature extraction.
- Content-based recommendation systems.
- Cosine similarity.
- Model serialization using Pickle.
- Python development and backend API integration.

## 👨‍💻 Author
**Rishita Gupta**

GitHub: [My GitHub Profile](https://github.com/rishitahub)
LinkedIn: [Connect with me](https://www.linkedin.com/in/rishita-gupta-2bb16633b/)
Email: rishitagupta.work@gmail.com 

---

⭐ If you find this project interesting, feel free to explore the repository!
