# 11	Translating online helptext
Although the DataDictionary can be used to update helptext for applications, or create helptext for new local applications, it is not dedicated to helptext. The “Create Helptext” tab is that, and it also allows translation of the helptext in a local language, as well as translation using Microsoft Translator (part of Azure Cognitive Services).

## 11.1	Setting up helptext creation/update and translation
To setup helptext translation, a few things need to be set up in the Parameters tab:
### 11.1.1	Set the paths of the helptext
 
![image](https://user-images.githubusercontent.com/73617378/112689634-da075500-8e7a-11eb-883a-b052a0bda8fa.png)

In the parameters tab in Cell A13, you should give the path to the helptext directory where your T24 installation reads from, or a copy. In A14 you should put the output path. It can be the same path, but if you don’t want to overwrite the original, or if you need to package the helptext files, it is easier to specify a different (local) path for outputting the helptext files. It will create the appropriate folder structure automatically in the output folder.

These two paths are sufficient information to update or create English helptext. If you need to translate, you also need to specify the language number (normally 2), and the language code in non-capital letters. 
### 11.1.2	Activate the automatic translation 
To automatically translate English texts to the target language, the tool can call the Microsoft Translator Service hosted in the Azure cloud (Microsoft Cognitive Services) or Google Translate hosted in the Google Cloud. To use this, the excel tool needs a subscription key, which needs to be copied to the Parameters tab, cell B23 (for Microsoft) or E26 (for Google). Set the translation service you want to use in B19:
 
![image](https://user-images.githubusercontent.com/73617378/112689718-f3a89c80-8e7a-11eb-93ab-38011b55476b.png)

The URLs for the services should be the same for everyone, but might evolve in future.

To obtain a subscription key, you need to either create an Azure account or a Google Cloud Platform account:
#### 11.1.2.1	Microsoft Azure and Cognitive Services
To get a Microsoft Azure Cognitive Services subscription key, you need to create a Microsoft Azure account, and create a Translator resource in the account. To do that, you can follow the instructions described here:
https://docs.microsoft.com/en-us/azure/cognitive-services/translator/translator-text-how-to-signup 

It takes about 5 minutes to sign up and activate the Translator service and obtain your keys, if everything goes well. You need a Microsoft Live account (or create one), as well as a phone (for dual factor authentication), and a credit card (or debit card), although nothing is debited.

The “free” pricing plan allows you to translate up to 2 million characters per month, and will not allow you to translate more (and debit your card) until you upgrade to “pay as you go”.

After activation of the Translator service, the Azure home screen looks like this:
 
![image](https://user-images.githubusercontent.com/73617378/112689794-08853000-8e7b-11eb-801f-bdb5e3b3eb85.png)

Clicking on your resource (willemgorter for me), brings you to the resource menu:
 
![image](https://user-images.githubusercontent.com/73617378/112689845-1aff6980-8e7b-11eb-87cf-d9e04e233d3e.png)

And when clicking on “Keys and Endpoint” in the left-hand menu, you can access and copy the key for the excel tool:
 
![image](https://user-images.githubusercontent.com/73617378/112689868-26529500-8e7b-11eb-8706-bfb3f912b591.png)

After copying the key to the Parameters tab, you can translate English texts retrieved from T24.
#### 11.1.2.2	Google Cloud Platform and Cloud Translation API
To enable translation with Google, you need to create a Google Cloud Platform account. You need a google account to login to Google Cloud Platform. From the Platform Console screen, you need to create a project. After that, choose “API and Services” from the main menu, and click “+ enable APIs and Services”:
  
![image](https://user-images.githubusercontent.com/73617378/112689924-366a7480-8e7b-11eb-96d6-89b8cce26652.png)

![image](https://user-images.githubusercontent.com/73617378/112689967-4aae7180-8e7b-11eb-8fe1-1c90b2260e87.png)

Search for “Translation” and choose to enable Cloud Translation API:

![image](https://user-images.githubusercontent.com/73617378/112690013-61ed5f00-8e7b-11eb-8eec-68b82881e20b.png)![image](https://user-images.githubusercontent.com/73617378/112690057-74679880-8e7b-11eb-86f9-ad22580b84e0.png)
     
On your dashboard, you should have the API enabled:

![image](https://user-images.githubusercontent.com/73617378/112690097-834e4b00-8e7b-11eb-80f4-dae6957b16fa.png)
 
Click on the service, and choose “credentials” from the main menu. The API key will be displayed and you can copy it to the clipboard using the  icon, and then paste it into the excel.:

![image](https://user-images.githubusercontent.com/73617378/112690130-94975780-8e7b-11eb-85cd-ed551253d264.png)
 
## 11.2	Retrieving the helptext
You should start with putting the name of the application for which you want to create or amend the helptext in Cell A4, and then press the button “Get HelpText”, see below for the result when inputting “CUSTOMER” in Cell A4:
 
![image](https://user-images.githubusercontent.com/73617378/112690173-a678fa80-8e7b-11eb-8a41-e68c4fab6bbe.png)

In my case, the Norwegian translation  was already present, and my language was set to Norwegian. In most cases on model bank, the right part will be blank. For local tables, or for tables for which model bank does not have helptext, only columns A, B and C will be filled (retrieved from Standard Selection).
## 11.3	Retrieving Translated helptext
There is a separate button for retrieving Translated helptext. It will read (from the local, that is, the write path) the translated xml file (.\ST\CUSTOMER.no_xml for Norwegian) and fill column I with the translation. It should not be needed, as it is automatically loaded when loading the English helptext if the file is present.
## 11.4	Correcting or creating English helptext
If you want to create or update the English helptext, change or specify the text in column D. in line 3 you should specify the helptext for the application, in the lines 5 and higher the explanations for the corresponding fields. When finished, to create the helptext file, press “write English helptext” button, and retrieve the xml file in the specified local path, to copy it to the server where your T24 installation is reading from.
## 11.5	Translating helptext to local language
You can translate the helptext in column I, either manually, or automatically. To translate manually, just type the text in column I. To translate automatically, select the cells in column D that you want to automatically translate, and press “Azure Translate” button. It will automatically put the translation in the corresponding cell in column I, but only if that cell is empty, so be careful to empty the cell if you want to translate. Be sure to check the automatic translation if you are able to, and correct manually if needed.

Check also if there are no hidden lines!

![image](https://user-images.githubusercontent.com/73617378/112690203-b1cc2600-8e7b-11eb-9a3e-cb4f4fd59e54.png)
 
If the row hight is not correctly adjusted, it might be that you are only seeing the first line if the helptext contains soft returns! Either adjust rowheight, or if you are translating automatically, check the text in the input box after you extended it.

If you are finished, you can press the “write Translated helptext” button to create the helptext file for your local language, which will be in the same directory as the English helptext file in your local path. Copy it to the server in the same way as for English helptext.
## 11.6	Creating translatable helptext for multiple applications
If you want to translate the helptext in Excel, you can create a workbook with a worksheet for each application that you want to translate:
 
![image](https://user-images.githubusercontent.com/73617378/112690249-c3adc900-8e7b-11eb-84b5-58926bfd7f7b.png)

To do that, from the “CreateHelpText” tab, fill in the list in column Q.
* The path and filename of the workbook to be created (make sure there is no existing file with that name in the folder) in cell Q6
* The list of applications starting from Q9

Select the applications to include in the workbook from the list, and click on the button “Application list” just above. Be aware that the system will create copies of the CreateHelpText worksheet in the workbook, renamed to “HT_” plus the name of the application.

![image](https://user-images.githubusercontent.com/73617378/112690306-d7f1c600-8e7b-11eb-9660-29acbd68c141.png)

The buttons will not be working in the new workbook if the USER worksheet is not found in the original path (the macros are not copied to the new workbook!)






