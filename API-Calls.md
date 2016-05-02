# API Documentation

API calls exist in three forms: Readers, Writers, and Deleters.

## Readers

API Readers are distinct in that no authorization is required to use these calls. This group has two subgroups to it: Singular and Collection.

1. **Singular**

  Singular readers are calls designed for the _complete_ information of a particular entity.

  * **/api/catalog.xml**
    * Method: GET
    * Required Parameters: ID
    * Optional Parameters: _NA_

    Will return an xml view on a singular catalog. Errors are returned in xml form including status and message; read message for information regarding nature of error.

    ID is an existing catalog title of a well formed string.
  * **/api/book.xml**
    * Method: GET
    * Required Parameters: ID
    * Optional Parameters: _NA_

    Will return an xml view on a singular book. Errors are the same as above.
    ID is an existing book id of a well formed 64 bit integer.
  * **/api/chapter.xml**
    * Method: GET
    * Required Parameters: ID
    * Optional Parameters: _NA_

    Will return an xml view on a singular chapter. Errors are the same as above.
    ID is an existing chapter id of a well formed 64 bit integer.
  * **/api/section.xml**
    * Method: GET
    * Required Parameters: ID
    * Optional Parameters: _NA_

    Will return an xml view on a singular section. Errors are the same as above.
    ID is an existing section id of a well formed 64 bit integer.
  * **/api/objective.html**
    * Method: GET
    * Required Parameters: ID
    * Optional Parameters: _NA_

    Will return an html snippet view on a singular objective. Errors are in the form of html snippets including information regarding the nature of the error. ID is an existing objective id of a well formed 64 bit integer.

1. **Collection**

  Singular readers are calls designed for the _general_ information of a particular set of entities.

  * /api/catalogs.json
    * Method: GET
    * Required Parameters: _NA_
    * Optional Parameters: _NA_

    Call will return a complete list of all currently available catalogs. No options exist to narrow the results.

    Error are of the form as http 503(Internal Server Error) errors. Check the header of the incoming request for more information regarding the error.
  * /api/books.json
    * Method: GET
    * Required Parameters: _NA_
    * Optional Parameters: Catalog

    Call will return a list of currently available books. Results may be limited by catalog books are listed under. Errors are handled same as above.
  * /api/chapters.json
    * Method: GET
    * Required Parameters: _NA_
    * Optional Parameters: BookID

    Call will return a list of currently available chapters. Results may be limited by id of parent book. Errors are handled same as above.
  * /api/sections.json
    * Method: GET
    * Required Parameters: _NA_
    * Optional Parameters: ChapterID

    Call will return a list of currently available sections. Results may be limited by id of parent chapter. Errors are handled same as above.
  * /api/objectives.json
    * Method: GET
    * Required Parameters: _NA_
    * Optional Parameters: SectionID

    Call will return a list of currently available objectives. Results may be limited by id of parent section. Errors are handled same as above.
  * /toc
    * Method: GET
    * Required Parameters: ID
    * Optional Parameters: _NA_

  Call will return a view of an entire book by ID. ID must be a well formed 64 bit integer of an existing book. Results are in well formed xml. Errors are handled as xml error with status and message; read message for more information regarding error.

## Writers

  API Writers are the first class of api that requires authentication. Please refer to the authentication portion of this wiki to better understand the nature of this requirement. These calls handle the creation and update of this projects entities.

These calls have a collective set of error codes described below:
```
Code:   Message
  0 :   Success, all actions completed.
400 :   Failure, required parameters missing; check reason for missing parameter.
418 :   Failure, authentication error; check login status or permission to verify ability to preform this action.
```

  * **/api/makeCatalog**
    * Method: POST
    * Required Parameters: CatalogName
    * Optional Parameters: Company, Version, Description

    Call for the creation(or update) of a catalog. If `CatalogName` already exists, will update said catalog with new information.
  * **/api/makeBook**
    * Method: POST
    * Required Parameters: {CatalogName, BookName} OR {ID}
    * Optional Parameters: Author, Version, Tags, Description

    Creation: Requires a valid catalog name and new book name. This call will make a new book and assign an id.
    
    Update: If given a valid ID, all additional parameters (including CatalogName and BookName) will update the existing book with this new information.
  * **/api/makeChapter**
    * Method: POST
    * Required Parameters: {BookID, ChapterName} OR {ID}
    * Optional Parameters: Version, Description

    Creation: Requires a valid book id and new chapter name. This call will make a new chapter and assign an id.
    
    Update: If given a valid ID, all additional parameters (including BookID and ChapterName) will update the existing chapter with this new information.
  * **/api/makeSection**
    * Method: POST
    * Required Parameters: {ChapterID, SectionName} OR {ID}
    * Optional Parameters: Version, Description

    Creation: Requires a valid chapter id and new section name. This call will make a new section and assign an id.
    
    Update: If given a valid ID, all additional parameters (including ChapterID and SectionName) will update the existing section with this new information.
  * **/api/makeObjective**
    * Method: POST
    * Required Parameters: {SectionID, ObjectiveName} OR {ID}
    * Optional Parameters: Version, Content, KeyTakeaways, Author

    Creation: Requires a valid section id and new objective name. This call will make a new objective and assign an id.
    
    Update: If given a valid ID, all additional parameters (including SectionID and ObjectiveName) will update the existing objective with this new information.

## Deleters