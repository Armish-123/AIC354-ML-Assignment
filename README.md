# AIC354-ML-Assignment

Machine Learning Fundamentals (AIC354), COMSATS University Islamabad, Sahiwal Campus
Name: Armish Fatima | Reg. No: SP24-BCS-096

This repository has my Assignment 3 on Clustering and Artificial Neural Networks.

## Introduction

**Clustering** is used to group similar data when we do not have labels. I studied three methods: K-Means, Hierarchical clustering and DBSCAN.

**Artificial Neural Networks (ANN)** are models made of layers of neurons. They learn by changing their weights and biases again and again to reduce the error.

![Clustering](Images/Clustering.png)

![ANN and Backpropagation](Images/ANN-Backpropagation.png)

## What I learned

### Clustering
Clustering means making groups of data that are similar to each other, without having any labels. It is a type of unsupervised learning and is used to find hidden patterns in data. In K-Means we choose K in advance and the points are grouped around centres. Hierarchical clustering makes a tree called dendrogram by joining or splitting groups, so we can decide the number of groups later. DBSCAN makes groups from areas where points are close together and treats far away points as noise, and it can find groups of any shape. A real life use is customer segmentation. Online shops group customers by what they buy and spend, and then they plan different offers for each group.

### ANN and Backpropagation
An artificial neural network is made of an input layer, hidden layers and an output layer, and the layers are joined by connections. Every connection has a weight which shows the importance of an input, and every neuron has a bias. An activation function like sigmoid or ReLU is applied on the result so that the network can learn complex things, not only straight lines. In forward propagation the input goes through the layers and gives a prediction. Then the loss function checks how far the prediction is from the real answer. In backpropagation this error goes backward and the gradient of each weight and bias is found. With gradient descent the weights are changed a little bit in the right direction. When this is repeated many times the loss becomes smaller and the network learns.

## Files
- Assignment-03.pdf : my solved assignment
- Assignment-03.ipynb : Google Colab code
- Images : diagrams
