# Introduction
In this modern world of rapidly developing Artificial Intelligence, a machine learning model's ability to give accurate predictions based on processed data is fundamental for the reliability of automated systems.

Overfitting is a common behavior in machine learning where a learning model gives inaccurate predictions for new data despite having performed well on the dataset used to train it. This happens when the model is unable to generalize a dataset due to fitting too closely to the training data instead. There are many regulation techniques available to tackle this phenomenon. 
### Why Does Overfitting Happen?
A sample dataset is used to train the algorithm when building machine learning models. However, if the provided dataset is too complex or the model trains on it for too long, it may begin to learn irrelevant details or "noise". This over-optimization results in models that lack the flexibility to generalize new data, rendering it unable to perform its original classification and prediction tasks. On the opposite end, a training data size too small would not accurately represent all possible input data values, also resulting in a model where the noise is learned and is later used for predictions. 

# Key Techniques for Regulating Overfitting
Preventing overfitting relies heavily on data science strategies. 
### Early Stopping
Early stopping is a regulation strategy where training is stopped before it begins to learn the noise of the dataset. This effectively avoids the "learning speed slow-down" phenomenon, an issue where an algorithm's accuracy stops improving or even begins to decline after a period of time due to this noise-learning. In machine learning, epoch is a single complete pass of a training dataset through the algorithm. This can be used as a means of measure, as it is in Figure 1. The model learns the data and updates accordingly after each epoch.

![image](https://github.com/user-attachments/assets/3ee7eb6d-1070-4fd2-b694-69064201239b)
> *Figure 1: Validation Error vs. Training Error*

Training and validation error decreases as long as the model is generalizing the input dataset. However, Figure 1 observes the differing behaviors of the validation and training error after some iterations: The training error continues to steadily decrease, but validation error begins to increase. The key takeaway from this graph is defining the point in epochs where this pattern is observed in order to determine the most optimal point to halt training. The model at this stage has low variance and generalizes the data well. Underfitting, due to halting the training process too soon, is a potential risk when implementing this regulation technique.

Implementing an early stopping layer to model training not only prevents overfitting, but also reduces training time with minimal data loss, thus rendering the model capable of being trained on a CPU in less time. 

### Pruning
Pruning is also known as feature selection. As the name implies, certain parameters that have the most impact on the predictions of a model are prioritized, efficiently eliminating irrelevant information and establishing a dominant trend in the data. 

![image](https://github.com/user-attachments/assets/221f6b8b-ddf7-44e1-962b-93e0e990e31d)
> *Figure 2: Before and After Pruning of a Neural Network*

Figure 2 shows how pruning reduces the size of decision trees by removing any non-critical or redundant features, reducing the complexity of the final classifier and subsequently improving the predictive accuracy of a learning model. This figure combines the two different pruning methods in dealing with this noise: Unstructured pruning and structured pruning.  

![image](https://github.com/user-attachments/assets/5765a0f1-320e-4a4d-a0b1-430cc3111755)
> *Figure 3: Comparison Between Unstructured and Structured Pruning*

### Regularization 
### Ensembling
### Data Augmentation
# Common Pitfalls
# Sources