# Machine Learning Performance Evaluation

## Overview
This repository contains a Jupyter notebook that demonstrates how to evaluate the performance of a machine learning model with respect to different dataset sizes using TensorFlow and Keras. It utilizes Convolutional Neural Networks (CNN) for processing and analyzing fish species images stored in MongoDB using GridFS. Performance metrics evaluated include accuracy, precision, recall, and F1 score.

**[📄 View Project Presentation (PDF)](docs/Project_Presentation.pdf)**

## Requirements
- Python 3.8+
- TensorFlow
- Keras
- PIL (Python Imaging Library)
- Seaborn (for data visualization)
- scikit-learn
- Matplotlib (for plotting results)
- MongoDB Software
- pymongo (including support for GridFS)

## Setup
MongoDB: Ensure you have MongoDB installed locally or access to a MongoDB Atlas cluster.

[Download MongoDB Community Server](https://www.mongodb.com/try/download/community)

To set up the virtual environment and install the necessary packages, follow these steps:
1. Ensure you have Python 3.8+ installed.
2. Create a virtual environment:
   python -m venv venv
   
3. Activate the virtual environment:
   - Windows:
     .\\venv\\Scripts\\activate
     
   - macOS and Linux:
     source venv/bin/activate
     
4. Install the required packages:
   pip install tensorflow keras pillow seaborn scikit-learn matplotlib beautifulsoup4 pymongo
   
5. Ensure MongoDB is installed and running on your system. Set up GridFS for managing large files or streaming data.

## Structure
- Experiments: The notebook runs experiments on dataset sizes of 250, 550, 1000, and 2000, plotting the respective performance metrics for each.
- Functions:
  - run_experiment: Uses TensorFlow and Keras to run the training and evaluation of the CNN model for a specified dataset size.
  - plot_comparative_results: Plots the performance metrics against the dataset size using Matplotlib and Seaborn.
  - store_images_gridfs: Function to store and manage large image files using GridFS.
  - fetch_balanced_images: Function to fetch and balance images from MongoDB using GridFS.

## Database Configuration
Data for the experiments, including web-scraped images, is stored in MongoDB. GridFS is used for managing large files and streaming data efficiently. Ensure your MongoDB instance is configured to allow connections from your local environment. Adjust the connection settings in the notebook to match your MongoDB configuration.

## Usage
To use the notebook, ensure that you have the required libraries installed in your virtual environment and MongoDB with GridFS is set up properly. You can run the notebook in a Jupyter environment and execute the cells to see the performance metrics plotted as the dataset size varies.

## Results
The results will show how the accuracy, precision, recall, and F1 score of the machine learning model vary with changes in the dataset size, providing insights into the model's scalability and efficiency.