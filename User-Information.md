> [Wiki](Home) ▸ **User Information**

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


### **Permission Levels**

  Currently there are three levels of permissions you may have on this website:
  ```
  Reader        : Read Only permissions. May not Create, Delete, Modify
  Writer        : Creation permissions. May not Delete
  Administrator : All permissions. May Create, Delete, Modify
  ```
