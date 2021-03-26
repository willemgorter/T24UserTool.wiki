13	Update EB.USER.ROLE# S and USER.SMS.GROUPS
The security management in T24 is done through these two applications: a User is assigned one or more roles, a role is composes of multiple USER.SMS.GROUPS (USG's), and in a USG is defined exactly what function is allowed on what application, version or enquiry, with what datarestrictions.

To update these rights can be very tedious in T24, and the process is prone to mistakes. It is much easier to do the work in Excel and export this to T24. To do this, there is an excel sheet UserRoles:

![image](https://user-images.githubusercontent.com/73617378/112690629-66664780-8e7c-11eb-8374-980bfb7298fd.png)
 
## 13.1	Retrieve EB.USER.ROLES
There is no specific setup necessary for this sheet, the first action is to retrieve from T24 the EB.USER.ROLE records that will list the USG's per role. Click on the "Retrieve Roles" button:
 
![image](https://user-images.githubusercontent.com/73617378/112690692-80a02580-8e7c-11eb-9815-1ccc305c3a8b.png)

The various Roles present in the environment are retrieved, and a blank line is present between the roles.
## 13.2	Updating Roles
Either the description or the list of USG's can be amended, and the tool will update T24 when using "Update Role" button. To ensure that the correct Role is updated, select more than one cell in column A, where the selection includes all the names of the Roles you want to update.
 
![image](https://user-images.githubusercontent.com/73617378/112690719-8ac22400-8e7c-11eb-9158-b5ece6464b73.png)

The above selection would update the two profiles BLM.LDBVIEW and VCCA, regardless of which USG's are included in the selection.

To update one Role, please select at least one cell above or below it too.

Click on the "Update Role" button to update T24.
## 13.3	Retrieve USG
Most of the work is generally done on the USER.SMS.GROUP's. After selecting one or more roles (see above paragraph), when clicking the "Retrieve USG" button, the tool will create A NEW WORKSHEET in the current workbook per selected Role.
The worksheets will be situated as the last sheets, and their name will be "USG_" concatenated with the Role name:
 
![image](https://user-images.githubusercontent.com/73617378/112690752-9d3c5d80-8e7c-11eb-90b8-58d3e614eede.png)

If you want only to edit one specific USG, you can even just  create the input yourself, the role doesn't need to exist:

![image](https://user-images.githubusercontent.com/73617378/112690785-aa594c80-8e7c-11eb-8364-819ecc01da34.png)
 
TEMP is used only for the name of the resulting worksheet, but is not checked. Be careful to add a '@ before the USG you want to edit.
## 13.4	USER.SMS.GROUP worksheet
The created worksheet lists for the profile all USG's with for all USG's the applications that are allowed and per application the functions and the filter:

![image](https://user-images.githubusercontent.com/73617378/112690816-b7763b80-8e7c-11eb-9639-3ac4387e90ee.png)
 
## 13.5	Create USG's
When clicking on the "Create USG's" button, without a specific selection, the entire list of USG's is created in the target environment. This can be used easily to transfer profiles from one environment to another: retrieve from one environment, change environment (cell B2 in the USG_ worksheet), and click Create USG's.

Alternatively, if your selection is one single non-blank cell in column A, it will only execute that one USG.
### 13.5.1	Execution line per line
Mostly, USG's have huge lists of Applications, and an http-request is limited. Therefore the tool will update the USG multivalue by multivalue (or visually, Excel line by Excel line). This might take a certain time,you can follow the progress in the "OFS" column. The execution will stop as soon as it encounters an error.

### 13.5.2	Fixing errors
When executing, T24 will skip all the lines where the "OFS" column is filled. Therefore, when you encounter an error in line 351 (multivalue 348), empty for that line only column J and L, fix the error (probably somewhere a spelling mistake, take a look at the result in column L before you delete it), and click the button again, it will continue where it left off.
### 13.5.3	 Special uses
When you only want to add or remove a function ("A" or "I") on an existing Application, and not change anything else, put everywhere in the whole sheet "STOP" (or anything else, just not blank) in column J, and make just for the line where you want to change something the J column blank. It will only execute the change for that single multivalue.
 
![image](https://user-images.githubusercontent.com/73617378/112690867-c826b180-8e7c-11eb-8a63-7a5cc4f4bdf5.png)

If you want to remove multi-values, this cannot be done with the tool. You can overwrite the values with already existing values keeping all the multivalues present. Alternatively, you can edit the USG with T24 browser and delete the multi-value sets there, then re-retrieve the Role in a new sheet.
