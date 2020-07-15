Three main problems found in the below code are:
1st task

In this task, we are observing 3 mistakes

1.Input dimension is not mentioned , we need to give 2000 as numbered words are 2000

2.In dataset , we can see the 3 values in target column,3 output layers need to be taken

3.we have changed activation to softmax instead of sigmoid because it works better for multi class classification.



![](https://github.com/SumanthMedavarapu/pythonDLlesson3/blob/master/output/1.1.JPG)

We can see the below output.

![](https://github.com/SumanthMedavarapu/pythonDLlesson3/blob/master/output/1.JPG)

2nd task

In this task , we are adding embedding layer and checking for any improvement

Here we are getting vocabulary words using tokenize data , later we are applying pad_sequences so that all sequence has same length.
after this we are adding embedding layer to network

![](https://github.com/SumanthMedavarapu/pythonDLlesson3/blob/master/output/2.1.JPG)

We can see the output below
![](https://github.com/SumanthMedavarapu/pythonDLlesson3/blob/master/output/2.JPG)

3rd task

In this task we changed  dataset to fetch_20newsgroup , and checking for accuracy


![](https://github.com/SumanthMedavarapu/pythonDLlesson3/blob/master/output/3.1.JPG)

Below is the output

![](https://github.com/SumanthMedavarapu/pythonDLlesson3/blob/master/output/3.JPG)

Bonus task

In this task, we are taking accuracy and loss from history object , and also checked the predicted value using word embedding program


![](https://github.com/SumanthMedavarapu/pythonDLlesson3/blob/master/output/4.1.JPG)


![](https://github.com/SumanthMedavarapu/pythonDLlesson3/blob/master/output/4.2.JPG)

![](https://github.com/SumanthMedavarapu/pythonDLlesson3/blob/master/output/4.3.JPG)


![](https://github.com/SumanthMedavarapu/pythonDLlesson3/blob/master/output/4.4.JPG)


![](https://github.com/SumanthMedavarapu/pythonDLlesson3/blob/master/output/4.5.JPG)