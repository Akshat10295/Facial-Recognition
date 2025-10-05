# **Real-Time Facial Recognition with Siamese Networks**

This project implements a real-time facial recognition system using a Siamese Neural Network built with TensorFlow and Keras. The model is trained to differentiate between faces and can verify an individual's identity through a webcam feed.

## **Table of Contents**

* [Key Features](https://www.google.com/search?q=%23key-features)  
* [How It Works](https://www.google.com/search?q=%23how-it-works)  
* [Model Architecture](https://www.google.com/search?q=%23model-architecture)  
* [Technologies Used](https://www.google.com/search?q=%23technologies-used)  
* [Project Setup](https://www.google.com/search?q=%23project-setup)  
* [How to Use](https://www.google.com/search?q=%23how-to-use)  
* [Dataset Details](https://www.google.com/search?q=%23dataset-details)

## **Key Features**

* **Real-Time Verification**: Uses OpenCV to capture video feed and verify faces in real-time.  
* **High Accuracy**: Leverages a deep Siamese network architecture to learn intricate facial features, resulting in robust and accurate predictions.  
* **One-Shot Learning**: Capable of recognizing a person after being trained on just a few images of their face.  
* **Easy to Use**: The system is designed with a straightforward verification process—just look at the camera and press a key.

## **How It Works**

The core of this project is a **Siamese Network**, which is a special type of neural network that learns to compute a similarity score between two input images. Instead of classifying an image, it learns to determine if two images are of the same person.

The process is broken down into these steps:

1. **Data Collection**: The system is trained on three types of images:  
   * **Anchor**: Base images of the person to be recognized.  
   * **Positive**: Different images of the same person (the anchor).  
   * **Negative**: Images of different, unknown people.  
2. **Training**: The Siamese model is trained on pairs of these images. It learns to minimize the distance between anchor and positive images while maximizing the distance between anchor and negative images.  
3. **Verification**: For real-time verification, the live webcam image is compared against a pre-saved "verification" image of the authorized person. If the similarity score is above a set threshold, the identity is verified.

## **Model Architecture**

The model is composed of three main parts:

1. **Embedding Network**: A deep convolutional neural network (CNN) that processes an input image and converts it into a 4096-dimensional feature vector (embedding).  
2. **L1 Distance Layer**: A custom layer that takes the embeddings of two images and calculates the absolute difference between them, acting as a similarity metric.  
3. **Classifier**: A final dense layer with a sigmoid activation function that outputs a probability score (from 0 to 1\) indicating whether the two images are of the same person.

## **Technologies Used**

* **Python**: Core programming language.  
* **TensorFlow & Keras**: For building and training the deep learning model.  
* **OpenCV**: For real-time image and video capture.  
* **NumPy**: For numerical operations and data manipulation.  
* **Matplotlib**: For data visualization.  
* **Jupyter Notebook**: For model development and experimentation.

## **Project Setup**

To get this project running on your local machine, follow these steps.

1. **Clone the Repository**  
   git clone \[https://github.com/your-username/your-repo-name.git\](https://github.com/your-username/your-repo-name.git)  
   cd your-repo-name

2. Create Data Directories  
   You must create the following folder structure in the root of the project to store the training images:  
   data/  
   ├── anchor/  
   ├── positive/  
   └── negative/

3. **Create a Virtual Environment** (Recommended)  
   python \-m venv venv  
   source venv/bin/activate  \# On Windows, use \`venv\\Scripts\\activate\`

4. **Install Dependencies**  
   pip install tensorflow opencv-python matplotlib

## **How to Use**

1. **Gather Your Image Data**:  
   * **Anchor & Positive Images**: Run the data collection cells in the Jupyter notebook to capture images of yourself using your webcam. Save them into the data/anchor and data/positive folders respectively.  
   * **Negative Images**: Populate the data/negative folder with images of unknown faces. See the [Dataset Details](https://www.google.com/search?q=%23dataset-details) section below.  
2. **Train the Model**: Run the training cells in the Jupyter Notebook to train the Siamese network on the collected data. This will generate a siamesemodelv2.h5 file.  
3. **Run Real-Time Verification**:  
   * Execute the final cells of the notebook to start the webcam.  
   * Position your face in the frame.  
   * Press the **'v'** key to perform verification. The console will output True or False.

## **Dataset Details**

This model learns by comparing your face to a wide variety of other faces.

* **Anchor/Positive Data**: These are images of **your face**, which you will collect using your webcam via the notebook. You should aim for about 300 images in each folder, capturing various angles and lighting conditions.  
* **Negative Data**: These are images of **unknown faces**. A great source for this is the **Labeled Faces in the Wild (LFW)** dataset.  
  * You can download it from [Kaggle](https://www.kaggle.com/datasets/jessicali9530/lfw-dataset) or the [official university website](https://www.google.com/search?q=http://vis-www.cs.umass.edu/lfw/).  
  * After downloading and extracting, copy a few hundred images from the dataset into the data/negative directory you created. This will teach the model what "not you" looks like.