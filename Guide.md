# Table of contents
1. [Configuration](#configuration)

2. [Project Management](#project-management)

3. [Tools](#tools)

4. [Variables](#variables)

## Configuration
In the configuration menu it's specified the information necessary to connect to a VoltDB node
1. Hostname: The hostname to the data base node. It can't be a list because it doesn't connect using a driver but instead uses the web API of the server.

2. Username: The username in the database
3. Password: Password of the database
4. Timeout: The time that'll wait the request before throwing a Timeout Error.

Every time the configuration is updated, the schema is also updated.
The information is stored in the localStorage of the browser. **This is a current vulnerability of the app, because it stores the password as a plain text : [Password Stored in Client](https://github.com/aamadeo27/vsqle/issues/1) .**

## Project Management
A Project can be created to save folders and files related to it. This data is stored in the localStorage of the browser.

### Project Explorer
![create-folder-icon](https://i.imgur.com/gYwIrOm.png)
Creates a new source folder

![delete-icon](https://i.imgur.com/beblAnk.png)
Deletes the selected object (file or a folder ).

![rename-icon](https://i.imgur.com/DkqBkfr.png)
Renames the selected object (file or a folder ).

![rename-icon](https://i.imgur.com/ADLSbhK.png)
Download a Project

![rename-icon](https://i.imgur.com/HRyObQ7.png)
Upload a Project

## Tools
### Reload Schema
### Execute
### Save
### Reload File
### Download File
### Upload File

## Variables