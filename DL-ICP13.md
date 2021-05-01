Video explanation:-https://youtu.be/WaPl8dXhLdg
### Lesson Overview:
* In this lesson, we are going to discuss types and applications of Autoencoder.
### Use Case Description:
1. Simple autoencoder-Reconstructing the existing image, which will contain most important features of the image
1. Stacked autoencoder
### Programming elements:
1. Basics of Autoencoders
2. Role of Autoencoders in unsupervised learning
3. Types of Autoencoders 
4. Use case: Simple autoencoder-Reconstructing the existing image, which will contain most important features of the image
5. Use case: Stacked autoencoder
### Q1. Add one more hidden layer to autoencoder
* Here first i imported all the libraries as given in the source code 
* And then i added the hidden layer to it.

![](https://github.com/venkatarahul189/Python-deep-learning/blob/main/WIKIimages/DL-ICP13SS/13(1).PNG)

* This is the output of before adding the hidden layer

![](https://github.com/venkatarahul189/Python-deep-learning/blob/main/WIKIimages/DL-ICP13SS/13.PNG) 

* This is the output after adding the hidden layer

![](https://github.com/venkatarahul189/Python-deep-learning/blob/main/WIKIimages/DL-ICP13SS/13(1%2C1).PNG)


### Q2. Do the prediction on the test data and then visualize one of the reconstructed version of that test data. Also, visualize the same test data before reconstruction using Matplotlib
* here also first i took the source code and imported all the libraries
* And then i used changed optimizer as 'adam' to make the picture visible 

![](https://github.com/venkatarahul189/Python-deep-learning/blob/main/WIKIimages/DL-ICP13SS/13(2%2C1).PNG)

* Then i use the history object to find the loss and accuracy

![](https://github.com/venkatarahul189/Python-deep-learning/blob/main/WIKIimages/DL-ICP13SS/13(2%2C2).PNG)

* And then i imported the matplot as plt to make plot diagram 

![](https://github.com/venkatarahul189/Python-deep-learning/blob/main/WIKIimages/DL-ICP13SS/13(2%2C3).PNG)

* This is the plot of before reconstruction of the matplotlib

![](https://github.com/venkatarahul189/Python-deep-learning/blob/main/WIKIimages/DL-ICP13SS/13(2%2C4).PNG)

* This is the plot after reconstruction of the matlpotlib

![](https://github.com/venkatarahul189/Python-deep-learning/blob/main/WIKIimages/DL-ICP13SS/13(2%2C5).PNG)

* And this i got the final output here by doing the test

![](https://github.com/venkatarahul189/Python-deep-learning/blob/main/WIKIimages/DL-ICP13SS/13(2%2C6).PNG)

### Q3Repeat the question 2 on the denoisening autoencoder

* Here first i imported all the libraries as same before
* And then i use metrics as accuracy to find the loss 

![](https://github.com/venkatarahul189/Python-deep-learning/blob/main/WIKIimages/DL-ICP13SS/13(3%2C1).PNG)

* Then i use the denoisening autoencoder to make the same plot as the autoencoder

![](https://github.com/venkatarahul189/Python-deep-learning/blob/main/WIKIimages/DL-ICP13SS/13(3%2C2).PNG)

* This is the final output screen i got as you can see

![](https://github.com/venkatarahul189/Python-deep-learning/blob/main/WIKIimages/DL-ICP13SS/13(3%2C3).PNG)


### Q4. plot loss and accuracy using the history object
* By using the history object here i got the loss and accuracy of the autoencoder

![](https://github.com/venkatarahul189/Python-deep-learning/blob/main/WIKIimages/DL-ICP13SS/13(3%2C4).PNG)

### Conclusion:-
1.  Learnings:-
 In this lesson i learned types and applications of the autoencoder
1.  Difficulties:-Everything looks good 

