# Design choices

### Capacity of our CNN model 
The breadth and depth of our model

### Pooling Layers
The pooling layers are to help the model generalize and to reduce the computational cost. They summarize the output of the neighboring group of neurons so they reduce the overall model complexity. They also reduce the spatial dimension of the feature map. 

### Flatten Layer
Converting the data into a 1-D array to make connections with the final layer. 1-D array: (Batch.Size x (Img.W x Img.H x Kernel.Size)) The final classification model with the flatten layer is called a **fully-connected layer** 

### Dropout Layer
More complex networks often have overfitting problems that can be helped with a dropout layer. The dropout layer probabilistically drops out nodes in the network. 