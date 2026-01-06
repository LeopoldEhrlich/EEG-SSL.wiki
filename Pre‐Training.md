# Overview
The pre training is the most important part of this, and is where all of our contributions are located. There are 3 broad phases for the data during pre-training.

First, [**preprocessing**](#Preprocessing), where the data is cleaned, with noise and artefacts being attenuated. 

Next, this clean data is transformed. In parallel, [**encoders**](#Encoders) perform dimensionality reduction and [**task labeling**](#Task_Labeling) identifies probable times where task switching occurred.

Finally, a [**contrastive loss**](#Contrastive_Loss) is used to pre-train the model on our transformed data.

![Pre-Train](https://github.com/user-attachments/assets/8e9b8c35-453f-47ce-934f-2e6c669fc57d)

# Preprocessing
A standard EEG preprocessing pipeline is used, with temporal frequency filtering and ICA-Based artefact rejection.

![Data Cleaning](https://github.com/user-attachments/assets/5d47f550-7ae6-489d-ad59-ffe60aa26a06)

# Encoders
Now, the encoder portion of this network creates the embeddings from the filtered dataset. These embeddings are the direct subject of optimization during pre-training, so that they are highly informative regarding the underlying brain activity. The encoder block works by first performing a number of dimensionality reductions, including resampling to 256hz, then applying learned kernels with strides greater than one. Then, a transformer layer completes the embedding.

Our principal change from BENDR in this section is to use a more universal architecture for the dimensionality reduction, with encoders based on [EEG decoding for datasets with heterogeneous electrode configurations using transfer learning graph neural networks, 2023](https://iopscience.iop.org/article/10.1088/1741-2552/ad09ff/meta). This allows us to apply our encoder block to many different electrode configurations without truncating any data. The way this works is by constructing graph neural networks for each configuration, then applying a layer at the end that aligns each network's embeddings into the same latent space. 

The reduction itself has three phase. First, the time series of each electrode is reduced by 1d convolutions. Next, a graph where each vertex is an electrode and each edge links spatially adjacent electrodes is constructed. Finally, a trained graph kernel is applied over the adjacency matrix.

![Graph-Based dimensionality reduction](https://github.com/user-attachments/assets/f6da2e6a-4d2c-45f6-9c34-a4200afbb5d9)

Once this graph-based dimensionality reduction is performed, the final encoder layer

# Task Labeling
Several processes are used in identifying likely spots where task switches occurred. First, a dip in the power of the alpha waves is often indicative of a lapse in focus, which can be interpreted as the end of one task. Secondly, ERPs are linked to specific cognitive processes, and both the P300 and the N400 ERPs may be present when a new task is started. Finally, information theory can be used to cluster EEG microstates, which can be seen as stable patterns of thought. These can all be combined to form a robust proxy for when transitions in one's focused on task occur.

![Task-Based Embedding](https://github.com/user-attachments/assets/dba97c5f-5f7e-4f6c-8c2a-7302ed6c2132)


# Contrastive Loss

The contrastive loss has the task of taking a sampling of embeddings from N different clusters, then reconstructing both the clusters and the order of the clusters. Our approach differs from that in BENDR by including this clustering alongside the ordering, rather than focusing solely on the ordering.
