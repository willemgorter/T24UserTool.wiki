# 15	Download T24 Data to Excel
This tool will allow you to create an excel with the same structure as a T24 table, with the fields either horizontally or vertically, and to fill that excel with one record (or more, but retrieved one by one), or with all records in the table. It will also allow you to create a new workbook with excel sheets filled with all records in the table for a list of tables. For all these functionalities, you use the “FieldList” tab:
 
![image](https://user-images.githubusercontent.com/73617378/112691473-aaa61780-8e7d-11eb-8ca9-fb6c65e07683.png)

## 15.1	Create an excel with the structure of a T24 table
In the FieldList tab, put the T24 application in cell D2, choose the correct environment from which to retrieve the data, and click on the “Get Field list” button. This will retrieve the Standard Selection record for the table, and decode the selection lists, which will be shown from column U:
 
![image](https://user-images.githubusercontent.com/73617378/112691535-c14c6e80-8e7d-11eb-8e76-b92b5c3cf158.png)

In Column B, you will have a hyperlink to the correct table for all fields that have a limited value list defined.

You now need to decide whether to create the excel with the fields horizontally (and the data in rows), or vertically, with the data in columns (this is useful for SPF for example, which has one data row “SYSTEM”, but lots of columns). For generating a horizontally oriented sheet, click on “Generate”, else click on “Generate Vertical”. The tool will generate a new excel sheet, named “Data_” concatenated with the T24 application name (or “DataV_” with the application, so you can have both at the same time to check which is the better layout):
 
![image](https://user-images.githubusercontent.com/73617378/112691585-d32e1180-8e7d-11eb-936f-6d61e783a471.png)

../..
 
![image](https://user-images.githubusercontent.com/73617378/112691629-df19d380-8e7d-11eb-97a4-8593cc4fd17d.png)

Horizontal layout, the lookuplists start from line 100
 
![image](https://user-images.githubusercontent.com/73617378/112691652-e93bd200-8e7d-11eb-9b06-b9e3b46eb174.png)

Vertical layout, the lookuplists start from column O
## 15.2	Fill the excel with T24 Data
To retrieve data from one record from T24 to the excel, put the Record ID in cell F1, and click on “Retrieve”:
 
![image](https://user-images.githubusercontent.com/73617378/112691696-f953b180-8e7d-11eb-8469-9aab5c4de6f1.png)

Or
 
![image](https://user-images.githubusercontent.com/73617378/112691721-040e4680-8e7e-11eb-9c4e-e1a66256a39e.png)

Because the field “Sector” has to values, the record will use 2 lines or 2 columns, and column B indicates for each line the value number. If you specify another record, it will add it below or to the right of the record already present:
 
![image](https://user-images.githubusercontent.com/73617378/112691748-0ffa0880-8e7e-11eb-85c1-cb9ba7b3e5f8.png)

If you specify “ALL” in F1, Excel will retrieve all records from T24, be careful, that can take a long time. The Position of the lookup lists will get automatically pushed (in leaps of 100 lines, or 15 columns), you can find their new position in F2:
 
![image](https://user-images.githubusercontent.com/73617378/112691801-230cd880-8e7e-11eb-9347-0f60532bd502.png)

You can use the “Empty” button to empty your worksheet again and reposition the lookup lists.
## 15.3	Generating data for a list of applications
Using the table starting column O:
 
![image](https://user-images.githubusercontent.com/73617378/112691841-3455e500-8e7e-11eb-95a4-408744896d02.png)

You can automate data download for a list of T24 applications.

Create the list from P6 onwards. Before downloading the data, it is a good idea to check how many records T24 has (select all the applications you want to use and click “Get numbers”, T24 will put the record count for each application in column Q).

After examining the recordcount, you could decide to put some application vertically (if the recordcount is 1 or 2 for example), in that case, put a “Y” in column R against the application.

You can generate the worksheets in the same workbook, or you can choose to generate them in a new workbook, in that case put a “Y” in Q4, and the filename in P4. If you want to overwrite any existing workbook, put a “Y” in R4, but make sure that the old workbook is not open, because the system won’t be able to delete it.

To generate the data for a list of applications, select the applications from your list, and click “Get Records”. It will, for each application, generate the field list, then generate the worksheet, then fill the worksheet with all records, and then move the worksheet to the new workbook
 
![image](https://user-images.githubusercontent.com/73617378/112691892-459ef180-8e7e-11eb-8b79-b5c5832109f6.png)

