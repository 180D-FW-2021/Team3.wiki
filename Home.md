# Aeroplay Wiki

### Naive Boost Classifier
When using the IMU's gyroscope and accelerometer at the same time, we run into an issue where the outputs of each are not independent. In our use case, a "forward boost" also registers as an upwards tilt and vice versa.

![](https://i.imgur.com/CrlkT8i.png)

> Two upward tilts followed by two forward boosts.

This makes it difficult to differentiate an upwards tilt from a forward boost due to the co-dependency, so we have to build a classifier in order to tell them apart.

The naive boost classifier takes advantage of the fact that the accelerometer values of the forward boost changes much more rapidly than the tilts. 

We first define a buffer to hold multiple accelerometer samples. This accomplishes two goals: it reduces false positives and it also allows us to see the change in the accelerometer value over time. This buffer serves as a FIFO queue so on each cycle, we push in the newest accelerometer reading and pop off the oldest reading.

We also set a threshold to determine when a boost has possibly been detected. Then, we note down the time in which the all buffered accelerometer values exceed the threshold and count the time in which the all values in the buffer exceed the buffer. If the amount of time in which the buffer is exceeded is small enough, we register the action as a boost instead of a tilt.

A more robust solution would be to use the distinct pattern of each action as the classifier. We could train a model to detect boosts by feeding in training data and labels into a classifier.
