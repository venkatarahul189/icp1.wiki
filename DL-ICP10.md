### video explanation- https://youtu.be/LPFWm888yl8
### Q1.In the code provided, there are three mistake which stop the code to get run successfully; find those mistakes and explain why they need to be corrected to be able to get the code run
* Here first i imported all the libraries as shown
```from keras.models import Sequential
from keras import layers
from keras.preprocessing.text import Tokenizer
import pandas as pd
from sklearn import preprocessing
from sklearn.model_selection import train_test_split
```
* And after that i find all the three mistakes which have been shown here.
* The first one is here i dropped unnecessary label from the dataset
```
df = df[df['label']!='unsup']
```
* And then the second mistake i made here is changing number of neuron 3 to 2 as we have only two labels Pos and Neg as shown here
```
model.add(layers.Dense(2, activation='sigmoid')) 
``` 
* Finally i have printed a ouput by using model evaluate
```
test_loss, test_acc = model.evaluate(X_test, y_test)
print(test_acc)
```

### Q2.Add embedding layer to the model, did you experience any improvement?
* Here also the same as the first code first i imported all the libraries.
* After that i imported
```
from keras.layers import Embedding, Flatten
```
* Then i make padding to it
 ```
padded_train = pad_sequences(X_train_tokens,maxlen=max_review_len)
paded_test = pad_sequences(X_test_tokens,maxlen=max_review_len)
```
* And then i add embedding layer to the model as you seen here
```
model.add(Embedding(vocab_size, 50, input_length=max_review_len))
model.add(Flatten())
```
* And finally i printed the output and there is no improvement i experienced.

### Q3.Apply the codeon 20_newsgroup data set we worked in the previous classes
* Here also similar to the both codes first imported all the libraries
* After that i imported the fetch_20 newsgroups as you seen here 
```
fromsklearn.datasets importfetch_20newsgroups
```
* And then everything is equal to the given source code 
```
newsgroups_train =fetch_20newsgroups(subset='train', shuffle=True, categories=categories,)
```
* Here i make it as
```
ctg = ['alt.atheism', 'sci.space']
ngt = fetch_20newsgroups(subset='train', shuffle=True, categories=ctg)
sentences=ngt.data
y=ngt.target
```
* And finally i got the accuracy as reduced than the both of the codes as like 0.597

### Learnings:
* Here i have learned about the neural network and the types of ANNs.
### Remarks:
* Everything looks good.