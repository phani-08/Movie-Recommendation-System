Movie Recommendation System

Overview
This project is a Movie Recommendation System that suggests movies to users based on their preferences.
It uses datasets containing movie information and tags to provide personalized recommendations.

Project Structure

newapp/ → Application files (main code implementation)

project1/ → Additional scripts or experiments

templates/ → HTML templates (for web app interface)

new_movies_data1.csv → Dataset containing movie details

new_movies_data_with_tags1.csv → Dataset containing movies with user tags

Features

Recommends movies based on similarity of tags and metadata

Can be extended with collaborative filtering or content-based filtering

Includes datasets for testing and training

Web-based interface using Flask (if connected with templates/)

Tech Stack

Language: Python

Libraries: pandas, numpy, scikit-learn, Flask, matplotlib (optional for visualization)

Frontend: HTML/CSS (from templates/)

Getting Started

Clone the repository
git clone https://github.com/Phani-08/Movie-Recommendation-System.git

cd Movie-Recommendation-System

Install dependencies
pip install -r requirements.txt

Run the application
python app.py

Then open your browser at:
http://127.0.0.1:5000

Datasets

new_movies_data1.csv → Base dataset with movies

new_movies_data_with_tags1.csv → Dataset including tags for better recommendations

Notes

Make sure Python 3.x is installed

Create a requirements.txt file with the necessary modules (pandas, numpy, scikit-learn, Flask, etc.)

Place datasets in the same folder as the scripts

License
This project is licensed under the MIT License.
