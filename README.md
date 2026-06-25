# 🎬 Movie Recommendation System

A content-based movie recommendation system built using Machine Learning and Natural Language Processing (NLP). The system recommends movies similar to a user's favorite movie by analyzing movie metadata such as genres, keywords, cast, director, tagline, and language.

## 📌 Project Overview

With thousands of movies available across different genres and platforms, finding relevant content can be overwhelming. This project helps users discover similar movies based on their preferences.

The recommendation engine uses:

* TF-IDF Vectorization
* Cosine Similarity
* Content-Based Filtering
* Fuzzy String Matching (Difflib)

to generate personalized movie recommendations.

---

## 🚀 Features

* Content-Based Recommendation System
* Movie Similarity Analysis
* TF-IDF Text Vectorization
* Cosine Similarity Scoring
* Fuzzy Search for Incorrect Movie Names
* Top 30 Similar Movie Recommendations
* Uses Multiple Movie Attributes for Better Recommendations

---

## 🛠️ Technologies Used

### Programming Language

* Python

### Libraries

* Pandas
* NumPy
* Scikit-Learn
* Difflib

### Machine Learning Concepts

* Natural Language Processing (NLP)
* TF-IDF Vectorization
* Cosine Similarity
* Content-Based Filtering

---

## 📂 Dataset Information

Dataset Size:

* 4,803 Movies
* 24 Features

### Features Used

| Feature           | Description              |
| ----------------- | ------------------------ |
| Genres            | Movie categories         |
| Keywords          | Important movie keywords |
| Tagline           | Movie description        |
| Original Language | Movie language           |
| Title             | Movie title              |
| Cast              | Actors and actresses     |
| Director          | Director information     |

---

## ⚙️ Project Workflow

### 1. Data Preprocessing

Missing values are replaced with empty strings.

```python
movies[feature] = movies[feature].fillna('')
```

### 2. Feature Engineering

Selected features are combined into a single text column.

```python
combined_features = (
    movies['genres'] + ' ' +
    movies['keywords'] + ' ' +
    movies['tagline'] + ' ' +
    movies['original_language'] + ' ' +
    movies['title'] + ' ' +
    movies['cast'] + ' ' +
    movies['director']
)
```

### 3. TF-IDF Vectorization

Convert text data into numerical vectors.

```python
vectorizer = TfidfVectorizer()
feature_vectors = vectorizer.fit_transform(combined_features)
```

### 4. Similarity Calculation

Generate similarity scores using Cosine Similarity.

```python
similarity = cosine_similarity(feature_vectors)
```

Similarity Matrix Shape:

```text
(4803, 4803)
```

### 5. Movie Matching

Find the closest movie title entered by the user.

```python
find_close_match = difflib.get_close_matches(
    movie_name,
    list_of_all_titles
)
```

### 6. Recommendation Generation

Movies are ranked according to similarity scores and the top recommendations are displayed.

---

## 🔄 Recommendation Pipeline

```text
Movie Dataset
      │
      ▼
Data Cleaning
      │
      ▼
Feature Selection
      │
      ▼
Feature Combination
      │
      ▼
TF-IDF Vectorization
      │
      ▼
Cosine Similarity Matrix
      │
      ▼
User Input Movie
      │
      ▼
Closest Match Search
      │
      ▼
Top Similar Movies Recommended
```

---

## 💻 Example Output

### Input

```text
Enter your favourite movie name:
iron man
```

### Output

```text
Movies suggested for you are:

1. Iron Man
2. Iron Man 2
3. Iron Man 3
4. The Avengers
5. Captain America: Civil War
...
```

### Another Example

```text
Input:
incredible
```

```text
Output:

1. The Incredibles
2. GoldenEye
3. Beer League
4. Mission: Impossible - Ghost Protocol
5. Spy Kids 2: The Island of Lost Dreams
...
```

---

## 📊 Algorithms Used

### TF-IDF (Term Frequency - Inverse Document Frequency)

TF-IDF converts textual movie information into numerical vectors while assigning importance to meaningful words.

### Cosine Similarity

Measures similarity between movie vectors.

Formula:

```text
Cosine Similarity = A·B / (||A|| × ||B||)
```

Where:

* 1 = Highly Similar
* 0 = Completely Different

---

## 🎯 Learning Outcomes

Through this project I learned:

* Natural Language Processing (NLP)
* Feature Engineering
* TF-IDF Vectorization
* Cosine Similarity
* Recommendation Systems
* Data Preprocessing Techniques
* Machine Learning Workflow

---

## 🔮 Future Improvements

* Streamlit Web Application
* Movie Poster Integration using TMDB API
* Hybrid Recommendation System
* Collaborative Filtering
* User Authentication
* Deep Learning Based Recommendations

---

## 📁 Project Structure

```text
movie-recommendation-system/
│
├── Movie_Recommendation_System.ipynb
├── movies.csv
├── README.md
└── requirements.txt
```

---

## 👨‍💻 Author

**Anshul Nangru**

BCA Student | Machine Learning Enthusiast

GitHub: https://github.com/anshulnangru

---

## ⭐ Support

If you found this project useful, please consider giving it a star on GitHub.
