# Overview
The pre training is the most important part of this, and is where all of our contributions are located. There are 3 broad phases for the data during pre-training.

First, [**preprocessing**](#Preprocessing), where the data is cleaned, with noise and artefacts being attenuated. 

Next, this clean data is transformed. In parallel, [encoders] perform dimensionality reduction and [Unsupervised Task Labeling]() identifies probable times where task switching occurred.

Finally, a [Contrastive Loss]() is used to pre-train the model on our transformed data.

![Pre-Train](https://github.com/user-attachments/assets/8e9b8c35-453f-47ce-934f-2e6c669fc57d)

# Preprocessing
A standard EEG preprocessing pipeline is used, with temporal frequency filtering and ICA-Based artefact rejection.

![Data Cleaning](https://github.com/user-attachments/assets/5d47f550-7ae6-489d-ad59-ffe60aa26a06)

# Encoders
The encoders are based on [EEG decoding for datasets with heterogeneous electrode configurations using transfer learning graph neural networks, 2023](https://iopscience.iop.org/article/10.1088/1741-2552/ad09ff/meta)

![Graph-Based dimensionality reduction](https://github.com/user-attachments/assets/21bbe137-d2ad-4dc4-b02b-0e9332c16c71)

# Unsupervised Task Labeling

