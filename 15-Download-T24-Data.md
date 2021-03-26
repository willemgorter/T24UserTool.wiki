15	Down# load T24 Data to Excel
This tool will allow you to create an excel with the same structure as a T24 table, with the fields either horizontally or vertically, and to fill that excel with one record (or more, but retrieved one by one), or with all records in the table. It will also allow you to create a new workbook with excel sheets filled with all records in the table for a list of tables. For all these functionalities, you use the “FieldList” tab:
 
## 15.1	Create an excel with the structure of a T24 table
In the FieldList tab, put the T24 application in cell D2, choose the correct environment from which to retrieve the data, and click on the “Get Field list” button. This will retrieve the Standard Selection record for the table, and decode the selection lists, which will be shown from column U:
 
In Column B, you will have a hyperlink to the correct table for all fields that have a limited value list defined.

You now need to decide whether to create the excel with the fields horizontally (and the data in rows), or vertically, with the data in columns (this is useful for SPF for example, which has one data row “SYSTEM”, but lots of columns). For generating a horizontally oriented sheet, click on “Generate”, else click on “Generate Vertical”. The tool will generate a new excel sheet, named “Data_” concatenated with the T24 application name (or “DataV_” with the application, so you can have both at the same time to check which is the better layout):
 
../..
 
Horizontal layout, the lookuplists start from line 100
 
Vertical layout, the lookuplists start from column O
## 15.2	Fill the excel with T24 Data
To retrieve data from one record from T24 to the excel, put the Record ID in cell F1, and click on “Retrieve”:
 
Or
 
Because the field “Sector” has to values, the record will use 2 lines or 2 columns, and column B indicates for each line the value number. If you specify another record, it will add it below or to the right of the record already present:
 
If you specify “ALL” in F1, Excel will retrieve all records from T24, be careful, that can take a long time. The Position of the lookup lists will get automatically pushed (in leaps of 100 lines, or 15 columns), you can find their new position in F2:
 
You can use the “Empty” button to empty your worksheet again and reposition the lookup lists.
## 15.3	Generating data for a list of applications
Using the table starting column O:
 
You can automate data download for a list of T24 applications.

Create the list from P6 onwards. Before downloading the data, it is a good idea to check how many records T24 has (select all the applications you want to use and click “Get numbers”, T24 will put the record count for each application in column Q).

After examining the recordcount, you could decide to put some application vertically (if the recordcount is 1 or 2 for example), in that case, put a “Y” in column R against the application.

You can generate the worksheets in the same workbook, or you can choose to generate them in a new workbook, in that case put a “Y” in Q4, and the filename in P4. If you want to overwrite any existing workbook, put a “Y” in R4, but make sure that the old workbook is not open, because the system won’t be able to delete it.

To generate the data for a list of applications, select the applications from your list, and click “Get Records”. It will, for each application, generate the field list, then generate the worksheet, then fill the worksheet with all records, and then move the worksheet to the new workbook
 

