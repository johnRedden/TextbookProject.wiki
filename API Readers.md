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

### **Collection**

Singular readers are calls designed for the _general_ information of a particular set of entities.

* /api/catalogs.json
  ```
  Method: GET
  Results: JSON
  ```

  Call will return a complete list of all currently available catalogs. No options exist to narrow the results.

  Error are of the form as http 503(Internal Server Error) errors. Check the header of the incoming request for more information regarding the error.
* /api/books.json
  ```
  Method: GET
  Optional Parameters: Catalog
  Results: JSON
  ```

  Call will return a list of currently available books. Results may be limited by catalog books are listed under. Errors are handled same as above.
* /api/chapters.json
  ```
  Method: GET
  Optional Parameters: BookID
  Results: JSON
  ```

  Call will return a list of currently available chapters. Results may be limited by id of parent book. Errors are handled same as above.
* /api/sections.json
  ```
  Method: GET
  Optional Parameters: ChapterID
  Results: JSON
  ```

  Call will return a list of currently available sections. Results may be limited by id of parent chapter. Errors are handled same as above.
* /api/objectives.json
  ```
  Method: GET
  Optional Parameters: SectionID
  Results: JSON
  ```

  Call will return a list of currently available objectives. Results may be limited by id of parent section. Errors are handled same as above.
* /api/toc.xml
  ```
  Method: GET
  Mandatory Parameters: ID
  Results: XML
  ```

  Call will return a view of an entire book by ID. ID must be a well formed 64 bit integer of an existing book. Results are in well formed xml. Errors are handled as xml error with status and message; read message for more information regarding error.
