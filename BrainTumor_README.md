# Advance_Brain_Tumor_Classification_Detection_Deep-Learning

OVERVIEW

This project is a web-based application that detects brain tumors from MRI images using a deep learning model. Users can upload MRI scans through a Flask web interface and receive predictions about the presence of a tumor. The application also provides a feature to locate nearby hospitals.

Features:

Brain tumor detection using deep learning

Image preprocessing using OpenCV

Flask web interface for uploading MRI images

Hospital location search using Geoapify API

Real-time prediction results

Tech Stack

Python

TensorFlow / Keras

Flask

OpenCV

Pillow

Geopy

Geoapify API

Installation
1.Clone the repository
git clone https://github.com/your-username/Advance_Brain_Tumor_Classification_Detection_Deep-Learning.git
cd Advance_Brain_Tumor_Classification_Detection_Deep-Learning
2.Install dependencies
pip install -r requirements.txt
3.Run the application
python app.py
4.Open in browser
http://127.0.0.1:5000
How It Works

The user uploads an MRI scan image.

The image is preprocessed using OpenCV.

The trained deep learning model analyzes the image.

The system predicts whether a tumor is present.

Nearby hospitals can be searched using the integrated location API.

Future Improvements

Improve model accuracy using larger datasets

Add multiple tumor classification categories

Deploy the application to a cloud platform

Improve UI/UX of the web interface

License

This project is for educational purposes.