> [Wiki](Home) ▸ **Admin Console**

_These calls are limited to authorized users only, refer to [Permissions](User%20Information#permission-levels) to better understand the nature of this requirement._

Current Permission Requirement: **Administrator**

This section details actions that can be taken by administrative users within the directory `/admin`

### **Accessing The Console**
  
  Accessing the Admin Console is very simple. After logging in with a user who already has Admin privileges, go to the url `/admin`

  Once the response field has the text "Console Ready!", the admin console is completely live. If you do not see this message, check your javascript permissions. There are currently `5` tasks that can be accomplished with the admin console. Documentation on these actions are below. The response field is read only but there are two actions that can be done with the buttons provided on the right. The eraser button will clear the console of all current messages, the contrast icon will change the text field to have a darker color for easy reading.

  _Startup Privileges:_ On startup, only the user who deployed the project has admin privileges. They can then elect to elevate users as detailed below.

### **Changing a User's Permission Level**
  
  Within the console, to change a user's permission type the user's email in the box provided under "Change User's Permission" and select the new permission desired.

  The console will log all responses in the response field below.

### **Creating an Invite user**

  You may invite a new user with a preset permission level with the form "Invite URL". This will create a temporary user that may be invited in using this unique url. This can only be used once and the temporary user will be deleted within 72 hours.

### **Checking the Permission Level of a User**
  
  To check a users permission, type their email in the box provided below the label "Check User's Permission" and submit.

  The console will log the information or an error if the action could not be completed.

### **Delete a User's Registration**

  This call will delete a user--by email--from Users, Logins, and memcache; thereby also forcing a logout. This call will log relevant errors if there are any.

### **Email Lookup**

  If you only have the username of a user you may query the Users table with said name on form "Email Lookup". The console will place all results in the log.

  __Example: Query name of "Bob"__
  ```
bob : Results
    email1@example.com
    email2@example.com
  ```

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