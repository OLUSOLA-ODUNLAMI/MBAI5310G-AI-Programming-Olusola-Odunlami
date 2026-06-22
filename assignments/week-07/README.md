# **Applied Deep Learning – CNN Concepts**
## **Task Overview**
This submission explores the fundamental concepts of Convolutional Neural Networks (CNNs) and their application in image classification tasks. The objective is to understand how CNNs process image data, extract features, and make predictions compared to traditional dense neural networks.

It is based on theoretical questions covering key CNN concepts such as convolution, feature maps, pooling, activation functions, and model evaluation techniques.

## **Business / Learning Problem**
The purpose of this assignment is to understand how deep learning models, specifically Convolutional Neural Networks, are used for image classification tasks. Image classification plays an important role in real-world applications such as medical imaging, object detection, autonomous systems, and fashion recommendation systems.

## **Key Concepts Covered**
### **Image Classification**
Image classification refers to the process of assigning a label to an image based on its visual content. 

### **Dense Networks vs CNNs**
Dense networks are not ideal for image data because they flatten images and ignore spatial relationships between pixels. CNNs are more suitable because they preserve spatial structure and can detect patterns such as edges and shapes.

### **Convolution and Filters**
Convolution is the process of sliding a filter (kernel) over an image to extract important features. Filters detect patterns such as edges, textures, and shapes.

### **Feature Maps**
Feature maps are the outputs of convolution operations. They highlight where specific features appear in an image after applying a filter.

### **Weight Sharing**
Weight sharing allows the same filter to be applied across different parts of the image. This reduces the number of parameters and helps the model detect features regardless of their position.

### **ReLU Activation Function**
ReLU replaces negative values with zero while keeping positive values unchanged.
Input: `[-3, 0, 2, 5]`
Output: `[0, 0, 2, 5]`

### **Max Pooling**
Max pooling reduces the size of feature maps by selecting the maximum value from small regions. This reduces computation and helps retain important features.

### **Image Reshaping in CNNs**
Images are reshaped from 28 × 28 to 28 × 28 × 1 because CNNs require a channel dimension. 

### **Training, Validation, and Test Data**
* Training data is used to train the model
* Validation data is used to tune and monitor performance
* Test data is used for final evaluation on unseen data

### **Overfitting**
Overfitting occurs when a model performs very well on training data but poorly on validation data. This means the model has memorized the training data instead of learning general patterns.

## **Summary**
This submission provides a foundational understanding of Convolutional Neural Networks and their role in image classification. It explains how CNNs differ from dense networks, how features are extracted from images, and how models are evaluated to ensure good generalisation. These concepts form the basis for more advanced deep learning applications in computer vision.

## **Files in This Repository**
* `cnn_concepts_assignment.md` 
* `README.md` 

## **Tools and Concepts Used**
* Convolutional Neural Networks (CNNs)
* Deep Learning Concepts
* Image Classification Theory
* ReLU Activation Function
* Max Pooling
