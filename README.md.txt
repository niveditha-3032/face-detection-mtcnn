# Face Detection using MTCNN

## Overview
This project detects human faces in images using MTCNN.

## Features
- Detects multiple faces
- Draws bounding boxes
- Calculates precision, recall, F1 score

## Tech Stack
- Python
- OpenCV
- MTCNN

## How to Run
pip install -r requirements.txt

Run the notebook

## Results
Precision is lower due to relaxed detection thresholds, which increases recall but also increases false positives.