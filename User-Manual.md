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
4. In the 'view' directory terminal, enter `ng serve`.
5. In the 'server' directory terminal, enter `npm start`. `npm i` may need to be entered before 'npm start' to install needed packages.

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

# FAQs
What is a KML file?
What is a GIS file?
What is a classified network?
What is an unclassified network?
What is a "guard"?
What is an API?