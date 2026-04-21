# Emotion Detection Application

This project implements an **Emotion Detection** application using the Watson NLP library. The application analyzes text input and identifies the dominant emotion expressed, including anger, disgust, fear, joy, and sadness.

## Features
- Emotion detection using Watson NLP Emotion Predict API
- Web-based interface built with Flask
- Formatted output with emotion scores and dominant emotion
- Error handling for blank/invalid input
- Unit testing for all five emotion categories
- Static code analysis with Pylint (score: 10/10)

## Project Structure
```
EmotionDetection/
    __init__.py
    emotion_detection.py
server.py
test_emotion_detection.py
templates/
    index.html
static/
    mywebscript.js
```

## How to Run
1. Start the server: `python server.py`
2. Open your browser and navigate to `http://localhost:5000`
3. Enter text in the input field and click "Run Sentiment Analysis"
