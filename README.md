
# YOLOv5 MNIST 
This repository contains a modified version of the YOLOv5 object detection framework, specifically configured to work with the MNIST handwritten digit dataset.

Project Structure

Based on the archive contents, the repository is organized as follows:
yolov5-master/: The root directory containing the core YOLOv5 source code.
datasets/mnist/: Contains the MNIST dataset images and raw data.
train/: Training images categorized by digit (0–9).
MNIST/raw/: Original binary files like `t10k-images-idx3-ubyte`.
models/: Configuration files (YAML) for various YOLOv5 model architectures (e.g., yolov5s.yaml, yolov5m.yaml).
utils/: Helper scripts for data loading, augmentation, and general utility functions.
prepare_mnist.py: A specialized script for processing the MNIST data into a format compatible with YOLOv5 training.
train.py: The main script used to train the object detection model.
detect.py: Script used for running inference on new images or videos.

1. Requirements

Ensure you have the necessary dependencies installed. You can typically install them using:
bash
pip install -r requirements.txt

2. Data Preparation

Before training, you need to prepare the MNIST dataset. Use the provided utility script:
bash
python prepare_mnist.py

3. Training
To start training a model (e.g., YOLOv5s) on the MNIST data:
bash
python train.py --img 640 --batch 16 --epochs 50 --data mnist.yaml --weights yolov5s.pt

4. Inference
To detect digits in an image:

bash
python detect.py --weights runs/train/exp/weights/best.pt --source path/to/your/image.jpg

Dataset Information
The dataset included in this archive is the standard **MNIST dataset**, which consists of 70,000 grayscale images of handwritten digits (0–9). In this project, these are treated as objects to be detected and classified.
