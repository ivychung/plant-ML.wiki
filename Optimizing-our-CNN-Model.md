## Resources with general tips
* [10 tips to improve your machine learning models with TensorFlow](https://medium.com/decathlontechnology/10-tips-to-improve-your-machine-learning-models-with-tensorflow-ba7c724761e2)
* [6 Ways to Improve Your ML Model Accuracy](https://towardsdatascience.com/6-ways-to-improve-your-ml-model-accuracy-ec5c9599c436)

## Fine-tuning the Hyperparameters
* [Tensorflow Keras Tuner](https://www.tensorflow.org/tutorials/keras/keras_tuner)
* [scikit-optimize](https://scikit-optimize.github.io/stable/)

## K-Fold Cross-Validation
The hold-out method is the easiest method in splitting the test and validation dataset as it requires training the model only once. This method, however, is not the most reliable as "the accuracy obtained for one test set can be very different from the accuracy obtained for a different test set" [source](https://medium.datadriveninvestor.com/k-fold-cross-validation-6b8518070833). 

To combat this, we decided to use the K-fold cross-validation. 

## AlexNet Implementation with Custom Dataset
* [Transfer Learning by Importing Pre-trained AlexNet model](https://towardsdatascience.com/transfer-learning-using-pre-trained-alexnet-model-and-fashion-mnist-43898c2966fb)