![image](https://github.com/Pleora/eBUSStudioBlocks/assets/94146087/c24c4937-5461-4c6f-a24b-a5166b3ec283)

***

# Standard Programming
Most of these standard programming blocks are documented in the [Blockly](https://github.com/google/blockly/wiki) wiki. The Pleora Plug-in Designer blocks are somewhat different because the program (plug-in or plug-in project) that is created is a Python class rather than a simple program. This means that in addition to regular locally scoped variables there are also class variables which can be accessed anywhere within the code. Methods are used rather than functions which means that they will always have access to the class variables which have been created.  

***
## Time Blocks

In addition to the Blockly standard blocks, Time related functionality has been added.

<img width="500" alt="image" src="https://user-images.githubusercontent.com/36278576/224091326-32f14c76-4e6b-4889-92b8-90a6092f3241.png">

### New Timer

![image](https://user-images.githubusercontent.com/36278576/218166763-c1a94226-592c-415d-8ddc-3f563eb95721.png)

This block will create and return a Timer object that later is used with Timer Control and Timer Print. Use this with your class variable assignment.

### Timer Control

![image](https://user-images.githubusercontent.com/36278576/218166786-f9f16cfb-1dec-404f-854e-698c17d735c5.png)

This block uses your newly assigned class variable to perform the usual timer actions. These include: 
- Start Timer, 
- Stop Timer, 
- Reset Timer. 

This can be used anywhere in your plug-in project and is not limited to Plug-In Control features as it is shown above as an example.

### Timer Print

![image](https://user-images.githubusercontent.com/36278576/218166805-3b72198b-9570-4684-83de-84f98dc1a03a.png)

This block uses your newly assigned class variable to print out the elapsed time of that Timer object. It may be used in 3 modes: 
* HH:MM:SS format, 
* decimal seconds format, or a 
* debug style print (for console printing).

While the above example illustrates printing the times to the live camera feed video display, the Timer Print functionality can also be used to write timer data to a database or a PDF file for example in conjunction with a custom script.  

### Sleep

<img width="391" alt="image" src="https://user-images.githubusercontent.com/36278576/224088711-e5bab9d3-4894-4207-91f6-fc162f788365.png">

The Sleep block will put a blocking sleep into your plug-in or plug-in project. You can either specify a fixed integer for the sleep duration in milliseconds, or tie it to a GenApi control (Plug-In Control Feature) for runtime adjustment. It can also be programmatically set with an integer variable. This will halt the image stream for the specified duration.

### Delayed Execution

<img width="535" alt="image" src="https://user-images.githubusercontent.com/36278576/224089223-07ef1047-c2fd-4551-8ab1-3e3f375a3368.png">

The Delayed Execution block will put a "non-blocking" sleep into your plug-in or plug-in project. In addition, this block allows for blocks to execute asynchronously after the specified delay has elapsed. You can either specify a fixed integer for the sleep duration in milliseconds, or tie it to a GenApi control (Plug-In Control feature) for runtime adjustment. It can also be programmatically set with an integer variable. This will run in parallel to the image streaming/processing and not halt it, as the "Sleep" block does.

## Class Methods

To create a new method, simply drag the chosen method into the workspace and set its name. This will dynamically create a block which can be used to call that method.  
![Methods flyout](methods-flyout.png)  

After creating a method it is possible to add inputs (arguments or parameters) to it by clicking the 'gears' icon. This shows a mini workspace where new inputs can be dragged into the inputs block and renamed.  
![Method inputs](methods-arguments.png)  
Adding inputs in this way will modify the calling block such that variables or constants can be provided as input.  
![Method calling](methods-calling.png)  

Methods also have a useful context menu. In addition to the generic entries there are two additional ones which allow the creation of a 'getter' for the argument variables as well as the creation of a block to call the method.  
![Method context menu](methods-context-menu.png)

***

### Method With No Return
![Method no return](methods-no-return.png)  
Method which has no return value.

***

### Method With Return
![Method return](methods-return.png)  
Method which will return a value to the caller.

***

### Method Conditional Return
![Method conditional return](methods-cond-return.png)  
When used in a method this block will allow an early return based on some condition.

***

## Class Variables

The class variable menu or 'flyout' is dynamically populated with all the class variables in use. Class variables can be created with the 'Create Class Variable' button which will prompt the user for a name. Certain other blocks will implicitly create class variables. For example, the Plug-in Control Items will create class variables for storing user input.
![Class variable flyout](cVar-flyout.png)  

The dropdown in a class variable allows selection of the variable of interest so it does not need to be set when initially dragged into the workspace. The dropdown also has additional options for renaming and deleting the variable.
![Class variable dropdown](cVar-dropdown.png)  

***

### Class Variable Set
![Class variable set](cVar-set.png)  
Set the value of a variable. This block has a context menu which will create a corresponding 'get' block.
![Class variable set context](cVar-set-context.png)  

***

### Class Variable Get
![Class variable get](cVar-get.png)  
Get the value of a variable. This block has a context menu which will create a corresponding 'Set' block.
![Class variable get context](cVar-get-context.png)  

***

### System Variable Get
![image](https://github.com/Pleora/eBUSStudioBlocks/assets/94146087/a5d46d36-235e-4a66-93d7-2874709595f0)

Gets the available system level information or values and be able to use them within the plug-in runtime.
