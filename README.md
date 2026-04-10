# 🎬 Movie Recommender System

## 📖 Overview

This project is a **Movie Recommender System** built using machine learning techniques to suggest movies similar to a user's selected movie. The system analyzes movie metadata such as genres, keywords, cast, crew, and plot overview to compute similarity scores and recommend the top 5 most similar movies.

The recommendations are powered by a content-based filtering approach, where movies are represented as vectors based on their textual features, and cosine similarity is used to find the closest matches.

## 🎯 Purpose

The purpose of this project is to provide users with personalized movie recommendations based on their preferences. By leveraging the TMDB (The Movie Database) dataset, the system helps users discover new movies that align with their tastes, enhancing their movie-watching experience. 🍿

Key goals:
- 🎯 Demonstrate content-based recommendation algorithms.
- 🧠 Showcase data preprocessing, feature engineering, and machine learning in Python.
- 🌐 Provide an interactive web interface for easy access to recommendations.

## ✨ Features

- 🌐 **Interactive Web App**: Built with Streamlit for a user-friendly interface.
- 🎥 **Movie Selection**: Dropdown menu to select from a list of movies.
- 🎞️ **Recommendations**: Displays top 5 recommended movies with posters fetched from TMDB API.
- 🔍 **Similarity Calculation**: Uses cosine similarity on vectorized movie tags.
- 📊 **Data Processing**: Includes text preprocessing like stemming and stop-word removal.

## 🛠️ Technologies and Libraries Used

- 🐍 **Programming Language**: Python
- 🌐 **Web Framework**: Streamlit (for the interactive app)
- 📈 **Data Processing**: Pandas, NumPy
- 🤖 **Machine Learning**: Scikit-learn (for vectorization and similarity computation)
- 📝 **Natural Language Processing**: NLTK (for text stemming)
- 🔗 **API Integration**: Requests (for fetching movie posters from TMDB API)
- 💾 **Data Serialization**: Pickle (for saving and loading processed data)
- 📁 **Dataset**: TMDB 5000 Movies and Credits CSV files

## 🚀 Installation

1. 📥 **Clone the Repository**:
   ```
   git clone <repository-url>
   cd movie-recommender-system
   ```

2. 🐳 **Create a Virtual Environment**:
   ```
   python -m venv venv
   # On Windows:
   venv\Scripts\activate
   ```

3. 📦 **Install Dependencies**:
   ```
   pip install -r requirements.txt
   ```

4. ⚙️ **Run the Model Script** (to generate pickled data):
   ```
   python model.py
   ```

5. ▶️ **Run the App**:
   ```
   streamlit run app.py
   ```

## 📋 Usage

1. 🌍 Open the Streamlit app in your browser.
2. 🎭 Select a movie from the dropdown menu.
3. 🔘 Click "Show Recommendations" to get suggestions.
4. 👀 View the recommended movies with their posters.

## 📊 Data Source

The project uses the TMDB 5000 dataset, which includes:
- 🎬 `tmdb_5000_movies.csv`: Movie details like title, overview, genres, etc.
- 👥 `tmdb_5000_credits.csv`: Cast and crew information.

Data is sourced from [Kaggle TMDB 5000 Movie Dataset](https://www.kaggle.com/datasets/tmdb/tmdb-movie-metadata). 📈

## 📂 Project Structure

```
movie-recommender-system/
├── app.py                 # 🌐 Streamlit web app
├── model.py               # 🤖 Data processing and model training script
├── requirements.txt       # 📦 Python dependencies
├── README.md              # 📄 Project documentation
├── data/
│   ├── tmdb_5000_movies.csv
│   └── tmdb_5000_credits.csv
└── venv/                  # 🐍 Virtual environment (created during setup)
```

## 🤝 Contributing

Feel free to fork the repository and submit pull requests for improvements or bug fixes. 💡

## 📜 License

This project is licensed under the MIT License. 🏆
