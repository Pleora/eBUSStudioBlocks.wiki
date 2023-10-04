![image](https://user-images.githubusercontent.com/36278576/214355869-f5bf222a-f984-4a52-a895-dd430363833a.png)

***

# Plug-in Foundation Blocks
These are the foundation blocks which form the entry points, interface and overall structure of your plug-in. They represent internal and external interfaces specific to plug-ins.

***

## Plug-in Feature Initialization
These blocks are 'one of a kind' blocks of which there can be only one active in a workspace at a time.

***

### Source Init
![source_init_](https://user-images.githubusercontent.com/36278576/214383957-900cfea1-c559-4a9b-9ae8-6bdaaf3f65ae.png)

This is executed when your plugin first loads and can be used to initialize variables or any other one time code which needs to run. On a multi-source device this will run once per source.

***

### Source Deinit
![source_deinit](https://user-images.githubusercontent.com/36278576/214383935-50a4de8c-4187-41eb-928d-9e2837d4f475.png)

_This is an optional block._ It is executed when your plugin exits and can be used to clean-up or close objects.

***

### Plug-in Control
![plugin_control](https://user-images.githubusercontent.com/36278576/214384224-2a383d07-2ea0-4e8a-8a6b-4c74d842766e.png)
 
This block contains the plug-in control interface items in the menu below. For plug-ins, which can be exported and run on Pleora’s AI Gateway or within Pleora’s AI Gateway Software offering, this creates GenICam nodes. Note that plug-ins can also be run from within eBUS Studio or it’s associated runtime application. For plug-in projects, this creates user-interface elements for use within eBUS Studio’s live camera feed view’s plug-in controller interface. Plug-in projects can be run within Pleora’s eBUS Studio or within Pleora’s eBUS Studio runtime packages.

***

### Process 'img'
![process_img](https://user-images.githubusercontent.com/36278576/214384243-5fb4e964-1cb9-425d-aa83-5f6f983e375b.png)

This is the main entry point for image processing. There is a special variable called 'img' which is the frame captured by the camera. When this block of instructions finishes, whatever is in the img variable will be transmitted.

***

## Plug-in Control Items
Blocks used to create a plug-in controller interface for plug-in projects. On a GigE Vision device such as the Pleora’s AI Gateway or within Pleora’s AI Gateway Software these blocks become GenICam nodes. 

***

### Plug-in Control Groups
![plugin_group](https://user-images.githubusercontent.com/36278576/224415629-2aa922f3-30f6-468a-a37b-317291815775.png)

This block allows the programmer to separate the Plug-in Controls into specified groups. These groups will be seen in the Plug-in Controller when the Plug-in project is run. Note that currently, these do not create GenICam categories for plug-ins. The options below change how the plugin group will render the control buttons on the Plug-In Controller.

![Plugin_Group_modifiers](https://user-images.githubusercontent.com/36278576/224418554-39a4e9aa-a77b-4d33-85be-f5555ce7add3.png)

An example is shown below:  
![](https://user-images.githubusercontent.com/36278576/167442246-815b7a2d-1010-4229-9fe6-4e2996c9daca.png)

When this code is generated and the plug-in is run, it will appear like this in the Plug-in Controller:
![plugin_group_pg1-0-0](https://user-images.githubusercontent.com/36278576/214614514-c70e2a5c-1242-4f84-9f79-51850d8e4f3b.png)
![plugin_group_pg2-0-0](https://user-images.githubusercontent.com/36278576/214614536-e6753afd-3ca2-48c3-9327-8cfa3f837e7f.png)

***

### Plug-in Control Groups -- Dynamic
![plugin_group_dynamic](https://user-images.githubusercontent.com/36278576/224418825-e4429d7c-bdb5-422b-b71e-98bde717bb6e.png)

This block behaves similar to the previous block but instead this dynamic block will generate as many groups as specified in the "loop count" variable.

***

### Create ROI
![](PICI-create-ROI.png)  
This block creates four plug-in control nodes for x, y, width and height and stores them as class variables. Change the default 'window' to another name to customize these variables. A fifth dynamic variable is created which is a rectangle object that can be used for various drawing and cropping functions. Use the numeric fields to set an initial value. Applicable to both plug-ins and plug-in projects. 

***

### Create Color
![](PICI-create-color.png)  
This block creates three plug-in control nodes for the components of a color and stores them as class variables. Change the default 'color' to another name to customize these variables and optionally change the color space for RGB or HSV. A fourth dynamic variable is created which is a color object that can be used for various drawing and filtering functions. Use the numeric fields to set an initial value. Applicable to both plug-ins and plug-in projects. 

***

### Plug-in Control Feature
![feature_control_block](https://user-images.githubusercontent.com/36278576/214145730-b756849d-454c-46ac-b65b-ed3dddae71da.png)

This is a generic plug-in control feature which can have various types such as integer, string, float, enumeration (enum) or command. Changing the 'name' creates a class variable in which the chosen value will exist for all types except command. Changing the 'display_name' will be reflected on the "Plug-in Controller' when running your plug-in project. For plug-ins, it will create GenICam nodes which will be displayed with the name in compatible GigE Vision software’s GenICam interface (i.e. the name is the GenICam Feature Name). Description will provide a tool-tip hint of the feature. 'Min', 'max', and 'inc' should be set for constraints. The 'Change Action' checkbox makes it possible to run arbitrary code when the value is changed. 

The 'Save Value' checkbox option will enable the control to save it's value. These values then are automatically loaded the next time the plug-in is activated. This is currently only applicable for plug-in projects and will not have any effect on GenICam node persistence in a plug-in (i.e. does not set the GenICam Streamable attribute of a GenICam node). The "UI Mutators" checkbox will show the mutator settings that can be applied to this control. More detail on "UI Mutators" can be found later in this section. Note that the “UI Mutators” functionality is only applicable for plug-in projects.

The layout of this feature changes depending on the type. For example an enum feature (shown below) will have space for enum items: 
![feature_enum_block](https://user-images.githubusercontent.com/36278576/214148679-4c4ab710-cba1-488e-be74-7b6b41f043f4.png)


The command feature (shown below) will require the execution of some action: 
![feature_command_block](https://user-images.githubusercontent.com/36278576/214148728-44146104-30f7-4329-9001-748c384284d1.png)
Notice that the Command block allows the selection of "UI Override". By clicking this option you can change the colour of the button, as well as the size. Give it a try in your next plug-in project. The “UI Override” functionality is only applicable for plug-in projects. 

##### UI Override Button Sizes

![UI_Modifier_sizes](https://user-images.githubusercontent.com/36278576/214632783-40a601b0-9e5a-4b37-b29b-2f90ecee1394.png)

##### UI Override Button Colouring

![UI_Modifier_colours](https://user-images.githubusercontent.com/36278576/214632833-3c69e680-5d68-478a-b9ff-32f99d6d6684.png)

#### UI Mutator Option
![ui_mutator](https://user-images.githubusercontent.com/36278576/214152453-7fb77e52-c151-4907-bb96-ad794f4f8549.png)
When the "UI Mutators" checkbox is selected, it reveals the group selections for that control. The group name is user-defined and can be used alongside the "Set UI mutator" block to show/hide, disable/enable that control. In this context, groups are linked features, where if you want to have a feature displayed only dependent on other specific values of other features, you would use the “UI Mutator” option to achieve this with the group concept. See the example below for more information. Note, this functionality is only available for plug-in projects and is not related to GenICam nodes IsAvailable/IsImplmented functionality, so it will not be applied for plug-ins. 

##### Set UI mutator block
![ui_mutator_setter](https://user-images.githubusercontent.com/36278576/214154828-2373725d-80da-46a8-a8c9-99b4f911fa5d.png)
This block is used to apply the desired changes to the controls that are part of the named group. The "datavar" must be the same class variable set on the "plug-in data display" block.

#### UI Mutator Example
Below is an example usage of UI Mutator.

![ui_mutator_example](https://user-images.githubusercontent.com/36278576/214386460-3801f8fc-c230-4f18-8118-d53346351a98.png)

Below is an example Plug-in Project using the UI Mutator. The first group is disabled, the second is hidden and the third is untouched.

![UI_Mutator_plugin_Ctrl](https://user-images.githubusercontent.com/36278576/214692763-2e932b9d-1187-433d-a0eb-9133ba06f0d5.png)

***

### UI Binding Block
This block allows for the control of plug-in group navigation. It also allows for making calls to Save and Refresh functions which is also available at plug-in runtime. Note that this functionality is only applicable for plug-in projects.

![ui_call_binding](https://user-images.githubusercontent.com/36278576/214344336-3dc29536-4efa-4b54-9e81-52c5ed728234.png)

When using this feature, it is required to have a "Plug-in Data Display" block added to the project's Plug-in Controls, with an attached data class member variable to carry the state.

![ui_binding](https://user-images.githubusercontent.com/36278576/214344280-c3ec7259-aabb-432d-a53d-c5a55dda967e.png)

Below presents an example and shows how to navigate between plug-in group pages. It is worth noting that when used to jump a plug-in group index, these indexes are 0-based, and the number entered in the field will adjust based on the number of plug-in groups that exist in the plug-in project. 

![ui_binding_example](https://user-images.githubusercontent.com/36278576/214348222-c9d850b0-9af0-4cee-b285-320b817d6faa.png)

***

### Enum
![](PICI-enum.png)  
Enum entries are only meant to go inside a feature block of type enum. They should have both numerical and text values. The numerical values must be unique.

***

### Append to Enum
![add_to_enum](https://user-images.githubusercontent.com/36278576/225081537-815137f4-9e21-44f8-979f-947824db0486.png)
This block will allow you to add entries to an "Enum"-type Plug-in Control Feature. This block may be used anywhere in your Plug-in Project to programatically add entries to an Enum Feature. Please note that this action is temporary and the original values (as defined in the Plug-in Designer) for the Enum Feature will return if the Plug-in is reloaded.

***

### Plug-In Data Display
This block allows for the display for various types of data, as well as enabling functionality to "UI Mutators" and "UI Bindings". These blocks are placed in the Plug-in Control block, similar to the Plug-In Control Feature blocks. Note that this functionality is only available for plug-in projects.

![plugin_data_display](https://user-images.githubusercontent.com/36278576/214352178-b4d4327c-297f-408e-9b1d-1ca05ac63853.png)

<span style="color:red; font-weight:bold;">**Note:** If you intend to leave the display name field empty, replace it with an empty space ' ' to prevent the _DataVar from displaying</span>

It requires a class member variable to hold the state, and these class member variables may NOT be shared with other Plug-In Data Display blocks.

In the type dropdown, the following kinds of data display are available:
- _raw_: Renders arbitrary data held in state variable. (cast to string)
- _html_: Renders arbitrary HTML held in state variable.
- _json_: Renders arbitrary JSON held in state variable.
- _table_: Renders a python dictionary as a table, where the first column are the dictionary keys, and second column the values.
- _image_: Renders an image from the Gallery, where the state variable holds the image filename.
- _text_overlay_: Renders a toast-style notification on the video frame, when accompanying "show_ui" variable is set to True.
- _ui_mutator_: Enables the use of the "Set UI Mutator" block to hide/disable Plug-in Controls. 
- _ui_binding_: Enables the use of the "Call Binding" block to trigger plug-in runtime actions, such as save/reload and to move between different plug-in groups.

![plugin_data_display_example](https://user-images.githubusercontent.com/36278576/214355284-4270ab62-3f96-4736-9e59-ab4b7ba24b1a.png)

And when rendered in the plug-in controls, it looks like this:
![plug-in_data_display_ctrls](https://user-images.githubusercontent.com/36278576/214712944-d063a385-dd9c-4001-aa53-d5c7ad2feea2.png)

***

## UI Blocks
Blocks that are used to modify the look of the plug-in, when in runtime. Note that these blocks are only applicable for plug-in projects. 

***

### UI Modifier
![UI_Modifier](https://user-images.githubusercontent.com/36278576/214156630-5b16ea73-9dde-4b0f-a15d-e2f892c2fe72.png)
This is used to wrap a collection of plug-in control features into it's own Cascading Style Sheet (CSS). This is helpful to put items into a group with a custom border, make buttons align side-by-side, or even override text styles and colours. This is only applicable for plug-in control features as part of a plug-in project, it has no applicability to GenICam nodes within a plug-in. 

***

#### CSS Data Text
Shown above, attached to the "UI Modifier" block.
CSS data is written in this block, and that Cascading Style Sheet (CSS) data is passed down to those controls inside the "UI Modifier" block.

##### Example 1
Using the following Cascading Style Sheet (CSS), we can render a rounded border:
![UI_Modifier_Example1](https://user-images.githubusercontent.com/36278576/214709762-7d16d5c8-39ab-484b-890b-574e660b07a2.png)

Running this plug-in will result in the following appearance:
![UI_Modifier_Example1_ctrl](https://user-images.githubusercontent.com/36278576/214709816-f7f0b706-64ef-47a2-a4ec-a3123e533418.png)

##### Example 2
Using the following Cascading Style Sheet (CSS), we can also render buttons side-by-side:
![UI_Modifier_Example2](https://user-images.githubusercontent.com/36278576/214711259-37067f4e-2274-414a-b6bf-0f20297c8c90.png)

Running this plug-in will result in the following appearance:
![UI_Modifier_Example2_ctrl](https://user-images.githubusercontent.com/36278576/214711276-04aad9fc-a98b-4546-8cb9-9ecfd24ae896.png)

***

## Image Handling
Blocks which are used to load, save and list images from the device the plugin is running on.

***

### Save Image
![](ImH-save-image.png)  
This will save the image stored in the variable selected by the dropdown with the name specified. By default it will be saved in the 'templates' folder of generic images but if 'class' is specified it will be saved under 'classes/class name' such that it can be used for AI classifier training. When doing this it is usually desirable to set the target project to an AI Classifier project. If 'date suffix' is checked a date will be appended to the filename to ensure unique naming.

***

### List Images
![](ImH-list-images.png)  
Returns a list of image names. If class is not specified this is the contents of the 'templates' folder otherwise the contents of the 'classes/class name' folder.
***

### Load Image
![](ImH-load-image.png)  
Attempt to load an image from the templates folder or, optionally, from an image class folder. The image is returned 'as is' by default but a conversion to BGR or grayscale may optionally be specified with the dropdown.

***
