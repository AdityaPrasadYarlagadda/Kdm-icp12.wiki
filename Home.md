In this assignment, I have learned how to implement an LSTM model by using a time series data and finding accuracy of it and predicting the future outcomes of data based on present data.

For this task, I have taken the stock price of apple company and predicted it future outcomes.                          
For this first, I am importing all required libraries and importing the training data. For this, have taken last 103 days of data into test data and first days into training data as it will be better to predict the future outcomes.

![](https://github.com/AdityaPrasadYarlagadda/Kdm-icp12/blob/main/Documents12/img1.PNG)

As we are only interested in the opening price of the stock. Therefore, we will filter all the data from our training set and will retain only the values for the Open column.
we should normalize or scale your data. We will use MinMaxScaler class from the sklear.preprocessing library to scale our data between 0 and 1.

![](https://github.com/AdityaPrasadYarlagadda/Kdm-icp12/blob/main/Documents12/img2.PNG)

We used to train the LSTM .For this we will add LSTM and dropout layers and train it and it is compiled using 'adam' Optimizer and have loss has MSE.

![](https://github.com/AdityaPrasadYarlagadda/Kdm-icp12/blob/main/Documents12/img3.PNG)

Fitting the model and training it.

![](https://github.com/AdityaPrasadYarlagadda/Kdm-icp12/blob/main/Documents12/img4.PNG)

![](https://github.com/AdityaPrasadYarlagadda/Kdm-icp12/blob/main/Documents12/img5.PNG)

Next we will import the test data and concat both train and test data before processing.
The input for each day should contain the opening stock prices for the previous 30 days. That means we need opening stock prices for the 20 test days and the 30 stock prices from the last 30 days for the training set.

![](https://github.com/AdityaPrasadYarlagadda/Kdm-icp12/blob/main/Documents12/img6.PNG)

Next we will prepare our final test input.
Finally, we need to convert our data into the three-dimensional format which can be used as input to the LSTM.

![](https://github.com/AdityaPrasadYarlagadda/Kdm-icp12/blob/main/Documents12/img7.PNG)

Predicting the outcomes

![](https://github.com/AdityaPrasadYarlagadda/Kdm-icp12/blob/main/Documents12/img8.PNG)

From the above image we can able to see the predictions of apple company stock price.

[Youtube](https://www.youtube.com/watch?v=fPt898hPJeA)

[Github](https://github.com/AdityaPrasadYarlagadda/Kdm-icp12)

[Colab](https://colab.research.google.com/drive/1MTPMMZbPThJlvNO7l1DbpegS1YRogKex#scrollTo=-FeC4g7LxNaV)