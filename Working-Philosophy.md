![Autism Classification Working Philosophy][working philosophy]

Different components of architecture, have different working philosophy. Some of them are given following:

## Trainer
The subject problem here is to classify between Autism and Non-Autism classes using only facial figures. Usually, for this kind of problems, contrastive learning is used. But due to small dataset and relatively similar inter-class distribution, contrastive learning is not a viable option for generalization. Hence, here we opted for semi supervised learning techniques to train out model. A ResNet-50 architecture is trained on the availble data using CrossEntropy loss. By doing this model classification layer and embedding generation layers are trained for the subject data. Hence, after training process, inference architecture has two modes. These modes are given below:

* Classification using classification layer
* Classification using embedding cluster

To train the architecture, subject data should be divided into following three categories:

* training
* validation
* testing

Furthermore, the subject training data should consists of following directory hierarchy:

```
data
  |- training
  |       |- Class 1
  |       |    |- Sample 1
  |       |    |- Sample 2
  |       |    |- ...
  |       |
  |       |- Class 2
  |       |    |- Sample 1
  |       |    |- Sample 2
  |       |    |- ...
  |       |- ...
  |
  |- validation
  |        |- Class 1
  |        |    |- Sample 1
  |        |    |- Sample 2
  |        |    |- ...
  |        |
  |        |- Class 2
  |        |    |- Sample 1
  |        |    |- Sample 2
  |        |    |- ...
  |        |- ...
  |
  |- testing
           |- Class 1
           |    |- Sample 1
           |    |- Sample 2
           |    |- ...
           |
           |- Class 2
           |    |- Sample 1
           |    |- Sample 2
           |    |- ...
           |- ...
```

## Inference
As discussed above, inference architecture has two modes, Classifcation by classification layer of neural network is called ***classification using classification layer***. It has fixed number of parameters and neurons. Hence, inference labels are same as of training data.

On the other hand, classification using embedding cluster by similarity computation is called ***classification using embedding cluster***. In this method, based data is provided to inference architecture to generate embedding cluster. A target image can be classified by computing maximum number of similar samples, where cosine similarity should be greater than pre-defined similarity threshold. Inference by embedding cluster mode, requires base data to generate embedding cluster, and should have following directory hierarchy:

```
data
  |- Class 1
  |    |- Sample 1
  |    |- Sample 2
  |    |- ...
  |
  |- Class 2
  |    |- Sample 1
  |    |- Sample 2
  |    |- ...
  |- ...
```

The modes of inference are subject to base data availability. If we provide base data to inference architecutre, it will automatically create embedding cluster, else it will use last neural layer of the network for classification.

[working philosophy]: https://github.com/codeadeel/Autism-Classification/blob/main/MarkDown-Data/working_philosophy.jpg