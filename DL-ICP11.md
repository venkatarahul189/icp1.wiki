### Video explanation Link:-https://youtu.be/DTMLJT966rU
### (Q1)- Follow the instruction below and then report how the performance changed.(apply all at once)
* Here first i imported all the libraries like this as given.
```
import numpy
from keras.datasets import cifar10
from keras.models import Sequential
from keras.layers import Dense
from keras.layers import Dropout
from keras.layers import Flatten
from keras.constraints import maxnorm
from keras.optimizers import SGD
from keras.layers.convolutional import Conv2D
from keras.layers.convolutional import MaxPooling2D
from keras.utils import np_utils
from keras import backend as K
```
* And after that i just implement all the given performance like convolutional layer, dropout layer and max pooling layer as well with the values of 32,64,128 as shown.
```
model = Sequential()
model.add(Conv2D(32, (3, 3), input_shape=(32, 32, 3), padding='same', activation='relu', kernel_constraint=maxnorm(3)))
model.add(Dropout(0.2))
model.add(Conv2D(32, (3, 3), activation='relu', padding='same', kernel_constraint=maxnorm(3)))
model.add(MaxPooling2D(pool_size=(2, 2)))
model.add(Conv2D(64, (3, 3), activation='relu', padding='same', kernel_constraint=maxnorm(3)))
model.add(Dropout(0.2))
model.add(Conv2D(64, (3, 3), activation='relu', padding='same', kernel_constraint=maxnorm(3)))
model.add(MaxPooling2D(pool_size=(2, 2)))
model.add(Conv2D(128, (3, 3), activation='relu', padding='same', kernel_constraint=maxnorm(3)))
model.add(Dropout(0.2))
model.add(Conv2D(128, (3, 3), activation='relu', padding='same', kernel_constraint=maxnorm(3)))
model.add(MaxPooling2D(pool_size=(2, 2)))
```
* And then i used the flatten layer here
```
model.add(Flatten())
```
* After that finally i used a fully connected layer for the activation of rectifier and softmax function as shown.
```
model.add(Dense(1024, activation='relu', kernel_constraint=maxnorm(3)))
model.add(Dropout(0.2))
model.add(Dense(512, activation='relu', kernel_constraint=maxnorm(3)))
model.add(Dropout(0.2))
model.add(Dense(num_classes, activation='softmax'))
```
* And the accuracy of the source code you have given is 70.76 and after the performance i got 80.46, So here the performance is changed.
### (Q3)- Visualize Loss and Accuracy using the history object
* Here in the first i imported all the libraries.
* And then i visualize the loss and accuracy by using the history object like this as shown.
```
plt.plot(history.history['loss'])
plt.plot(history.history['val_loss'])
plt.title('Model loss')
plt.ylabel('Loss')
plt.xlabel('Epoch')
plt.legend(['Train', 'Test'], loc='upper left')
plt.show()
```
### Learnings:-
* In this lesson i learned about the image classification with CNN like how to train and evalute the model.

### Remarks:-
* Every thing looks good.