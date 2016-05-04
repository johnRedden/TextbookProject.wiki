> [Wiki](Home) ▸ [API](API Reference) ▸ **Writers**

_These calls are limited to authorized users only, refer to [Authentication](Authentication Reference) to better understand the nature of this requirement._

Current Permission Requirement: **Writer**

These calls handle the creation and update of this projects entities.

These calls have a collective set of error codes described below:
```
Code:   Message
  0 :   Success, all actions completed.
400 :   Failure, required parameters missing; check reason for missing parameter.
418 :   Failure, authentication error; check login status or permission to verify ability to perform this action.
```

  * **/api/makeCatalog**
    ```
    Method: POST
    Required Parameters: CatalogName
    Optional Parameters: Company, Version, Description
    Results: JSON
    ```

    Call for the creation(or update) of a catalog. If `CatalogName` already exists, will update said catalog with new information.
  * **/api/makeBook**
    ```
    Method: POST
    Required Parameters: {CatalogName, BookName} OR {ID}
    Optional Parameters: Author, Version, Tags, Description
    Results: JSON
    ```

    Creation: Requires a valid catalog name and new book name. This call will make a new book and assign an id.
    
    Update: If given a valid ID, all additional parameters (including `CatalogName` and `BookName`) will update the existing book with this new information.
  * **/api/makeChapter**
    ```
    Method: POST
    Required Parameters: {BookID, ChapterName} OR {ID}
    Optional Parameters: Version, Description
    Results: JSON
    ```

    Creation: Requires a valid book id and new chapter name. This call will make a new chapter and assign an id.
    
    Update: If given a valid ID, all additional parameters (including `BookID` and `ChapterName`) will update the existing chapter with this new information.
  * **/api/makeSection**
    ```
    Method: POST
    Required Parameters: {ChapterID, SectionName} OR {ID}
    Optional Parameters: Version, Description
    Results: JSON
    ```

    Creation: Requires a valid chapter id and new section name. This call will make a new section and assign an id.
    
    Update: If given a valid ID, all additional parameters (including `ChapterID` and `SectionName`) will update the existing section with this new information.
  * **/api/makeObjective**
    ```
    Method: POST
    Required Parameters: {SectionID, ObjectiveName} OR {ID}
    Optional Parameters: Version, Content, KeyTakeaways, Author
    Results: JSON
    ```

    Creation: Requires a valid section id and new objective name. This call will make a new objective and assign an id.
    
    Update: If given a valid ID, all additional parameters (including `SectionID` and `ObjectiveName`) will update the existing objective with this new information.

