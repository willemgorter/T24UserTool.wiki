# 3	Common features 
Maintaining USER profiles will be done through IDM as of September. Until that time, users can be maintained in T24 through the standard screens. The tool can replace those standard screens and will have reduced functionality compared to the T24 screens, but they enable the user to execute multiple changes in one action, where the changes have been prepared beforehand.
## 3.1	General configuration
The first two lines of each worksheet contain the general configuration, which should be done once generally:
 
![image](https://user-images.githubusercontent.com/73617378/112670854-bdaaee80-8e61-11eb-9167-a10ab742bd28.png)

### 3.1.1	environment
In cell B1, you should choose the environment, you can create your own in the parameter tab with a paste of the first part of the Browser address (Login Screen). The dropdown has some preconfigured environments (you can see the list in the Parameters worksheet)
 
![image](https://user-images.githubusercontent.com/73617378/112670905-d0252800-8e61-11eb-897b-94d3e6498fa2.png)

The 3rd Column contains the Company of your user. It should always be the same for one project, but for the generic model bank for example, the company should be GB0010001.
### 3.1.2	T24 User
You can specify the T24 user that you will be using. If you leave it blank, it will ask it when executing an activity, and store the user here. Please specify the Login Name of the user (like INPUTT)
### 3.1.3	Version
You can specify here the version to use, this doesn't need to be changed except if an environment is missing a version.
### 3.1.4	Function
You can specify VALIDATE or PROCESS. These are OFS functions, where VALIDATE will execute the transaction, capture the result, and then rollback the transaction. It does not change anything in the target environment, and it can be used to test the correctness of the data before execution.
PROCESS will execute the changes in the target environment.
## 3.2	Execution of the OFS
To execute the OFS, click on the button (Create Records or Reset PassWords).
 
![image](https://user-images.githubusercontent.com/73617378/112670977-e6cb7f00-8e61-11eb-8183-2988da753888.png)

This will pop up a Window where you need to enter the password corresponding to the user that is pre-configured (you can also change the User). The User provided here is the Login as used in the T24 login screen. 
After entering the User and Password, click on OK to close the window. It will store the User (but not the password) in the Header. This will start the execution of the OFS.
Check before clicking OK if environment and function are what you want.
## 3.3	Saving and loading the configuration
To enable users to switch to a new version of the excel, without loosing parameters proprietary to the user, it is now possible to save the configuration of this type of configurations, and to reload the same parameters afterwards. Typically, after making sure everything works, and after entering any new environment  data or API keys, you should save your configuration.
### 3.3.1	Saving the configuration
This is done from the “Parameters” worksheet, with the button “Save configuration”:
 
![image](https://user-images.githubusercontent.com/73617378/112671030-f945b880-8e61-11eb-9016-d69474be1dec.png)

The values of certain cells will be saved to a text file “UserToolConfig.txt” in XML format in the same path as the Excel Workbook:
 
![image](https://user-images.githubusercontent.com/73617378/112671082-0c588880-8e62-11eb-93ff-cab86409a018.png)

The list of cells is hardcoded in the excel (please refer to the VBA module “configuration”, function “GetConfiguration” where it can be changed)
In general, most cells that you can change in the “Parameters” worksheet are saved, as well as input sets in other worksheets (list of tables for which to download all data, list of tables for which to create a datadictionary, list of tables for which to translate helptext) 
### 3.3.2	Loading the configuration
To load a configuration, just press the “Load Configuration” button. There is no dialog, it will load the UserToolConfig.txt file present in the directory where the Excel is located. If you have multiple configurations, you need to manage, copy and rename yourself. It will overwrite anything that was located in the cells present in the configuration file, even those that were blank when the file was created (it will empty those cells).
### 3.3.3	Delete private config
There is a button “Delete private config”. This button will delete API keys and all but the first in the configured environments (which should be set to local environment, and is therefore not secret). This will enable you to send the excel to someone else without compromising security. The receiver will be able to reload his own configuration, which should contain his own environments and API keys.
The cells that will be deleted can also be seen in the function “GetConfiguration”, in the tab <ToBeDeletedCells>:
 
![image](https://user-images.githubusercontent.com/73617378/112671144-1c706800-8e62-11eb-83ed-fb10daa52fc5.png)
