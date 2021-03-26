# 14	Retrieve Unauthorised records and authorise
## 14.1	Creating a list of INAU records
When installing updates or upgrades, Temenos might deliver datarecords, and these come installed in INAU record status (unauthorised records). To get the list of these unauthorised records, you can use the “INAU applications” tab:

![image](https://user-images.githubusercontent.com/73617378/112691015-fad0aa00-8e7c-11eb-8d9a-11316ab01021.png)
 
When you press the “Get Table List” button, the tool will fetch the complete list of T24 tables that can have unauthorised records (live tables cannot, it needs to have a $NAU value in the suffix list in FileControl), and it will check for each table whether there are unauthorised records. As the core T24 model bank has 3400 tables that can have unauthorised records, it will run 3400 times an enquiry, and this might take some time. To test first, you can lower the “Max Tables” value, to get the complete list set it to 20.000 as shown above.
When finished, it will give the total number of unauthorised records in the header line – if that remains blank, the maximum number of unauthorised records is too low, it needs to be set in the record list tab “INAU records” in the header under Max Lines:
 
![image](https://user-images.githubusercontent.com/73617378/112691078-10de6a80-8e7d-11eb-9d18-29d7701b1aa9.png)

In this tab, when getting the list, it will list all the unauthorised records for all the tables of T24 which can be quite a lot, and it will generate the OFS command for authorising the record.
## 14.2	Authorising INAU records from the list
To authorise the record (after examination and elimination of those that should not or cannot be authorised), you can authorise all records by pressing the “Authorise records” button, or you can make a selection: if you select more than one cell (either horizontally or vertically), it will authorise all the records for the lines that are in the selection (if you select cell B8 and C8, it will authorise the record on line 8 only, if you select B8 to B12 or D12, it will authorise the records from line 8 to 12)
For upgrade purposes, it is best to first retrieve all the records, save the excel list, perform the upgrade/update and re-execute the list retrieval, and then compare the two lists, so you know exactly which records came with the update/upgrade.
