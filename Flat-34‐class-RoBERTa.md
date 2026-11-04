<img width="1471" height="1373" alt="Flat 34 classification confusion matrix" src="https://github.com/user-attachments/assets/7c7ae468-23fb-4099-9297-c61a4d89841e" />
<img width="989" height="590" alt="Flat-34R_tv" src="https://github.com/user-attachments/assets/2393cf7f-67b0-4b24-9d75-5feec0ca24af" />
<img width="989" height="590" alt="Flat-34R_vmf1" src="https://github.com/user-attachments/assets/ef6637ea-4402-41f0-9e4f-b3e97857e360" />
<img width="989" height="590" alt="Flat-34R_va" src="https://github.com/user-attachments/assets/dc4893d1-3b9e-4692-90c2-4875178a7fd1" />


### Flat 34-Class RoBERTa Confusion Matrix

The confusion matrix presents the test-set performance of the flat RoBERTa classifier across all 34 subtypes. The model achieved **83.56% accuracy** and a **macro F1-score of 81.70%** on the 900-sample test set. Each row represents the true subtype and each column represents the predicted subtype. The matrix highlights correct classifications as well as confusion between subtypes with similar linguistic characteristics.

### Flat 34-Class RoBERTa: Training and Validation Loss

The training and validation loss curves show how the flat 34-class RoBERTa model learned across training epochs. Training loss reflects the model's error on the training data, while validation loss tracks its performance on a separate validation set. Comparing the two curves helps assess learning progress and identify potential overfitting or differences in generalization.

### Flat 34-Class RoBERTa: Training and Validation Accuracy

The training and validation accuracy curves illustrate the change in classification accuracy across epochs. Training accuracy measures performance on the training data, while validation accuracy measures performance on unseen validation samples during training. These curves provide insight into how consistently the model learned the 34-class classification task.

### Flat 34-Class RoBERTa: Validation Macro F1-Score

The validation macro F1-score curve tracks the model's macro-averaged F1-score across training epochs. Unlike accuracy, macro F1 gives equal importance to each of the 34 subtypes, making it useful for examining performance across classes with different sample distributions. This metric was used to monitor fine-grained classification performance during training.
