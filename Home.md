# Design choices

### ReLU
We use the rectified linear unit because it overcomes the vanishing gradient problem (which sigmoid and hyperbolic tangent activation functions suffer from) and allows the model to learn faster and better. ["A general problem with both the sigmoid and tanh functions is that they saturate. This means that large values snap to 1.0 and small values snap to -1 or 0 for tanh and sigmoid respectively. Further, the functions are only really sensitive to changes around their mid-point of their input, such as 0.5 for sigmoid and 0.0 for tanh... Once saturated, it becomes challenging for the learning algorithm to continue to adapt the weights to improve the performance of the model."](https://machinelearningmastery.com/rectified-linear-activation-function-for-deep-learning-neural-networks/#:~:text=The%20rectified%20linear%20activation%20function%20overcomes%20the%20vanishing%20gradient%20problem,learn%20faster%20and%20perform%20better.)

### Capacity of our CNN model 
The breadth and depth of our model

### Pooling Layers
The pooling layers are to help the model generalize and to reduce the computational cost. They summarize the output of the neighboring group of neurons so they reduce the overall model complexity. They also reduce the spatial dimension of the feature map. 

### Flatten Layer
Converting the data into a 1-D array to make connections with the final layer. 1-D array: (Batch.Size x (Img.W x Img.H x Kernel.Size)) The final classification model with the flatten layer is called a **fully-connected layer** 

### Dropout Layer
More complex networks often have overfitting problems that can be helped with a dropout layer. The dropout layer probabilistically drops out nodes in the network. 