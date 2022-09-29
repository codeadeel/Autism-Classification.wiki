Model is trained on children autism [dataset][dataddr]. Training results are given below:

| Parameters | Values |
|:----|:------:|
| Training Epochs | 30 |
| Learning Rate | 0.00001 |
| Batch Size | 32 |
| Similarity Threshold | 0.75 |  
| Training Samples | 2526 |
| Validation Samples | 200 |
| Testing Samples | 200 |
| Average Training Loss | 0.274 |
| Average Training Accuracy | 0.876 |
| Average Validation Loss | 0.508 |
| Average Validation Classification Accuracy | 0.816 |
| Average Validation Clustering Accuracy | 0.766 |
| Testing Loss | 0.4454 |
| Testing Classification Accuracy | 0.85 |
| Testing Clustering Accuracy | 0.805 |
| Precision | 0.816 |
| Recall | 0.816 |
| F1 Score | 0.816 |
| Jaccard Score | 0.6914 |

### Epoch Loss
Epoch loss was as following:

![Epoch Loss][loss]

### Epoch Classification Accuracy
Epoch classification accuracy was as following:

![Epoch Classification Accuracy][caccu]

### Epoch Embedding Accuracy
Epoch embedding accuracy was as following:

![Epoch Embedding Accuracy][eaccu]

### Epoch Precision
Epoch precision was as following:

![Epoch Precision][precision]

### Epoch Recall
Epoch recall was as following:

![Epoch Recall][recall]

### Epoch F1-Score
Epoch F1-score was as following:

![Epoch F1-Score][f1]

### Epoch Jaccard Score
Epoch Jaccard was as following:

![Epoch Jaccard Score][jaccard]

### Confusion Matrix
Confusion Matrix after validation was computed as below:

![Confusion Matrix][va confusion]

### Classification Histogram
Classification histogram after validation was computed as below:

![Classification Histogram][chist]

### Embedding Histogram
Embedding histogram after validation was computed as below:

![Embedding Histogram][ehist]

[loss]: https://github.com/codeadeel/Autism-Classification/blob/main/MarkDown-Data/epoch_loss.png
[caccu]: https://github.com/codeadeel/Autism-Classification/blob/main/MarkDown-Data/epoch_classification_accuracy.png
[eaccu]: https://github.com/codeadeel/Autism-Classification/blob/main/MarkDown-Data/epoch_embedding_accuracy.png
[precision]: https://github.com/codeadeel/Autism-Classification/blob/main/MarkDown-Data/epoch_precision.png
[recall]: https://github.com/codeadeel/Autism-Classification/blob/main/MarkDown-Data/epoch_recall.png
[f1]: https://github.com/codeadeel/Autism-Classification/blob/main/MarkDown-Data/epoch_f1score.png
[jaccard]: https://github.com/codeadeel/Autism-Classification/blob/main/MarkDown-Data/epoch_jaccard.png
[va confusion]: https://github.com/codeadeel/Autism-Classification/blob/main/MarkDown-Data/validation_21_confusion_matrix.png
[chist]: https://github.com/codeadeel/Autism-Classification/blob/main/MarkDown-Data/validation_21_classification_histogram.png
[ehist]: https://github.com/codeadeel/Autism-Classification/blob/main/MarkDown-Data/validation_21_embedding_histogram.png
[dataddr]: https://drive.google.com/drive/folders/1XQU0pluL0m3TIlXqntano12d68peMb8A?usp=sharing