![](menu-ml-ai.png)

***

# Machine Learning and AI

## AI Classification

These are blocks for the construction and use of trained AI Classification models. If a classification model has not already been created the 'Create New Classification Model' button can be used to train one.
***

### AI Projects
![image](https://user-images.githubusercontent.com/36278576/225075016-3b61657d-fd17-48f6-aaf4-8dbcfc8378a5.png)

This will fetch the AI Project names as string representation, normally you would use this to set which AI Project to use for a "Classifier" block. You can also use this block anywhere in the workspace and calling it will return the name of selected AI project as string. 

### Classifier
![classifier_block_new](https://user-images.githubusercontent.com/36278576/224411516-c17fe75c-3757-4090-a522-31b5d10d6128.png)  
This creates a classifier object which can be stored in a class variable. The dropdown will be populated with a list of the currently available models.  

![](AI-classifier-predict.png)  
Once the classifier has been created an image can be passed to this block. A string indicating the predicted class will be returned.

