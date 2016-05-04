> [Wiki](Home) ▸ **Admin Console**

_These calls are limited to authorized users only, refer to [Authentication](Authentication Reference) to better understand the nature of this requirement._

Current Permission Requirement: **Administrator**

This section details actions that can be taken by administrative users within the directory `/admin`

### **Accessing The Console**
    
    Accessing the Admin Console is very simple. After logging in with a user who already has Admin privliages, go to the url `/admin`

    _Startup Privlages:_ On startup, only the user who deployed the project has admin privlages. They can then elect to elevate users as detailed below.

### **Changing a User's Permission Level**
    
    Within the console, to change a user's permission type the user's email in the box provieded under "Change User's Premission" and select the new permission desired.

    The console will let you know if the action completed successfully.

### **Checking the Permission Level of a User**
    
    Within the console, to check a users permission, type their email in the box provided below the label "Check User's Permission" and submit.

    The console will provide the information or an error if the action could not be completed.

To Be Implemented:
=============================

This section is not currently implemented but details functionality for the future.

### **Email Lookup**
### **Force Logout**
### **Data Deletion**
### **Flush Memory**
