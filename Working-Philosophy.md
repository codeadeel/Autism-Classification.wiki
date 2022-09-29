Different components of architecture, hve different working philosophy. Some of them are given following:

## Trainer
The subject problem here is to classify between Autism and Non-Autism classes using only facial figures. Usually, for this kind of problems, contrastive learning is used. But due to small dataset and relatively similar inter-class distribution, contrastive learning is not a viable option for generalization. Hence, here we opted for semi supervised learning techniques to train out model. A ResNet-50 architecture is trained on the availble data using CrossEntropy loss. By doing this model classification layer and embedding generation layers are trained for the subject data. Hence, after training process, inference architecture has two modes. These modes are given below:

* Classification using classification layer
* Classification using embedding cluster