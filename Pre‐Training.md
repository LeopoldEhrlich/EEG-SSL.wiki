The pre training is the most important part of this, and is where all of our contributions are located. There are 3 broad phases for the data during pre-training, as shown in the following figure.

![Pre-Training](https://github.com/user-attachments/assets/8ab9ce46-79ea-45ba-a244-a577a54a8c9e)

First, [Preprocessing](), where the data is cleaned, with noise and artefacts being attenuated. 

Next, this clean data is transformed. In parallel, encoders perform [Dimensionality Reduction}() and [Unsupervised Task Labeling]() identifies probable times where task switching occurred.

Finally, a [Contrastive Loss]() is used to pre-train the model on our transformed data.