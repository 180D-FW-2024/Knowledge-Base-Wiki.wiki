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

Training and validation error decreases as long as the model is generalizing the input dataset. However, Figure 1 observes the differing behaviors of the validation and training error after some iterations: The training error continues to steadily decrease, but validation error begins to increase.  The key takeaway from this graph is defining the point in epochs where this pattern is observed in order to determine the most optimal point to halt training. The model at this stage has low variance and generalizes the data well. Underfitting, due to halting the training process too soon, is a potential risk when implementing this regulation technique.

Implementing an early stopping layer to model training not only prevents overfitting, but also reduces training time with minimal data loss, thus rendering the model capable of being trained on a CPU in less time. 

### Pruning
Pruning is also known as feature selection. As the name implies, certain parameters that have the most impact on the predictions of a model are prioritized, efficiently eliminating irrelevant information and establishing a dominant trend in the data. 

![image](https://github.com/user-attachments/assets/221f6b8b-ddf7-44e1-962b-93e0e990e31d)
> *Figure 2: Before and After Pruning of a Neural Network*

Figure 2 shows how pruning reduces the size of decision trees by removing any non-critical or redundant features, reducing the complexity of the final classifier and subsequently improving the predictive accuracy of a learning model. This figure combines the two different pruning methods in dealing with this noise: Unstructured and structured.  

![image](https://github.com/user-attachments/assets/5765a0f1-320e-4a4d-a0b1-430cc3111755)
> *Figure 3: Comparison Between Unstructured and Structured Pruning*

The faded connections and/or nodes in Figure 3 represent the pruned values in the network. Structured pruning removes entire sections from a neural network to simplify calculations and connections. Unstructured pruning only removes individual weight connections by setting them to 0. While unstructured pruning allows for more precise adjustments, the efficiency in computation complexity is minimal compared to simply removing parts of the network, as done in structured pruning. However, while structured pruning speeds up models as a result of this, it will maintain less accuracy than unstructured. 

Choosing which method is most optimal depends on the type of neural network the learning model will work with- structured pruning benefits larger networks that need big changes quickly, while unstructured pruning helps smaller networks make precise changes with minimal change in its structure. 

### Regularization 
Most models have numerous features that contributes to its complexity. Pruning, as mentioned previously, is an effective way of reducing the number of features. However, if deciding what inputs during the feature selection process should be eliminated is unclear, regularization methods may be more effective. 
+}
*

Regularization applies a "penalty" value to features with minimal impact on the model rather than removing them. There are different regularization methods as well:

1. Lasso Regularization - L1 Regularization

![image](https://github.com/user-attachments/assets/7b2256a2-d0b1-45b1-a2a5-de6a588e0a29)

Lasso stands for Least Absolute Shrinkage and Selection Operator. Lasso Regression adds a penalty to the loss function based on the coefficients. The L1 term is defined as the sum of the absolute values of the coefficients multiplied by a tuning parameter. Hence, the weights can be penalized to equal zero, resulting in feature selection that automatically identifies and discards irrelevant or redundant variables. 


### Ensembling
Ensembling is the method of combining multiple, weaker learning models to aggregate their predictions, promptly identifying the most popular result. There are two well-known ensemble methods: Bagging and boosting. 

Bagging, also known as bootstrap aggregating, works by deriving multiple models from the original dataset and later combining their predictions to determine the final, singular prediction. 

![image](https://github.com/user-attachments/assets/a5615fc2-dedf-46af-97c8-74e4c815beb4)
> *Figure #: Diagram of the Bagging Process*

A base model is created on each of the derived subsets, as shown in Figure #. These models run in parallel and are independent of each other, maximizing a generalized result. Bagging allows a fair idea of the distribution of the dataset, since the models essentially "vote" upon their separate classifications to result in the best prediction. 

Boosting, on the other hand, is a sequential process, where each subsequent model improves upon the previous model. Random samples are fit into the early models and then analyzed for errors. 

![image](https://github.com/user-attachments/assets/4df955ca-01d8-49e7-9778-f764f1066ee3)
> *Figure #: Diagram of the Boosting Process*

When the same data is misclassified by the model,

### Data Augmentation
# Comparing and Pitfalls of Each
# Sources