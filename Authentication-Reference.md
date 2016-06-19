> [Wiki](Home) ▸ **Authentication**

Authenticating users and maintaining session is an important part of any website, particularly those that handle user data. Below is the documentation regarding how ours accomplishes this.

### **Registration**

### **Logging Out**

### **Login**

  The actions of login are found at the url `/login`. This handler has the functionality to prompt a user to sign-in with a valid google account. Once an account is verified, it will then attempt to find that user's local information. If valid information is found, then a session is set based off of the user id and the user is redirected to any directory off of root, including root itself.

### **Session**

  Session is handled in as a cookie on the user's machine holding their specific UUID. This cookie is titled "Session" and will remain on the user's machine until manually deleted.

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
