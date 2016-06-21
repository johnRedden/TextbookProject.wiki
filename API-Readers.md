> [Wiki](Home) ▸ [API](API Reference) ▸ **Readers**

API Readers are distinct in that no authorization is required to use these calls. This group has two subgroups to it: Singular and Collection.

------------------------------------------

### **Singular**

Singular readers are calls designed for the _complete_ information of a particular entity.

* **/api/catalog.xml**
  ```
  Method: GET
  Mandatory Parameters: ID
  Results: XML
  ```

  Will return an xml view on a singular catalog. Errors are returned in xml form including status and message; read message for information regarding nature of error.

  ID is an existing catalog title of a well formed string.
* **/api/book.xml**
  ```
  Method: GET
  Mandatory Parameters: ID
  Results: XML
  ```

  Will return an xml view on a singular book. Errors are the same as above.
  ID is an existing book id of a well formed 64 bit integer.
* **/api/chapter.xml**
  ```
  Method: GET
  Mandatory Parameters: ID
  Results: XML
  ```

  Will return an xml view on a singular chapter. Errors are the same as above.
  ID is an existing chapter id of a well formed 64 bit integer.
* **/api/section.xml**
  ```
  Method: GET
  Mandatory Parameters: ID
  Results: XML
  ```

  Will return an xml view on a singular section. Errors are the same as above.
  ID is an existing section id of a well formed 64 bit integer.
* **/api/objective.html**
  ```
  Method: GET
  Mandatory Parameters: ID
  Results: HTML Snippet
  ```

  Will return an html snippet view on a singular objective. Errors are in the form of html snippets including information regarding the nature of the error. ID is an existing objective id of a well formed 64 bit integer.

* **/api/parent/:KIND/:ID**
  ```
  Method: GET
  Results: JSON
  Mandatory Parameters: ID
  ```

  Given the required parameters of an objects id and it's kind, this call will return a collection of ID's that make up the object's parent structure. After Status:Success is seen, may check Results for a json object containing Titles for books down to objectives, IDs ob books down to objective, order of chapter down to objective. 

### **Collection**

Singular readers are calls designed for the _general_ information of a particular set of entities.

* /api/catalogs.json
  ```
  Method: GET
  Results: JSON
  Options: None
  ```

  Call will return a complete list of all currently available catalogs. No options exist to narrow the results. Results are organized by Title.

  Error are of the form as http 503(Internal Server Error) errors. Check the header of the incoming request for more information regarding the error.

* /api/books.json
  ```
  Method: GET
  Optional Parameters: Catalog
  Results: JSON
  ```

  Call will return a list of currently available books. Results may be limited by catalog books are listed under. Returned order is by Title. Errors are handled same as above.
* /api/chapters.json
  ```
  Method: GET
  Optional Parameters: BookID
  Results: JSON
  ```

  Call will return a list of currently available chapters. Results may be limited by id of parent book. Results are ordered by Order then Title. Errors are handled same as above.

* /api/sections.json
  ```
  Method: GET
  Optional Parameters: ChapterID
  Results: JSON
  ```

  Call will return a list of currently available sections. Results may be limited by id of parent chapter. Results are ordered by Order then Title. Errors are handled same as above.

* /api/objectives.json
  ```
  Method: GET
  Optional Parameters: SectionID
  Results: JSON
  ```

  Call will return a list of currently available objectives. Results may be limited by id of parent section. Results are ordered by Order then Title. Errors are handled same as above.

* /api/exercises.json
  ```
  Method: GET
  Optional Parameters: ObjectiveID, IKind
  Results: JSON
  ```

  Call will return a list of currently available objectives. Results may be limited by id of parent objective or  exact string match of instruction. Results are ordered by Order then Instruction. Errors are handled same as above.

* /api/toc.xml
  ```
  Method: GET
  Mandatory Parameters: ID
  Results: XML
  ```

  Call will return a view of an entire book by ID. ID must be a well formed 64 bit integer of an existing book. Results are in well formed xml. Errors are handled as xml error with status and message; read message for more information regarding error.
