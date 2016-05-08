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

### **Force a User to Log Out**
    
    Within the console, to force a logout type a user's email into the box provided and hit submit. 

    If the user is currently logged in, a success message will be shown. Otherwise the console will provide the information or an error if the action could not be completed.

### **Delete a User's Registration**

    This call will delete a user--by email--from Users, Memchache, and Permissions; thereby also forcing a logout. It is a forward call only and will always return success if the calling user has the permission to do so.

To Be Implemented:
=============================

This section is not currently implemented but details functionality for the future.

- [ ] **Email Lookup**
    - Given username, return a list of emails that have this username.
- [ ] **Memory Console**
    - Sub-Console to facilitate addition and deletion of large quantities of information.
- [ ] **Flush Memory**
    - Sub functionality of Memory Console. Delete all current memory including Users table. This would force a complete server restart.
- [ ] **Messages Field**
    - To better read information returned, have a field for all returned messages.
    - [ ] Clear button
        - To clear information from this field.
