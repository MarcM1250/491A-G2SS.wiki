# Table of Contents
* [About KML Guard](#about-kml-guard)
* [How to Install](#how-to-install)
* [How to Run](#how-to-run)
* [Components - Technologies Used](#components---technologies-used)
* [How to Contribute](#how-to-contribute)
* [Support](#support)
* [API Documentation](#api-documentation)
  * [Methods](#methods)
    * [Accounts](#accounts-1)
      * [Create an Account](#create-an-account)
      * [Obtain an Authorization Token](#obtain-an-authorization-token)
      * [Get all Accounts](#get-an-account)
      * [Get an Account](#get-an-account)
      * [Delete an Account](#delete-an-account)
    * [Uploads](#uploads-1)
      * [Upload a KML File](#upload-a-kml-file)
      * [Get all Uploads](#get-all-uploads)
      * [Get an Upload](#get-an-upload)
      * [Delete an Upload](#delete-an-upload)
    * [Downloads](#downloads-1)
      * [Download a KML File](#upload-a-kml-file)
      * [Get all Downloads](#get-all-downloads)
      * [Get all Downloads of a User](#get-all-downloads-of-a-user)
* [FAQs](#faqs)

# About KML Guard
KML Guard is a GIS (geographic information system) file hosting service with two interfaces that will support a cross-domain file sharing requirement. The first interface is a **web interface** allowing human users to manually upload individual KML files, along with basic metadata about the file being uploaded – who is uploading it and a brief description of the file. That information, along with the file itself, is accepted by the file upload GUI, and the file and its timestamped metadata is stored in the database. The server then exposes a machine-to-machine **web service API** allowing other applications to query the server for information about KML files currently available, and to pull those files as a response to other API calls.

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

Once view is fully compiled and server is running, navigate to localhost:4200 from your browser.

Login page test account credentials from database:

  test username: 'user'

  test password: 'pass'

# Components - Technologies Used
MEAN stack:

[MongoDB](https://docs.mongodb.com): Document database – used by our back-end application to store its data as JSON (JavaScript Object Notation) documents.

[Express](https://expressjs.com) (sometimes referred to as Express.js): Back-end web application framework running on top of Node.js

[Angular](https://angular.io/docs) (formerly Angular.js): Front-end web app framework; runs your JavaScript code in the user’s browser, allowing your application UI to be dynamic.

[Node.js](https://nodejs.org/en/docs/): JavaScript runtime environment – lets you implement your application back-end in JavaScript.

# How to Contribute
To make our app better, your contributions are very welcome.

**To contribute:**
1. [Fork our repository](https://help.github.com/en/articles/fork-a-repo).
2. Make your contributions to the forked repository.
3. [Create a pull request](https://help.github.com/en/articles/creating-a-pull-request-from-a-fork).

**Our future work/things to contribute:**
1. KML parser for file upload.

**How our files are organized:**

To get to the login UI files:

     view -> src -> components -> login

To get to the main page UI files:

     view -> src -> components -> main

To get to our database model files:

     view -> src -> models

To get to our api files:

     server -> api

# Support
Questions, comments, and concerns can be emailed to: chelseamarfil@yahoo.com

# API Documentation

The API has 3 endpoints: Accounts, Uploads, and Downloads. In order to use the API, an account must be given to your organization. The account will allow user to obtain an authorization token through the API. This token is used to authenticate users and is passed as an Authorization Token header in calls made to the API. The API will always respond in JSON, and arguments to the endpoints will also be in JSON.

## Methods
### Accounts
* [Create an Account](#create-an-account)
* [Obtain an Authorization Token](#obtain-an-authorization-token)
* [Get all Accounts](#get-an-account)
* [Get an Account](#get-an-account)
* [Delete an Account](#delete-an-account)

### Uploads
* [Upload a KML File](#upload-a-kml-file)
* [Get all Uploads](#get-all-uploads)
* [Get an Upload](#get-an-upload)
* [Delete an Upload](#delete-an-upload)

### Downloads
* [Download a KML File](#upload-a-kml-file)
* [Get all Downloads](#get-all-downloads)
* [Get all Downloads of a User](#get-all-downloads-of-a-user)


## Accounts

### Create an Account
| Method | Header | Route            | Description                                                      |
|---------|--------|------------------|------------------------------------------------------------------|
| POST   | Authorization Token    | /api/accounts/create | Allows for the creation of a new account based on passed parameters |

This method requires the account calling the method to have delete permission. A call to this API method will result in the creation of a new account according to the arguments passed in the request body.
#### Parameters
<table>
<tr>
<td><b>username</b><br><i>required</i></td>
<td>A unique username of at least 4 characters<br><i>Example: Mark</i></td>
</tr>
<tr>
<td><b>password</b><br><i>required</i></td>
<td>A password of at least 6 characters<br><i>Example: hd82x23</i></td>
</tr>
<tr>
<td><b>first_name</b><br><i>required</i></td>
<td>The first name of the user<br><i>Example: Mark</i></td>
</tr>
<tr>
<td><b>last_name</b><br><i>required</i></td>
<td>The last name of the user<br><i>Example: Smith</i></td>
</tr>
<tr>
<td><b>organization</b><br><i>optional</i></td>
<td>The organization of the user<br><i>Example: Yneif</i></td>
</tr>
<tr>
<td><b>delete_permission</b><br><i>required</i></td>
<td>Determines if account has permission to delete files (1 = Yes, 0 = No, Default = 0)<br><i>Example: 1</i></td>
</tr>
</table>

#### Request Body Example
```javascript
{
    "username": "user",
    "password": "pass",
    "first_name": "fname",
    "last_name": "lname",
    "organization": "organization",
    "delete_permission": false
}
```

#### Response Example
```javascript
{
    "message": "Account created",
    "account": {
        "_id": "5dc322330f54fb02fcb03227",
        "username": "user",
        "password": "$2b$10$AtlzA1F6EEo3KmaM9YypeuFwUQgmZzGlWbeQRfJoo2LgnFhwD8NE6",
        "first_name": "user",
        "last_name": "user",
        "delete_permission": false,
        "__v": 0
    }
}
```

### Obtain an Authorization Token
| Method | Header | Route            | Description                                                      |
|---------|--------|------------------|------------------------------------------------------------------|
| POST   | None    | /api/accounts/login | Generate an authorization token for a user |


A call to this API method will generate an authorization token for a user according to the arguments passed in the request body. With the token, the user has permission to access the endpoints of the API.
#### Parameters
<table>
<tr>
<td><b>username</b><br><i>required</i></td>
<td>A username of an existing account<br><i>Example: Mark</i></td>
</tr>
<tr>
<td><b>password</b><br><i>required</i></td>
<td>The password of that account<br><i>Example: hd82x23</i></td>
</tr>
</table>

#### Request Body Example
```javascript
{
    "username": "user",
    "password": "pass",
}

#### Response Example
```javascript
{
    "message": "Authentication successful",
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6InVzZXIiLCJ1c2VySWQiOiI1ZGMzMjI5MmMwMzY4MTE1MjRmNTM3NDYiLCJkZWxldGVfcGVybWlzc2lvbiI6ZmFsc2UsImlhdCI6MTU3MzA2OTY4NywiZXhwIjoxNTczMDk4NDg3fQ.__8gvyXDZAZthmEVEkB5zcM8yxoSKR5JlNndUrylL9I",
    "delete_permission": false
}
```

### Get all Accounts
| Method | Header | Route            | Description                                                      |
|---------|--------|------------------|------------------------------------------------------------------|
| POST   | Authorization Token    | /api/accounts/ | Return a list of all accounts in the database |

A call to this API method will return a list of all accounts currently in the database. The response will be a json array. An empty array will be returned if there is no account in the database.

#### Response Example
```javascript
{
   [
    {
        "username": "admin",
        "password": "$2b$10$cL66f3pU.joce66bz8wsZO012QF6gzCS.nspxz2y1DRvtio5KF7dG",
        "organization": "admin",
        "first_name": "admin",
        "last_name": "admin",
        "delete_permission": true
    },
    {
        "username": "user",
        "password": "$2b$10$huKqVqq1g3.VDObEUxNw2Ox55QXTLT.Y2043VWRAmlkCtCzuhniJO",
        "first_name": "user",
        "last_name": "user",
        "delete_permission": false
    }
]
}
```

### Get an Account
| Method | Header | Route            | Description                                                      |
|---------|--------|------------------|------------------------------------------------------------------|
| GET   | Authorization Token    | /api/accounts/username | Return the account information of the specified username |

A call to this API method will return an account with the specified username. The response will be a json object. A message "account does not exist" will be return if the account is not found in the database.

#### Response Example
```javascript
{
    "_id": "5dc32292c036811524f53746",
    "username": "user",
    "password": "$2b$10$huKqVqq1g3.VDObEUxNw2Ox55QXTLT.Y2043VWRAmlkCtCzuhniJO",
    "first_name": "user",
    "last_name": "user",
    "delete_permission": false
}
```

### Delete an Account
| Method | Header | Route            | Description                                                      |
|---------|--------|------------------|------------------------------------------------------------------|
| DELETE   | Authorization Token    | /api/accounts/username | Delete the account with the specified username |

This method requires the account calling the method to have delete permission. A call to this API method will remove the account with the specified username. The account will be permanently deleted from the database. A message "account deleted" will be return if the method is successful.

#### Response Example
```javascript
{
    "message": "Account deleted"
}
```

## Uploads 

### Upload a KML File
| Method | Header | Route            | Description                                                      |
|---------|--------|------------------|------------------------------------------------------------------|
| POST   | Authorization Token    | /api/uploads/ | Generate an authorization token for a user |

A call to this API method will result in the creation of a new upload according to the arguments passed in the request body. The format of the arguments in the request body must be a multi-part form. 
#### Parameters
<table>
<tr>
<td><b>title</b><br><i>required</i></td>
<td>A name for the upload<br><i>Example: Fire Alert</i></td>
</tr>
<tr>
<td><b>Description</b><br><i>required</i></td>
<td>A short description of the KML file<br><i>Example: There is a fire at District 1 at...</i></td>
</tr>
<tr>
<td><b>File</b><br><i>required</i></td>
<td>A KML file to be uploaded<br><i>Example: file.kml</i></td>
</tr>
</table>

#### Response Example
```javascript
{
    "message": "Upload created successfully",
    "createdUpload": {
        "_id": "5dc32405c036811524f53747",
        "title": "test_title",
        "description": "test_description",
        "upload_date": "2019-11-06T19:50:29.741Z",
        "upload_by": "admin",
        "last_modified": "2019-11-06T19:50:29.741Z",
        "filename": "4mb.kml",
        "file_size": 4695702
    }
}
```

### Get all Uploads
| Method | Header | Route            | Description                                                      |
|---------|--------|------------------|------------------------------------------------------------------|
| GET   | Authorization Token    | /api/uploads/ | Return a list of all uploads in the database |

A call to this API method will return a list of all uploads currently in the database. The response will be a json array. An empty array will be returned if there is no upload in the database.

#### Response Example
```javascript
[
    {
        "_id": "5dc32467c036811524f5376d",
        "title": "test_title",
        "description": "test_description",
        "upload_date": "2019-11-06T19:52:07.070Z",
        "last_modified": "2019-11-06T19:52:07.070Z",
        "upload_by": "admin",
        "filename": "MA_cities.kml",
        "file_size": 7890,
        "parser_status": {
            "valid": true,
            "result": "OK",
            "messages": []
        },
        "checksum": "804d86b45d5183145f676af66b8310e5"
    },
    {
        "_id": "5dc32457c036811524f5375a",
        "title": "test_title",
        "description": "test_description",
        "upload_date": "2019-11-06T19:51:51.538Z",
        "last_modified": "2019-11-06T19:51:51.538Z",
        "upload_by": "admin",
        "filename": "4mb.kml",
        "file_size": 4695702,
        "parser_status": {
            "valid": false,
            "result": "FATAL_ERROR",
            "messages": [
                "[fatal] Content is not allowed in prolog. (1:1)",
                "[fatal] Content is not allowed in prolog."
            ]
        },
        "checksum": "7ec107546880d01073e3c79fc0a14986"
    }
]
```

### Get an Upload
| Method | Header | Route            | Description                                                      |
|---------|--------|------------------|------------------------------------------------------------------|
| GET   | Authorization Token    | /api/uploads/:uploadID | Return an upload with the specified ID |

A call to this API method will return an the upload information according to the upload ID specified in the route. The upload information include the upload_id, files_id, subject, description, upload_date, upload_by, filename, file_size, delete_date, delete_by, last_modified, and parser_errors.

#### Response Example
```javascript
{
    "upload": {
        "_id": "5dc32467c036811524f5376d",
        "title": "test_title",
        "description": "test_description",
        "upload_date": "2019-11-06T19:52:07.070Z",
        "last_modified": "2019-11-06T19:52:07.070Z",
        "upload_by": "admin",
        "filename": "MA_cities.kml",
        "file_size": 7890,
        "parser_status": {
            "valid": true,
            "result": "OK",
            "messages": []
        },
        "checksum": "804d86b45d5183145f676af66b8310e5"
    }
}
```

### Delete an Upload
| Method | Header | Route            | Description                                                      |
|---------|--------|------------------|------------------------------------------------------------------|
| DELETE   | Authorization Token    | /api/uploads/:uploadID | Remove the KML file with the specified ID |

This method requires the account calling the method to have delete permission. A call to this API method will delete the file with the specified upload ID. The targeted KML file will be removed from the database and the fields "delete_date" and "delete_by" will be updated to the upload information.

#### Response Example
```javascript
{
    "message": "File deleted"
}
```

## Downloads

### Download a KML File
| Method | Header | Route            | Description                                                      |
|---------|--------|------------------|------------------------------------------------------------------|
| POST   | Authorization Token    | /api/uploads/:uploadID | Return a download of the KML file with the specified ID |

A call to this API method will return a download of the KML file with the specified upload ID. A download entry will be saved in the database with the following fields: download_id, upload_id, download_date, download_via, and download_by.

### Get all Downloads
| Method | Header | Route            | Description                                                      |
|---------|--------|------------------|------------------------------------------------------------------|
| GET   | Authorization Token    | /api/downloads/ | Return a list of all downloads in the database |

A call to this API method will return a list of all downloads currently in the database. The response will be a json array. An empty array will be returned if there is no download in the database.

#### Response Example
```javascript
{
    "downloads": [
        {
            "_id": "5da783d029f7d603b09ee940",
            "upload_id": "5da783d029f7d603b09ee93e",
            "download_by": "user",
            "download_via": "API"
        },
        {
            "_id": "5da783d229f7d603b09ee943",
            "upload_id": "5da783d229f7d603b09ee941",
            "download_by": "user",
            "download_via": "API"
        },
        {
            "_id": "5da783d429f7d603b09ee946",
            "upload_id": "5da783d429f7d603b09ee944",
            "download_by": "user",
            "download_via": "API"
        }
]
```

### Get all Downloads of a User
| Method | Header | Route            | Description                                                      |
|---------|--------|------------------|------------------------------------------------------------------|
| GET   | Authorization Token    | /api/uploads/:username | Return a list of all downloads made by the specified username |

A call to this API method will return a list of all downloads made by a specific account. 

#### Response Example
```javascript
{
    "downloads": [
        {
            "_id": "5da783d029f7d603b09ee940",
            "upload_id": "5da783d029f7d603b09ee93e",
            "download_by": "user",
            "download_via": "API"
        },
        {
            "_id": "5da783d229f7d603b09ee943",
            "upload_id": "5da783d229f7d603b09ee941",
            "download_by": "user",
            "download_via": "API"
        },
        {
            "_id": "5da783d429f7d603b09ee946",
            "upload_id": "5da783d429f7d603b09ee944",
            "download_by": "user",
            "download_via": "API"
        }
]
```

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