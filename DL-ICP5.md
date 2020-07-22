# NAME

RAMINENI,PARDHA SARADHI

# CLASS ID

32

# In class programming:

1.Save the model and use the saved model to predict on new text data (ex, “A lot of good things are happening. We are respected again throughout the world, and that's a great thing.@realDonaldTrump”)

2.Apply GridSearchCV on the source code provided in the class

3.Apply the code on spamdata set availablein thesourcecode (text classification on the spam.csvdata set)


# Bonus

Visualize Loss and Accuracy on the Tensorboard

### SENTIMENTAL ANALYSIS ON TWITTER DATA

For this use case we saved the model and used the saved model to predict the sentiment value of the given tweet.

We applied few processing methods on the input tweet like tokenization and converting the text to sequence vectors.




![](https://raw.githubusercontent.com/PardhaSaradhi74/Python/master/DL-ICP5/1.PNG)


![](https://raw.githubusercontent.com/PardhaSaradhi74/Python/master/DL-ICP5/2.PNG)


![](https://raw.githubusercontent.com/PardhaSaradhi74/Python/master/DL-ICP5/3.PNG)


![](https://raw.githubusercontent.com/PardhaSaradhi74/Python/master/DL-ICP5/4.PNG)


![](https://raw.githubusercontent.com/PardhaSaradhi74/Python/master/DL-ICP5/5.PNG)


![](https://raw.githubusercontent.com/PardhaSaradhi74/Python/master/DL-ICP5/6.PNG)



![](https://raw.githubusercontent.com/PardhaSaradhi74/Python/master/DL-ICP5/7.PNG)

Applying GridSearch CV

We applied the GridSearchCV on the model with params as batch size of 32,64 and the epochs as 1,2 and provided the model as estimator.

The best score is 0.679220 for the parameters batch_size: 64, epochs: 2


![](https://raw.githubusercontent.com/PardhaSaradhi74/Python/master/DL-ICP5/8.PNG)


Use Case 2:SPAM DETECTION

We applied the same source code on the Spam Dataset by processing the feature and target columns of the Spam Dataset and evaluated the model. The accuracy of the model is 97.98%.


![](https://raw.githubusercontent.com/PardhaSaradhi74/Python/master/DL-ICP5/9.PNG)


![](https://raw.githubusercontent.com/PardhaSaradhi74/Python/master/DL-ICP5/10.PNG)


![](https://raw.githubusercontent.com/PardhaSaradhi74/Python/master/DL-ICP5/11.PNG)


![](https://raw.githubusercontent.com/PardhaSaradhi74/Python/master/DL-ICP5/12.PNG)


![](https://raw.githubusercontent.com/PardhaSaradhi74/Python/master/DL-ICP5/13.PNG)


![](https://raw.githubusercontent.com/PardhaSaradhi74/Python/master/DL-ICP5/14.PNG)

