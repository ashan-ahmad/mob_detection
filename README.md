# Mob Detection with YOLOv8

This project demonstrates mob detection using image classification with the YOLOv8 model. The workflow includes dataset extraction, image resizing, training a classifier, and saving results.

## Features

- Extracts and preprocesses image datasets from RAR archives.
- Resizes images for YOLOv8 compatibility.
- Trains a YOLOv8 classifier for mob detection.
- Saves trained models and results to Google Drive.

## Requirements

- Python 3.7+
- Google Colab (recommended)
- ultralytics (YOLOv8)
- PIL (Pillow)
- Access to a GPU (for training)

## Setup & Usage

1. **Upload Dataset**: Place your dataset RAR file in Google Drive.
2. **Run Notebook**: Open the notebook in Google Colab and execute cells sequentially.
3. **Image Preprocessing**: Images are resized to 640x640 pixels.
4. **Training**: YOLOv8 classifier is trained for 20 epochs.
5. **Saving Results**: Trained models and results are copied to Google Drive.

## File Structure

- `Copy of Untitled0.ipynb`: Main notebook for mob detection workflow.
- `Dataset/`: Contains training and test images.
- `runs/`: YOLOv8 training results.
- `MFiles/`: Backup of models and results.

## References

- [Ultralytics YOLOv8 Documentation](https://docs.ultralytics.com/)
- [Pillow Documentation](https://pillow.readthedocs.io/en/stable/)

## License

This project is for educational purposes.
