### Video Link:-https://youtu.be/6EhFIewogOw

### Q1-Use the use case in the class: (a)Add more Dense layers to the existing code and check how the accuracy changes.
* Here first i imported pandas, Sequential and  Dense Activation.
* After that i imported the data **train_test_split.**
* And then i used **my_first_nn = Sequential()** to create a model.
* next i use **my_first_nn.add** to hide the layer.
* And after that i used **my_first_nn.add(Dense(1, activation='sigmoid'))** for output layer.
* Finally i print the accuracy by using **print(my_first_nn.summary())
print(my_first_nn.evaluate(X_test, Y_test))**

### Q2-Change the data source to Breast Cancer dataset * available in the source code folder and make required changes. Report accuracy of the model.
* In this program first i imported the **dataset = pd.read_csv('Breas Cancer.csv')** for the data info.
* After that i used **np.random.seed** for fast mathematical operations.
* And then i used **my_first_nn = Sequential()** to create a model.
* next i use **my_first_nn.add** to hide the layer.
* And after that i used **my_first_nn.add(Dense(1, activation='sigmoid'))** for output layer.
* Finally i print the accuracy as **0.147,0.937**

### Q3-Normalize the data before feeding the data to the model and check how the normalization change your accuracy fromsklearn.preprocessing importStandardScalersc =StandardScaler()
* Here first Normalize the data before feeding the data to the model and imported the data
* After that i used **sc=StandardScaler()** for the standard scaler.
* And then i used **my_first_nn = Sequential()** to create a model.
* next i use **my_first_nn.add** to hide the layer.
* And after that i used **my_first_nn.add(Dense(1, activation='sigmoid'))** for output layer.
* Finally i print the output as **0.167,0.965**

## Learnings:
* In this lesson i learned some basics about the deep learning.

## Remarks:
* Every thing looks good.


