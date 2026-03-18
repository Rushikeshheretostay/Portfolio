# Education Recommendation System (Machine Learning)

This project is a machine learning based recommendation system designed to suggest suitable career paths and fields of study for students based on their academic performance and personal attributes.

The system analyzes subject scores, extracurricular involvement, study habits, and attendance patterns to predict the most suitable career aspiration using a trained classification model.

The application is built using Flask and provides recommendations through a simple web interface.

---

## Dataset

The dataset used for this project contains academic and personal information about students enrolled in an academy.
It includes subject scores along with behavioral and activity-related attributes that help determine suitable career paths.

The dataset was obtained from Kaggle and used to train a machine learning classification model for predicting career aspirations.

---

# Dataset Features

# Student Information

*id – Unique identifier for each student
*first_name – Student's first name
*last_name – Student's last name
*gender – Gender of the student

# Academic Performance

*math_score – Marks obtained in Mathematics
*physics_score – Marks obtained in Physics
*chemistry_score – Marks obtained in Chemistry
*biology_score – Marks obtained in Biology
*english_score – Marks obtained in English
*history_score – Marks obtained in History
*geography_score – Marks obtained in Geography

# Student Activities

*part_time_job – Indicates whether the student has a part-time job
*extracurricular_activities** – Participation in extracurricular activities
*weekly_self_study_hours** – Average hours spent on self-study per week
*absence_days – Total number of absence days

### Target Variable

*career_aspiration – The predicted career path recommended by the machine learning model.
