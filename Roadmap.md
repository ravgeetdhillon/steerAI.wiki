# SteerAI

## Aim

Our aim is to create a self driving car. We get the screenshot of the game environment and predict what action should be taken in the form of key strokes.

So our AI will run on the following function:

![Basic function for the SteerAI](basic-function-steer-ai.png)

Here, x is the input in the form of the image and y is the output in the form of steering action to be performed.

## Roadmap

#### Collecting the data

1. Collect the dataset in the form of the images and record the key strokes for each image.

2. Augement the dataset by applying some image transformations to enhance and enlarge the dataset.

3. Balance the dataset by having equal amount of data items for each kind of action.

4. Divide the dataset into 3:1 ratio of training and testing purpose.

#### Training the model

1. Train the model and try to achieve a higher accuracy.

2. For this kind of project, Convolutional Neural Network(CNN) is the best bet. The underlying model would be uploaded soon.

#### Testing the model

1. The model can then be tested for its accuracy.

2. Based on the results of the testing, introduce some changes in the model to suit our own needs.

## Relevent Links

* [https://pythonprogramming.net/introduction-deep-learning-neural-network-pytorch/](https://pythonprogramming.net/introduction-deep-learning-neural-network-pytorch/)

* [https://medium.com/data-science-group-iitr/building-a-convolutional-neural-network-in-python-with-tensorflow-d251c3ca8117](https://medium.com/data-science-group-iitr/building-a-convolutional-neural-network-in-python-with-tensorflow-d251c3ca8117)

* [https://www.analyticsvidhya.com/blog/2018/12/guide-convolutional-neural-network-cnn/](https://www.analyticsvidhya.com/blog/2018/12/guide-convolutional-neural-network-cnn/)
