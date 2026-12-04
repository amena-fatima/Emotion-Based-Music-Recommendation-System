# Emotion Based Music Recommendation System

## Project Overview

The Emotion Based Music Recommendation System is a Python-based application designed to identify human emotions and recommend music accordingly.

The current implementation uses facial emotion recognition to detect emotions from an uploaded image and displays matching songs based on the detected emotion.

## Features

- Upload an image containing a human face.
- Detect faces using OpenCV.
- Recognize facial emotions using a trained deep learning model.
- Display the predicted emotion.
- Recommend songs based on the detected emotion.
- Play selected songs through the application.

## Technologies Used

- Python
- OpenCV
- TensorFlow
- Keras
- Tkinter
- NumPy
- Imutils
- Playsound

## Project Structure

```text
Emotion-Based-Music-Recommendation-System/
│
├── DOCUMENTATION/
│
├── SOURCE CODE/
│   └── Emotion/
│       ├── Emotion.py
│       ├── test.py
│       ├── requirements.txt
│       ├── run.bat
│       ├── haarcascade_frontalface_default.xml
│       ├── _mini_XCEPTION.106-0.65.hdf5
│       └── images/
│
└── README.md
```

## How It Works

1. Upload an image containing a face.
2. Preprocess the image and detect the face.
3. Predict the emotion using the trained model.
4. Display the detected emotion.
5. Find matching songs from the songs folder.
6. Select and play a recommended song.

## Setup and Execution

1. Install a compatible Python environment.
2. Install the required dependencies.
3. Open the SOURCE CODE/Emotion folder.
4. Ensure the songs folder exists and contains compatible audio files.
5. Run the application:

```bash
python Emotion.py
```

## Note

The songs folder is not included in this repository. Users can add their own audio files locally. Song filenames must contain the corresponding emotion label so the application can identify matching songs.

## Documentation

Refer to the DOCUMENTATION folder for project details, diagrams, system design, testing, and other supporting materials.

## Author

Developed as an academic project.
