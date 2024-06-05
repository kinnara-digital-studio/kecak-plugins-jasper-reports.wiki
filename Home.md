# Jasper Reports
The plugin contains : 
* Retrieve data from DataList to be used in Jasper Report
* Filtering data using REST API by utilizing parameters or using DataList Filter

## Hierarchical Jasper Report

### Plugin Type
Userview Menu

### Overview
This Jasper Reports contains all the events on Calendar. This Plugin using Jaspersoft Studio to make a report.
![image](https://github.com/kinnara-digital-studio/kecak-plugins-jasper-reports/assets/163828168/8cb24a5a-d1c9-41dd-96b1-9f985924873e)

### Plugin Properties
* Plugin Configuration Menu
![image](https://github.com/kinnara-digital-studio/kecak-plugins-jasper-reports/assets/163828168/d75fa512-3e2f-4e28-967b-a01850e0a39e)
  - Id : Id of plugin (Auto Generate)
  - Custom ID : Custom Id for plugin
  - Label : Label of Plugin

* Plugin Configuration DataList
![image](https://github.com/kinnara-digital-studio/kecak-plugins-jasper-reports/assets/163828168/a7d1494c-bcb2-4de3-a146-440929ccd64c)
  - DataList : The DataList that we use.
  - DataList Filter : Contains name and value used to filter the DataList
  - Sort By : To sort the data based on  several conditions. Can be based on ID, date created, date modified, and many more.
  - Sort Decending : To sort in descending order.
  - Use REST API Driver (Experimental) : To use REST API.

* Plugin Configuration Jasper Reports
![image](https://github.com/kinnara-digital-studio/kecak-plugins-jasper-reports/assets/163828168/810957c8-aee9-4529-873e-96498d76bcc2)
  - Default Output : Default output for Jasper Report can be in HTML or PDF format.
  - Export Options : Jasper report can be exported in PDF or Excel format. Choose one as needed.
  - File Name : The name of the exported Jasper report. 
  - Jasper Report Definition (JRXML) : HTML code that we get from the Jasper source report taht we have created in Jaspersoft Studio. Through this HTML code we can see the appearance of the report that we have created.

* Plugin Report Parameters
![image](https://github.com/kinnara-digital-studio/kecak-plugins-jasper-reports/assets/163828168/5f5f05a0-669e-4cea-9919-551246efab2c)
  - Jasper Parameters : contain the parameters needed to build the form.

### Step-By-Step making Jasper Report using Jaspersoft Studio
* Install Jaspersoft Studio Community, use the ([Jaspersoft Community Edition](https://www.jaspersoft.com/products/jaspersoft-community)) site.
* Open Jaspersoft Studio and create a new project.
* Select JasperReports Project and fill name of the project.
* Open Plugin in Kecak Workflow, in this case we use Calendar and use the DataList.
* Create new userview and edit the userview . Drag and drop the DataList Jasper plugin.
* Reach DataList using url of JSON Array and copy the url.
* Open Jaspersoft Studio Application and new File Data Adapter.
* Fill the file name and don't forget to select the parent folder based on the name of the project and click next.
* Select JSON File as type of Data Adapter and click next.
* Fill the name and fill file/URL using JSON Array URL.
* Open Postman Application and test the connection using the url before, and get the authorization username and password in headers section, then copy it.
![headers postman](https://github.com/kinnara-digital-studio/kecak-plugins-jasper-reports/assets/163828168/62982d10-cc6a-4228-b87a-9bded94968ec)
* Back to Jaspersoft Studio, after fill url click options then select Http Headers and click add.
* Create parameters on kecak, you can use parameters to fetch the required data from web to Jasper or to filter DataList using REST API.
* Fill name of parameter with word "Authorization" and fill value using authorization header from Postman. Click OK.
* Then click Test to check the connection. If you got success notification, the connection is already done. Then click Finish.
* Create a new Jasper Report on the project and select Blank A4.
* Here is the view of Jaspersoft Studio.
![Jaspersoft Studio](https://github.com/kinnara-digital-studio/kecak-plugins-jasper-reports/assets/163828168/3a1775e0-7976-465d-a085-e48b88f76430)
* This is part contains title, page header, column header, detail 1, column footer, page footer, and summary.
![Jaspersoft Studio](https://github.com/kinnara-digital-studio/kecak-plugins-jasper-reports/assets/163828168/44c8fce2-ffdd-41d6-be47-1ac66e7e05fe)
For more details of the Jaspersoft Studio component can be seen in [User Interview and Design View Jaspersoft Studio](https://community.jaspersoft.com/documentation/jaspersoft%C2%AE-studio/tibco-jaspersoft-studio-user-guide/v900/jss-user-_-intro-user-interface/).
* On the right side, there is Palette that contains Basic Elements and Composite Elements. Basic Elements contains Note, Image, Static Text, and many more. Composite Elements contains Page Number, Total Pages, Current Date, Time, and many more.
![image](https://github.com/kinnara-digital-studio/kecak-plugins-jasper-reports/assets/163828168/36b9a482-6b21-4f7d-829e-63b82e05add0)
* Here is an example of using basic elements. 
![Screenshot 2024-06-04 163901](https://github.com/kinnara-digital-studio/kecak-plugins-jasper-reports/assets/163828168/4b5e262e-43be-430c-9d31-6f8c483feb6d)

# Version History
* Initial creation : 2024/06/04