# Content-Based Movie Recommendation System Using Machine Learning and Natural Language Processing

## About this Project
Movies are one of the most popular forms of entertainment, but finding a movie that matches our interests can sometimes be difficult, especially when there are thousands of movies to choose from.
To make this process easier, I developed a Content-Based Movie Recommendation System Using Machine Learning & NLP.
The main idea behind this project is to recommend movies based on their content and characteristics. The system analyses information such as movie genres, directors, writers, language, ratings and critics' reviews to identify movies that are similar to a selected movie.
For example, when a user enters a movie name such as Oppenheimer, the system finds and recommends other movies with similar content.

## Problem Statement
With a large number of movies available, users may find it difficult as well as time-consuming to discover movies that match their interests. Manually searching through different movie titles does not always provide relevant suggestions.

The purpose of this project is to develop a system that analyses movie information and automatically recommends similar movies based on their content.

## Objectives
- To collect and explore movie information and movie review datasets.
- To perform data cleaning & data preprocessing.
- To apply NLP techniques to movie-related text.
- To extract important features using TF-IDF.
- To combine textual & numerical movie features.
- To develop a Machine Learning model for identifying similar movies.
- To generate & evaluate the movie recommendations.

## Datasets Used
Two Rotten Tomatoes datasets were used in this project:
## 1. Rotten Tomatoes Movies Dataset
This dataset contains information about movies, including
- Movie ID & Title
- Genre
- Director & Writer
- Original Language
- Movie rating & rating content
- Audience score
- Tomato Meter
- Runtime
- Release dates & distributer
## 2. Rotten Tomatoes Movie Reviews Dataset
This dataset contains movie reviews information, including:
- Movie ID
- Review ID
- Review text
- Review creation date
- Review sentiment
  
  The datasets were cleaned and preprocessed before being combined using the movie ID as the common identifier.

## Technologies and Libraries Used
  - **Python:** Main programming language.
  - **Jupyter Notebook:** Development & Execution environment.
  - **Pandas:** Data manipulation & analysis.
  - **NumPy:** Numerical calculations.
  - **Matplotlib & Seaborn:** Data & statistical visualization.
  - **Scikit-learn:** Machine learning & feature scaling.
  - **TF-IDF:** Text feature extraction
  - **NearestNeighbors:** Finding similar movies
  - **Python regular expressions:** Text cleaning and preprocessing.
  - **Scipy:** Combining sparse feature matrices.
  - **Joblib:** Saving and loading the trained model.

## Project Implementation & Workflow
## 1. Data Loading
The two Rotten Tomatoes datasets were imported into Jupyter Notebook using Pandas. The datasets were examined to understand their structure and available information.
## 2. Exploratory Data Analysis (EDA)
Exploratory Data Analysis was performed to understand the datasets. This included checking:

- Dataset dimensions
- Column names & data types
- Missing values
- Duplicate records
- Statistical summaries

Visualizations were also created to understand audience score distributions, common genre entries and review sentiment distributions.

## 3. Data Cleaning & Preprocessing
The datasets were cleaned to improve data quality. This included:

- Removing duplicate records.
- Handling missing movie IDs & movie titles.
- Removing duplicate movie IDs while keeping the most complete movie record.
- Removing duplicate review IDs.
- Handling missing & empty review text.
- Converting numerical columns into appropriate data types.
- Converting release dates & review dates into datetime format.

## 4. Data Integration
The cleaned movie & review datasets were combined using the movie IDs. For each movie, up to five recent reviews were selected & combined into a single review text summary. Review counts & sentiment information were also calculated. 

## 5. Natural Language Processing (NLP)
Text pre-processing was performed on the movie review content. The cleaning process included:

- Converting text into lowercase.
- Removing URLs.
- Removing HTML tags.
- Removing punctuation & special characters.
- Removing unnecessary numbers.
- Removing extra spaces.

The cleaned review text was then combined with other movie attributes to create a movie content profile.  

## 6. Feature Engineering
Important textual & numerical features were selected.

**Textual features:**

- Genre
- Director
- Writer
- Original language
- Movie rating
- Rating content
- Distributor
- Cleaned critics' reviews

**Numerical features:**

- Audience Score
- Tomato Meter
- Runtime Minutes

Missing numerical values were handled using median imputation. Runtime was log-transformed, and MinMaxScaler was used to scale the numerical features between 0 and 1.

## 7. TF-IDF Feature Extraction
TF-IDF(Term Frequency-Inverse Document Frequency) was used to convert textual movie content into numerical representations. The vectorizer was configured with a maximum vocabulary size of 50,000 features and included both individual words and two-word phrases.

This allowed the system to represent movie content in a format that could be processed by the machine learning algorithm.

## 8. Building the Recommendation Model
The textual TF-IDF features and scaled numerical features were combined into a single matrix feature. The NearestNeighbors algorithm was then implemented using cosine distance to identify movies with similar content.

## 9 Generating Movie Recommendations
A recommendation function was developed to accept a movie title as input and identify similar movies from the dataset. The function returns movie details, including:

- Movie title
- Genre
- Director
- Audience score
- Tomato Meter
- Similarity score

The system also avoids recommending the selected movie itself.

## 10 Model Evaluation & Visualization
The recommendation system was tested using different movie titles. The evaluation included:

- Average similarity score.
- Total recommendations evaluated.
- Average recommendation diversity.
- Visualization of movie similarity scores.

## 11 Model saving & Verification
The trained recommendation model, TF-IDF vectorizer, numerical scalar, cleaned movie dataset and combined feature matrix were saved using Joblib and Pandas. The saved components were subsequently loaded to verify that the model could be reused.

## Results & Project Statistics
The final processed dataset and feature matrix produced the following results:

| Parameter | Result |
| --- | ---: |
| Total Movies processed | 141,687 |
| TF-IDF textual features | 50,000|
| Numerical features | 3 |
| Combined features | 50,003 |
| Average similarity score | 0.6689 |
|  Total Recommendations evaluated | 100 |

## How to Run the Project

- Clone or download this repository.
- Install the required python libraries using pip install -r.
- Place the two Rotten Tomatoes CSV datasets inside the Dataset folder.
- Open Jupyter Notebook.
- Open Content_Based_Movie_RS.ipynb.
- Run the notebook cells in sequence.



     



