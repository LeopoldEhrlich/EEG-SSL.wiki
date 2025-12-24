The pre training is the most important part of this, and is where all of our contributions are located. There are 3 broad phases for the data during pre-training.

First, [Preprocessing](), where the data is cleaned, with noise and artefacts being attenuated. 

Next, this clean data is transformed. In parallel, encoders perform [Dimensionality Reduction]() and [Unsupervised Task Labeling]() identifies probable times where task switching occurred.

Finally, a [Contrastive Loss]() is used to pre-train the model on our transformed data.

![Pre-Train](https://github.com/user-attachments/assets/8e9b8c35-453f-47ce-934f-2e6c669fc57d)
