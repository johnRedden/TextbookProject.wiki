> [Wiki](Home) ▸ **Authentication**

Authenticating users and maintaining session is an important part of any website, particularly those that handle user data. Below is the documentation regarding how ours accomplishes this.

Structure
==============================

### **Permission Levels**

  Currently there are three levels of permissions you may have on this website:
  ```
  Reader        : Read Only permissions. May not Create, Delete, Modify
  Writer        : Creation permissions. May not Delete
  Administrator : All permissions. May Create, Delete, Modify
  ```

### **Login/Register**

  Login and registration are found at the url's `/login` and `/register` respectively. Both have functionality to redirect back to the original page if `?redirect` has been set to the url of the caller. Login will redirect over to registration if it detects that the user has never logged in before.

  Registration has additional functionality of asking for more information from the user. Currently, this is set to just a screen name; but more can easily be added later.

### **Session**

  Session is handled in a two pronged approach: Local cookie, and server-side memcache.

  The cookie on the user machine for session is titled "Session" and will delete in one hour from creation or last update. This memory holds the user's uuid from the generic google login.

  Server-side memcache on the other hand holds the user's Permission User. This is a structure that will be detailed later. This too deletes one hour after creation. For more information on memcache you may read google's [memcache Documentation](https://cloud.google.com/appengine/docs/go/memcache/reference).

### **Permission User**
  
  Permission User is a structure to handle the following information:
  ```go
  type PermissionUser struct {
    Name       string
    Permission int
    ID         string
    Email      string
  }
  ```
  This struct is the backbone of defining both the information stored about a user and the permissions on data that a user has access to. This struct is created and then submitted to both datastore and memcache. When checking if a user has ever been registered, it is the long-term copy in datastore that is checked.
  
Examples
===============================

### **Example: Creating a Session**

  Creation of a session is relatively easy depending on the information you wish to hold onto in regards to temporary storage.

  This is an example for GoLang Appengine project:
  ```go
  // Gather information wanted in memcache
  newPermissionUser := MakePermissionUser(inName, inPermission, u)

  // Create memcache callback for information to store.
  memcacheValue := func(u *user.User) string {
    return newPermissionUser.ToString()
  }

  // Create Session
  sessionError := CreateSession(w, r, memcacheValue)
  HandleError(sessionError)

  // Session is now created and live for use.
  ```

  _Why was a function passed to CreateSession?_:
  - This function returns the value that we wish to store in memcache. This allows for a very strong level of information passing to the memcache item.

### **Example: Maintaining a Session**

  Due to the amount of work in creating a session, maintaining a session that already exists is very simple.

  This is an example for GoLang Appengine project:
  ```go
  if sessionError := MaintainSession(w, r); sessionError != nil {
    // At this point one of two things has occurred
    // 1. User is not registered with this website
    // 2. User has timed out from their last session
    // You may handle this however you wish.
  }
  ```

### **Example: Verifying Permission Level**

  Checking that a user has correct permissions is just as simple as checking that they are logged in.

  This is an example for GoLang Appengine project:
  ```go
  if validPerm, permissionErr := HasPermission(w, r, MinimalPermissionLevel); !permissionErr {
    // User has not passed permissions,
    // You may handle this however you wish.
  }
  // User has passed with minimal permissions
  ```

### **Example: Retrieving a Logged-In User's Info**

  This is an example for GoLang Appengine project:
  ```go
  userInformation, retrievalError := GetPermissionUserFromSession(ctx)
  HandleError(retrievalError)
  ```

  userInformation, in this context, is a PermissionUser. If there exists an error, it will detail what has gone wrong with retrieval; in this situation permission user will also be a nil-valued PermissionUser struct.
