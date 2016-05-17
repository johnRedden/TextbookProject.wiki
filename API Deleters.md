> [Wiki](Home) ▸ [API](API Reference) ▸ **Deleters**

_These calls are limited to authorized users only, refer to [Authentication](Authentication Reference) to better understand the nature of this requirement._

Current Permission Requirement: **Administrator**

These calls handle the destruction of this projects entities.

These calls have a collective set of error codes described below:
```
Code:   Message
  0 :   Success, all actions completed.
400 :   Failure, required parameters missing; check reason for missing parameter.
418 :   Failure, authentication error; check login status or permission to verify ability to perform this action.
500 :   Failure, Internal Services Error. Thrown when removal from Datastore cannot be completed.
```

------------------------------------------

* **/api/delete/catalog**
  ```
  Method: POST
  Mandatory Parameters: ID
  Results: JSON
  ```

  Will delete a catalog that has ID and all structures who have this catalog as a parent. ID must be a valid 64 bit integer.

* **/api/delete/book**
  ```
  Method: POST
  Mandatory Parameters: ID
  Results: JSON
  ```

  Will delete a book that has ID and all structures who have this book as a parent. ID must be a valid 64 bit integer.

* **/api/delete/chapter**
  ```
  Method: POST
  Mandatory Parameters: ID
  Results: JSON
  ```

  Will delete a chapter that has ID and all structures who have this chapter as a parent. ID must be a valid 64 bit integer.

* **/api/delete/section**
  ```
  Method: POST
  Mandatory Parameters: ID
  Results: JSON
  ```

  Will delete a section that has ID and all structures who have this section as a parent. ID must be a valid 64 bit integer.

* **/api/delete/objective**
  ```
  Method: POST
  Mandatory Parameters: ID
  Results: JSON
  ```

  Will delete an objective that has ID. ID must be a valid 64 bit integer.

* **/api/delete/exercise**
  ```
  Method: POST
  Mandatory Parameters: ID
  Results: JSON
  ```

  Will delete an exercise that has ID. ID must be a valid 64 bit integer.

