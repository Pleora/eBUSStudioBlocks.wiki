![](menu-ml-ai.png)

***

# Machine Learning and AI

## AI Classification

These are blocks for the construction and use of trained AI Classification models. If a classification model has not already been created the 'Create New Classification Model' button can be used to train one.
***

### AI Projects
![ai_projects](https://user-images.githubusercontent.com/36278576/225636629-1d200e0f-1743-45a5-82aa-ca7f54aa205d.png)

This will fetch the AI Project names as string representation. Normally you would use this to set which AI Project to use for a "Classifier" block. You can also use this block anywhere in the workspace and calling it will return the name of selected AI project as string. 

### Classifier
![classifier_block_new](https://user-images.githubusercontent.com/36278576/224411516-c17fe75c-3757-4090-a522-31b5d10d6128.png)  
This creates a classifier object which can be stored in a class variable. The dropdown will be populated with a list of the currently available models. An "AI Projects" block may also be used here.

![ai_classifier_score](https://user-images.githubusercontent.com/36278576/225642610-4c78aabc-a9e9-4480-8fc6-c160d5321b5c.png)
  
To use the created Classifier, you can set “Classifier” block to “predict”. This block takes the variable defined as Classifier and the image on where to use the model. By default, “include score” is unchecked. This means that the block will only return the string value of the predicted class. If “include score” is checked, the block will return a tuple value of (<class>, <score>), so that you may determine how accurate the classification score is of the prediction. You can use the “List” block (under Standard Programming->List) to destruct/unpack the tuple. Below is an example using the List function to get this information:

![AI_Classifier_Score_example](https://user-images.githubusercontent.com/36278576/225634893-300f5ffe-253d-43c8-9b68-72e5b0d37a0d.png)

