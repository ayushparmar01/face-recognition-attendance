# Face Recognition Attendance System

## Description

This project is a simple face recognition-based attendance system built using Python. It uses the webcam to detect and recognize faces and automatically marks attendance with the current time.

I built this project to understand how computer vision works and how face recognition can be applied in real-world use cases like attendance systems.


## Features

* Real-time face detection using webcam
* Face recognition using stored images
* Automatic attendance marking
* Saves attendance with date and time in CSV file
* Displays name on screen when person is recognized

 

## Tech Used

* Python
* OpenCV
* face_recognition (dlib-based)
* NumPy
* CSV (for storing attendance)

 

## How to Run

1. Install Python (recommended version: 3.10 or 3.11)

2. Install required libraries
   pip install face_recognition
   pip install opencv-python
   pip install numpy

3. Install face recognition models (if required)
   pip install git+https://github.com/ageitgey/face_recognition_models

4. Add images inside a folder named `faces/`
   Example:
   faces/kartik.png
   faces/ayush.png

5. Run the file
   python facerecogition.py

 

## Project Structure

face-recognition-attendance/
│── faces/
│   ├── kartik.png
│   ├── ayush.png
│── facerecogition.py
│── README.md

 

## Output

* Opens webcam and detects faces
* Displays name with "present" on screen
* Creates a CSV file with date
* Stores attendance with time

 

## What I Learned

* Basics of computer vision using OpenCV
* Face detection and recognition concepts
* Working with real-time video input
* Handling data storage using CSV files

 

## Future Improvements

* Add database (MongoDB / SQLite)
* Build a GUI or web interface
* Improve accuracy with better models
* Add multiple user support

 

## Author

Ayush Parmar
