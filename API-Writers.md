> [Wiki](Home) ▸ [API](API Reference) ▸ **Writers**

_These calls are limited to authorized users only, refer to [Authentication](Authentication Reference) to better understand the nature of this requirement._

Current Permission Requirement: **Writer**

These calls handle the creation and update of this projects entities.

These calls have a collective set of error codes described below:
```
Code:   Message
  0 :   Success, all actions completed.
400 :   Failure, Mandatory Parameters missing; check reason for missing parameter.
418 :   Failure, authentication error; check login status or permission to verify ability to perform this action.
500 :   Failure, Internal Services Error
```

Successful calls will additionaly have a key "object" this will include `Title` and `ID` of the newly created object. The response will be of this format:
```json
{
  "result": "success",
  "reason": "",
  "code": 0,
  "object": {
    "Title": "New/Updated Object Title",
    "ID": "New/Old Object ID"
  }
}
```

-------------------------------------------

  * **/api/create/catalog**
    ```
    Method: POST
    Mandatory Parameters: {CatalogName} OR {ID}
    Optional Parameters: Company, Version, Description
    Results: JSON
    ```

    This call is for the creation or update of a catalog.

    Update Mode: If parameter `ID` is given this call will get the stored version of a catalog and then update the information with any new information passed; including `CatalogName`.

    Creation Mode: If an `ID` is not passed, this call reqiures that `CatalogName` is passed for the creation of a new catalog. Any optional parameters are also set at this time.

  * **/api/create/book**
    ```
    Method: POST
    Mandatory Parameters: {CatalogID, BookName} OR {ID}
    Optional Parameters: Author, Version, Tags, Description
    Results: JSON
    ```

    Creation: Requires a valid catalog id and new book name. This call will make a new book and assign an id.
    
    Update: If given a valid ID, all additional parameters (including `CatalogID` and `BookName`) will update the existing book with this new information.

  * **/api/create/chapter**
    ```
    Method: POST
    Mandatory Parameters: {BookID, ChapterName} OR {ID}
    Optional Parameters: Version, Description, Order
    Results: JSON
    ```

    Creation: Requires a valid book id and new chapter name. This call will make a new chapter and assign an id.
    
    Update: If given a valid ID, all additional parameters (including `BookID` and `ChapterName`) will update the existing chapter with this new information.

  * **/api/create/section**
    ```
    Method: POST
    Mandatory Parameters: {ChapterID, SectionName} OR {ID}
    Optional Parameters: Version, Description, Order
    Results: JSON
    ```

    Creation: Requires a valid chapter id and new section name. This call will make a new section and assign an id.
    
    Update: If given a valid ID, all additional parameters (including `ChapterID` and `SectionName`) will update the existing section with this new information.
    
  * **/api/create/objective**
    ```
    Method: POST
    Mandatory Parameters: {SectionID, ObjectiveName} OR {ID}
    Optional Parameters: Version, Content, KeyTakeaways, Author, Order
    Results: JSON
    ```

    Creation: Requires a valid section id and new objective name. This call will make a new objective and assign an id.
    
    Update: If given a valid ID, all additional parameters (including `SectionID` and `ObjectiveName`) will update the existing objective with this new information.

  * **/api/create/exercise**
    ```
    Method: POST
    Mandatory Parameters: {ObjectiveID} OR {ID}
    Optional Parameters: Instruction, Question, Solution, Answer, Order
    Results: JSON
    ```

    Creation: Requires a valid objective id. This call will make a new exercise and assign an id.
    
    Update: If given a valid ID, all additional parameters will update the existing exercise with this new information.
