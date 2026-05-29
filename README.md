# Plant Disease Classification using Deep Learning

This project is a Deep Learning based Plant Disease Classification system developed using PyTorch and Gradio. The model is trained on the PlantVillage dataset and can classify multiple plant leaf diseases from uploaded images.

## Features

* Detects 38 different plant disease classes
* Built using ResNet9 architecture in PyTorch
* Gradio web interface for easy image upload and prediction
* GPU support using CUDA
* Real-time disease prediction from leaf images

## Technologies Used

* Python
* PyTorch
* Torchvision
* Gradio
* NumPy
* Pandas
* Matplotlib

## Dataset

Dataset used: PlantVillage Dataset

Download Dataset:
https://www.kaggle.com/datasets/vipoooool/new-plant-diseases-dataset

After downloading, place the dataset folder in your local project directory.

## Project Structure

plant-disease-classification/
│
├── app.py
├── plant-disease-classification-resnet-99-2.ipynb
├── plant-disease-model-complete.pth
├── requirements.txt
├── README.md
└── sample_images/

## Installation

1. Clone the repository

git clone https://github.com/your-username/plant-disease-classification.git

2. Move into the project directory

cd plant-disease-classification

3. Install required packages

pip install -r requirements.txt

## Run the Application

python app.py

The Gradio interface will open in your browser.

## Model

The model uses a custom ResNet9 architecture trained on the PlantVillage dataset for multi-class plant disease classification.

## Sample Predictions

* Apple Cedar Rust
* Tomato Yellow Leaf Curl Virus
* Potato Early Blight
* Healthy Leaves

## Future Improvements

* Mobile deployment
* Disease treatment recommendations
* Higher accuracy models
* Real-time camera support

## Author

Avinash A
LinkedIn: https://www.linkedin.com/in/avinash-arivazhagan1243/
