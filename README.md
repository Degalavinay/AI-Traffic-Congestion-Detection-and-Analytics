# AI Traffic Congestion Detection and Analytics

This project implements a real-time vehicle detection system using YOLO (You Only Look Once) and Streamlit. It detects various types of vehicles (Auto, Bike, Bus, Car, Truck) in uploaded video files.

## Features

- **Video Upload**: Supports MP4, AVI, MOV, and MKV formats.
- **Object Detection**: Uses a custom trained YOLO model (`best.pt`) to detect vehicles.
- **Live Visualization**: Shows detection bounding boxes on video frames in real-time.
- **Statistics**: Displays video fps, resolution, and total frames.
- **Counting**: Counts the number of vehicles per class (Auto, Bike, Bus, Car, Truck).
- **Download**: Allows downloading the processed video with bounding boxes.

## Prerequisites

- Python 3.8+
- [Git](https://git-scm.com/)

## Installation

1.  Clone the repository or download the project files.
2.  Navigate to the project directory:

    ```bash
    cd path/to/Traffic_Project
    ```

3.  Install the required dependencies:

    ```bash
    pip install -r requirements.txt
    ```

## Usage

1.  Ensure the YOLO model file `best.pt` is in the project root directory. *Note: You may need to update the `MODEL_PATH` in `App.py` if your path differs.*

2.  Run the Streamlit application:

    ```bash
    streamlit run App.py
    ```

3.  The application will open in your default web browser.
4.  Upload a video file to start detection.

## Project Structure

- `App.py`: Main application code using Streamlit and Ultralytics YOLO.
- `best.pt`: Trained YOLO model weights (ensure this file exists).
- `requirements.txt`: Python package dependencies.
- `.gitignore`: Files and directories ignored by Git.

## Troubleshooting

- **Model Not Found**: If you see a "Model not found" error, verify that `best.pt` is in the correct location and check the `MODEL_PATH` variable in `App.py`.
- **Permission Errors**: If you encounter issues with temporary file deletion, the app will retry automatically.

## License

[Add License Information Here]
