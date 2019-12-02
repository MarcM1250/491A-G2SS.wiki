# Table of Contents  
* [About our System](#about-our-system)
  * [System Context](#system-context)
  * [System Motivation - Problem to Solve](#system-motivation---problem-to-solve)
* [How to Install](#how-to-install)
* [How to Run](#how-to-run)
* [Features of our System](#features-of-our-system)
  * [Creating Accounts](#creating-accounts)
  * [Logging In](#logging-in)
  * [Downloading Files](#downloading-files)
  * [Deleting Files](#deleting-files)
  * [Uploading Files](#uploading-files)
* [Table Usability](#table-usability)
  * [Filter Bar](#filter-bar)
  * [Sorting](#sorting)
* [FAQs](#faqs)

# About our System

## System Context
KML Guard is a GIS (geographic information system) file hosting service with two main interfaces that will support a cross-domain file sharing requirement. The first interface is a web interface allowing human users to manually upload individual KML files, along with basic metadata about the file being uploaded – who is uploading it and a brief description of the file. That information, along with the file itself, is accepted by the file upload GUI, and the file and its timestamped metadata is stored in the database. The server then also exposes a machine-to-machine web service API allowing other applications to query the server for information about KML files currently available, and to pull those files as a response to other API calls.

## System Motivation - Problem to Solve
G2 Software Systems​ (G2SS) contracts with numerous ​DoD agencies​ including NORAD/US Northern Command. At NORAD, G2SS supports ​mission partners​ such as National Guard units, FEMA, state or local governments, etc., sharing GIS files, usually as KML, which provide amplifying information for the US DoD to provide support to those civilian authorities. In order to provide that support, the US DoD needs to engage their resources at the classified level, and so data provided by a state or county, for instance showing flood plain mapping data, needs to be transferred from an unclassified network to a classified one so that the DoD can engage some of their own mission systems to provide machinery, manpower, or other resources in support of civil authority.

# How to Install
1. [Create a GitHub account](https://github.com/join) or [login to your GitHub account](https://github.com/login). 
2. [Install Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git) if you don't already have it on your machine. 
3. [Configure Git](https://git-scm.com/book/en/v2/Getting-Started-First-Time-Git-Setup) if you haven't already.
4. Clone our GitHub repository by entering into your terminal:
`git clone https://github.com/MarcM1250/491A-G2SS`

# How to Run
1. Go into the project directory by entering into your terminal:
`cd 491A-G2SS`
2. Go into the 'view' directory by entering into your terminal:
`cd view`
3. Open a new, separate terminal window and go into the 'server' directory by entering into the new terminal window:
`cd 491A-G2SS/server`
4. In the 'view' directory terminal, enter `npm start`.
5. In the 'server' directory terminal, enter `npm start`. (**NOTE:** `npm i` may need to be entered before 'npm start' to install needed packages.)

Once view is finished compiling and the server is running, navigate to localhost:8080 from your browser.

Login page test account credentials from database:

  test username: 'user'

  test password: 'pass'
# Features of our System

## Creating Accounts 
An account is required to use KML Guard. 

Only **G2SS account administrators** can create and administer accounts to users such as Mission Partners, DoD Agencies, and other G2SS personnel.

To create an account, an account administrator can follow these steps:
1. Navigate to the KML Guard website where you will be greeted by the login page.
2. Enter your admin username and password.
3. Upon successful login, you are navigated to our main page.
4. At the top right of the main page, there is a 'Create Account' button that is only visible to users logged in with admin credentials. Click this button.
5. Our web form will give you four prompts which must be completed.
  
   5.1 **First Name**: First name of the user the account is being created for. e.g. `John`

   5.2 **Last Name**: Last name of the user the account is being created for. e.g. `Doe`

   5.3 **Email**: Email address of the user the account is being created for. e.g. `john.doe@hotmail.com`
   
   5.4 **Username**: A username for the user that is at least 6 characters long, containing only A-Z, 0-9, and special characters !, @, #, etc. e.g. `G2SSjohn`
   
   5.5 **Password**: A password for the user that is at least 10 characters, contains at least one number character, and one special character. e.g. `!nS3cur3p455w0rd`
   
   5.6 **Confirm Password**: Type the password you just entered in the previous field.

## Logging In
![login](https://user-images.githubusercontent.com/29315044/56463456-5341c780-6389-11e9-8c65-e0d2e5e23af0.png)

This will be the first page you'll see when you visit our web interface. 

To log into your account, simply enter your credentials into the fields provided and click the _Login_ button.

## Downloading Files
After logging in, you should be brought to the main page containing the table of uploaded files:

![image](https://user-images.githubusercontent.com/36463798/56482812-e870b900-647a-11e9-8829-b7df509b39bc.png)

<br/>
<br/>

Click on the row of the file you want to download to expand the details:

![D1](https://user-images.githubusercontent.com/36463798/56483617-eb21dd00-647f-11e9-8d67-0b6b5fd3c2e7.png)

<br/>
<br/>

Now click on the green Download button located on the right side of the expanded details section. The file should now begin to download:

![D2](https://user-images.githubusercontent.com/36463798/56483622-f6750880-647f-11e9-8418-ddd92865af85.png)

## Deleting Files
After logging in, you should be brought to the main page containing the table of uploaded files:

![image](https://user-images.githubusercontent.com/36463798/56482812-e870b900-647a-11e9-8829-b7df509b39bc.png)

<br/>
<br/>

Click on the row of the file you want to delete to expand the details:

![D1](https://user-images.githubusercontent.com/36463798/56483617-eb21dd00-647f-11e9-8d67-0b6b5fd3c2e7.png)

<br/>
<br/>

Now click on the red Delete button located on the right side of the expanded details section:

![D3](https://user-images.githubusercontent.com/36463798/56483627-00970700-6480-11e9-85e9-24b27f470101.png)

The file will be deleted and will no longer show up on the table:

![Delete2](https://user-images.githubusercontent.com/36463798/56483097-844ef480-647c-11e9-908f-a9baddc71d1e.PNG)

## Uploading Files
On the main page of tables, click on the Upload button found on the footer menu:

![Upload 1](https://user-images.githubusercontent.com/36463798/56483427-cb3de980-647e-11e9-957c-de78e91640a8.PNG)

<br/>
<br/>

Upon clicking the Upload button, a form will appear. Fill out the corresponding Filename, File Description, and choose the target file from your computer:

![image](https://user-images.githubusercontent.com/36463798/56483449-ead51200-647e-11e9-976a-8898ce42e378.png)

<br/>
<br/>

After everything is filled out, click the green Submit button to submit the Upload Form:

![Upload3](https://user-images.githubusercontent.com/36463798/56483523-528b5d00-647f-11e9-8c8d-7b39a52c5c2a.PNG)

# Table Usability
## Filter Bar
To more easily find the KML files you are looking for, you can use the filter bar found above the file table.
![image](https://user-images.githubusercontent.com/36463798/68334958-694a7780-0090-11ea-9fa3-8ea5a5d6b10b.png)

By default, it will filter by the Title of the file. To change what aspect of the file is being filter, click on the dropdown box to the left of the filter bar.

![image](https://user-images.githubusercontent.com/36463798/69989208-fbab3300-14f7-11ea-9125-48c131ba56bc.png)

From the dropdown box, click either Title, Filename, Uploader, or Upload Date to set the filter to that.

After you are satisfied with the selected filter, type in the filter bar to the right of the dropdown box to start filtering.

![image](https://user-images.githubusercontent.com/36463798/69989292-2a290e00-14f8-11ea-87e4-347f202cec7d.png)


However, if you selected Upload Date from the dropdown box you may notice the filter bar has now changed to a three section filter bar.

![image](https://user-images.githubusercontent.com/36463798/69989322-40cf6500-14f8-11ea-96fe-3d4895613cb8.png)

Here, you will need to enter your preferred Upload Date in the form of MM/DD/YYYY.
The corresponding boxes follow this format with the first box taking 2 digits for the Month, the second box taking 2 digits for the Day, and the last box taking 4 digits for the Year.

![image](https://user-images.githubusercontent.com/36463798/69989497-91df5900-14f8-11ea-8f7b-739f3ade24d3.png)

## Sorting
If you need a more basic way of moving files around, you can simply sort files in increasing or decreasing order by Title, Upload Date, or the Uploader.

To do so, you just need to click on either the Title, Upload Date, or Uploaded By header on the file table.

![image](https://user-images.githubusercontent.com/36463798/69989637-dd920280-14f8-11ea-8b31-5dc7fe5ee44f.png)

Clicking on a header will display an arrow indicating it is sorting that header either in increasing (Up) or decreasing (Down) order.

![image](https://user-images.githubusercontent.com/36463798/69989672-f8fd0d80-14f8-11ea-9083-6589854b7cf9.png)

Both Title and Uploader sorting will sort alphabetically while the Upload Date sorting will sort by most recent or least recent.


# FAQs
**What is an API?**

An API is a set of functions allowing the creation of applications that access the features or data of an operating system, application, or other service.

In the case of our project, we are developing an API for developers to use to access the files in our system.

**What can I contribute to this project?**

We currently need to implement a KML parser for file uploads.

**Who are the primary actors of the Web UI?**

Mission partners operating on unclassified networks. Mission partners primarily upload KML files. 

**Who are the primary actors of the API?**

DoD agencies operating on classified networks. These actors will use our API in their applications to retrieve the files in our system. These files provide amplifying information, especially during an emergency or crisis. Our API will allow them to see these files and, in turn, engage support and mission systems at the classified level.

**What is a "guard"?**

A guard is also known as a “cross domain solution” or CDS. It is a term used in the DoD world for a very special piece of hardware/software that has been authorized to “bridge” between an unclassified network and a classified one, or between two classified networks where they are rated at different levels of classification, like between a SECRET network and a TOP SECRET one. For our project, nothing will touch the guard. Hypothetically, software running on that guard box would reach out and “tickle” our web APIs to pull up an unclassified KML file. The guard would invoke our API to get the KML file and then subject it to 89 gazillion types of security scans, and then place it into a purgatory area where it can eventually be made available to computers running on the SECRET network. 

Source: our industry stakeholder

**What is KML?**

"Keyhole Markup Language (KML) is an XML-based format for storing geographic data and associated content and is an official Open Geospatial Consortium (OGC) standard. KML is a common format for sharing geographic data with non-GIS users as it can be easily delivered on the Internet and viewed in a number of free applications, including Google Earth and ArcGIS Explorer. KML files have either a .kml or .kmz (for compressed or zipped KML files) file extension." 

Source and for further information: http://desktop.arcgis.com/en/arcmap/10.3/manage-data/kml/what-is-kml-.htm

**What is GIS?**

"A geographic information system (GIS) is a framework for gathering, managing, and analyzing data. Rooted in the science of geography, GIS integrates many types of data. It analyzes spatial location and organizes layers of information into visualizations using maps and 3D scenes. ​With this unique capability, GIS reveals deeper insights into data, such as patterns, relationships, and situations—helping users make smarter decisions."

Source and for further information: https://www.esri.com/en-us/what-is-gis/overview

**Will this system actually be used in the real world?**

Not right away. Our team is working on an “early prototype.” If government customers wanted to move forward after this phase, then our software would be put through some rigorous testing and code quality evaluations before being staged for further testing on some closed, protected networks.  And then, if all hurdles are cleared, the software might be deployed to some cloud servers and used by actual mission partners to exchange GIS data. 

**Classified vs. unclassified**

Classified: Designated as officially secret and to which only authorized people may have access.

Unclassified: Not designated as secret.

**What is a mission partner?**

A mission partner is any agency, DoD or non-DoD, that has a role to play in supporting any authority, civilian or military, during any sort of mission.

Source: our industry stakeholder.

**What is a civilian authority?**

A civilian authority is some non-DoD gov’t agency (local, city, county, state, or federal) that is “in charge” during some event or crisis.

Source: our industry stakeholder.