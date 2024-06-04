# Jasper Reports
This plugin contains :
* 

## Hierarchical Jasper Report

### Plugin Type
Userview Menu

### Overview
This Jasper Reports contains all the events on Calendar. This Plugin using Jaspersoft Studio to make a report.
![image](https://github.com/kinnara-digital-studio/kecak-plugins-jasper-reports/assets/163828168/8cb24a5a-d1c9-41dd-96b1-9f985924873e)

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
* Back to Jaspersoft Studio, after fill url click options then select Http Headers and click add.
* Fill name of parameter with word "Authorization" and fill value using authorization header from Postman. Click OK.
* Then click Test to check the connection. If you got success notification, the connection is already done. Then click Finish.
* Create a new Jasper Report on the project and select Blank A4.
* Here is the view of Jaspersoft Studio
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