# 16	Generate menus
This tool will allow you to download a menu hierarchy (typically from HELPTEXT.MAINMENU > 1) from Transact, and then select in a column which menu items you want to pick for a certain role, and a prefix for the menu set. The tool will then Generate the HELPTEXT.MAINMENU and HELPTEXT.MENU records with the prefix corresponding to your choice, as well as list the records that you need to include in a package.

![image](https://github.com/user-attachments/assets/151ed413-f6b7-4eb2-af02-1da920acafc3)

## 16.1	Download a menu hierarchy from Transact from which to pick the options
In the Menus tab, put the Menu recordID in cell D1 (if it is numeric, the tool will understand it is a HELPTEXT.MAINMENU record, else a HELPTEXT.MENU record), choose the correct environment from which to retrieve the data, and click on the “Get Menu” button. This will retrieve the menu in columns A to F.

![image](https://github.com/user-attachments/assets/48062b42-95c1-4295-a01d-d73804761f9c)

## 16.2 Make your choice
In Column G, you will have to make your choice of the submenus to make available for your profile. Start with defining a prefix (please keep it short to 3 letters, in extremis you can go to 5) for your profile, all generated HELPTEXT.MENU record id's will be prefixed with this lettergroup.

You only need to choose the submenus that actually "do" something (that have a version or enquiry as action), the tool will automatically select the required parent hierarchy (when you click on "Analyse"), and put "Add" in column G.

If you want a submenu to be added with all its children, you can also choose ONLY the menu-type parent, if a menu-type is chosen with none of the children selected, all the children will be selected, when you click on Analyse, the tool will put "Parent" in column G.

## 16.3 Preparing the changes
When you click on Analyse, the tool will prepare the changes to be done, without actually changing anything in Transact.
* it will add to the selection all the parents for which children were selected ("Add")
* it will add to the selection all the children for which a parent menu was chose without any children ("Parent")
* it will generate a renumbering of the subvalues of the menu elements that were chosen (in column H)
* it will generate an OFS string for the creation (or modification) of the prefixed submenu record (in column J)
* it will generate a key/value pair for the records that will need to be packed for other environments (in column I)

You can check whether the records the tool added conform to what you wanted to select, and you can check if the OFS seems correct. The tool will generate multiple OFS strings for the same record, actually one string per selected subvalue. The key/value pair for packaging will only be generated for the first OFS string for a record.

**For the top menu**, if it is a numeric value (in general it would be 1), the tool will generate a record with value <original> + 100, in this case 101. **You might need to change this manually** if you have multiple roles based on the same menu, the second one would overwrite the first 101. Just change the value 101 to 102 or whatever number you want your menu to have, **both** in the OFS string (generally, in J4) and in the pack record (I4) _before_ clicking the Update button.

## 16.4 Executing the changes
You can execute the changes with the "Update" button, it will create all the prefixed records. It will try the execution from top to bottom, then again for the failed creations, from bottom to top, as parent menu items will fail if their children are not created (but bottom to top is not possible either, as you cannot create subvalue 3 when subvalue 1 doesn't exist yet). **Please check if there are no errors** after the execution, the result will be written in column K. If necessary (if some dependencies were not resolved), you can execute again, most records will show "LIVE RECORD NOT CHANGED" at that time.

After that, you can check in Temenos Explorer on the environment if the menu was correctly generated

### 16.4.1 Alternative execution
Alternatively, you can execute the changes by copying all the OFS strings, making sure the user/pwd/company are correct, and executing the OFS strings through "tRun tSS GCS" in jShell, or another OFS execution method.

## 16.5 Preparing a package
When you click on "preparing a package", the tool will create a DL.DEFINE package for the list of records in column I.
on a downloaded modelbank, you can find the package typically in C:\Temenos\R25\Env\Slot01\Data\T24\UD\F.DL.DATA (the first part depends on where you installed your modelbank), the directory that was generated will have the name "TMNS000-"<PackName> where PackName is the value you put in cell F2.

![image](https://github.com/user-attachments/assets/4fd9589f-f7eb-4e88-970c-52d1c067dd14)
