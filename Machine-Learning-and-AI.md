In the plugin design view, you'll find our Machine Learning and AI group in the left menu, close to the bottom. Expand it and you'll find two types of AI methods: AI classification and AI object detection.

![Screenshot from 2023-08-23 14-45-50](https://github.com/Pleora/eBUSStudioBlocks/assets/30362457/2c49ae79-5f14-4deb-bace-65b95b33ec11)

## AI Classification
### AI Clasification Projects
This will fetch the AI classification project names as string representations. Normally you would use this to set which AI classification project to use for a "Classifier" block. You can also use this block anywhere in the workspace and calling it will return the name of the selected AI classification project as a string.

![Screenshot from 2023-08-23 14-50-30](https://github.com/Pleora/eBUSStudioBlocks/assets/30362457/cbf41acd-44f0-4a7f-b859-3bd83acfce03)

### Classifier

![Screenshot from 2023-08-23 14-51-45](https://github.com/Pleora/eBUSStudioBlocks/assets/30362457/f3cbfdba-94dc-4b43-8d2e-7237cfa07811)

This creates a classifier object which can be stored in a class variable. The dropdown will be populated with a list of the currently available models. You can also set a local or class variable with a string of an AI Classification Project name or perhaps use the string directly. An "AI Classification Projects" block may also be used here.

![Screenshot from 2023-08-23 14-53-38](https://github.com/Pleora/eBUSStudioBlocks/assets/30362457/06b26d5f-09dc-43e7-aa1b-42967d645843)

To use the created Classifier, you can set “Classifier” block to “predict”. This block takes the variable defined as Classifier and the image on where to use the model. By default, “include score” is unchecked. This means that the block will only return the string value of the predicted class. If “include score” is checked, the block will return a tuple value of (, ), so that you may determine how accurate the classification score is of the prediction. You can use the “List” block (under Standard Programming->List) to destruct/unpack the tuple. Below is an example using the List function to get this information:

![Screenshot from 2023-08-23 14-59-15](https://github.com/Pleora/eBUSStudioBlocks/assets/30362457/890e8549-97ec-4d4c-8c30-e2bde7b09a91)

## AI Object Detection
### AI Object Detection Projects

![Screenshot from 2023-08-23 15-02-34](https://github.com/Pleora/eBUSStudioBlocks/assets/30362457/f1925a5e-c255-47b8-ab39-230f1501d36b)

This will fetch the AI object detection project names as string representations. Normally you would use this to set which AI object detection project to use for an "Object Detector" block. You can also use this block anywhere in the workspace and calling it will return the name of the selected AI object detection project as a string.

### Object Detector

![Screenshot from 2023-08-23 15-04-03](https://github.com/Pleora/eBUSStudioBlocks/assets/30362457/1e862120-ca2b-4650-9386-f8bf814f5d60)

This creates a detector object which can be stored in a class variable. The dropdown will be populated with a list of the currently available models. You can also set a local or class variable with a string of an AI Object Detection Project name or perhaps use the string directly.  An "AI Objection Detection Projects" block may also be used here.

![Screenshot from 2023-08-23 15-06-17](https://github.com/Pleora/eBUSStudioBlocks/assets/30362457/e3e61d8b-1366-4fbb-b247-87d267031451)

To use the created object detector, you can set the “Object Detector” block to “predict”. This block takes the variable defined as Classifier and the image on where to use the model. By default, we return a list of predictions (objects) for each frame. Each prediction contains a class ID, class name, two points that define a bounding box of the prediction, and a confidence score of the prediction. An example usage can be found in our object detection template plugin as below, in which we loop through all the predictions in each frame and draw all information for each prediction (each class has its own text and bounding box color for better visibility). Note that the purple function block "Get_class_color" is also defined in the template plugin project. 

![Screenshot from 2023-08-23 15-11-52](https://github.com/Pleora/eBUSStudioBlocks/assets/30362457/e1a4299e-2e91-4773-b12e-ec98e6956138)

