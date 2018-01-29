# Table of contents
1. [Configuration](#configuration)

2. [Project Management](#project-management)

3. [Tools](#tools)

4. [Variables](#variables)

## Configuration
In the configuration menu it's specified the information necessary to connect to a VoltDB node
1. Hostname: The hostname to the node. It can't be a list because it doesn't connect using a driver but instead uses the web API of the server.

2. Username
3. Password
4. Timeout

Every time the configuration is updated, the schema is updated also.
The information is stored in the localStorage of the browser. **This is a current vulnerability of the app, because it stores the password as a plain text : [Password Stored in Client](https://github.com/aamadeo27/vsqle/issues/1) .**

## Project Management
A Project can be created to save folders and files related to it. This data is stored in the localStorage of the browser.

### Create Folder
### Delete Folder
### Rename Folder or Project
### Download a Project
### Upload a Project

## Tools
### Reload Schema
### Execute
### Save
### Reload File
### Download File
### Upload File

## Variables