> [Wiki](Home) ▸ **User Information**

### **User Structure**
  
  User is a structure to handle the following information:
  ```go
type User struct {
	Name       string
	Email      string
	Permission int
	ID         int64 `datastore:"-"`
}
  ```
  This struct is the backbone of defining both the information stored about a user and the permissions on data that a user has access to. This struct is created and then submitted to both datastore and memcache. When checking if a user has ever been registered, it is the long-term copy in datastore that is checked.

  User implements KeyRetrievable for easy datastore and memcache handling. More information about this interface and it's usage can be found in the Package: Retrievable's [documentation](https://godoc.org/github.com/Esseh/retrievable).

  *A note about information being stored in user:* It is highly recommended for sake of consistency that the email of a user is set as lowered. Google internal emails are cased as the user originally typed even though Google front-end ignores casing.

### **Permission Levels**

  Currently there are four levels of permissions you may have on this website:
  ```
  Reader        : Read Only permissions. May not Create, Delete, Modify
  Editor        : Currently treated as alias of Reader
  Writer        : Creation permissions. May not Delete
  Administrator : All permissions. May Create, Delete, Modify
  ```
  
  Internally, these are handled as enumerated integers. Administrator is set as the highest numbered permission level.

Examples
===============================

### **Example: Verifying a user's permission**
  ```go
  if ok,_ := HasPermission(res, req, AdminPermissions); !ok {
    // Logged in user has failed permission check.
    // Preform whatever actions necessary for this case. 
  }

  // User has passed permission check; ergo, user is logged in and has permission level of at least Admin.
  // Continue with whatever action needed permission.
  ```