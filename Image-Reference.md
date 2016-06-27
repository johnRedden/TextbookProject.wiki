> [Wiki](Home) ▸ **Images**

Our site supports image upload and sourcing as part of the editor. 

This functionality is incorporated as a part of Google Cloud Storage. For development and deployment, please ensure that you have an installed and properly configured copy of GCS. Instructions to this are found at [GCS Install Instructions](GCS Install).

### **Requesting an Image**

  - The request of an image is very simple. You only need a valid image id given upon upload or found in the browser. After you have a key, make a request to `/image?id=<image id>`.
  
### **Browser**

  - The image browser is a page where you can see currently uploaded images and upload more images into storage. It can be found at `/image/browser`

  - If the browser is given an objective id in the query-string oid only images tied to that objective is loaded.

  - If the parameter CKEditorFuncNum in the query string has a value, the browser will attempt to alert a CKEditor of any selected images.

### **Uploading Images**

  Uploading images are a two step process. The first, an html form for selection of a file to upload. The second, a post call to the url `/api/create/image`

  Current Permission Requirement: **Writer**

  - HTML: `/image/uploader`

    This is the form given to the user to allow local file selection. Once a file is selected, the user must press the submit button to begin the post call.

  - API: `/api/create/image`
    ```
    Method: POST
    Required Parameters: oid
    Results: Redirect w/ status
    ```
    This call will take in a multipart-header and read the file inside. If the image is a valid type(set in Globals.go) it will be placed in cloudstore with a new name. This new name will have a prefix of oid. If there are no issues, a success notice will be given.

### **Deleting Images**

  Deletion of an image is achieved through an api post call.

  Current Permission Requirement: **Administrator**

  - /api/delete/image
    ```
    Method: POST
    Required Parameters: id
    Results: JSON
    Codes:
      0   : Success
      400 : Failure; Missing Parameter
      418 : Failure; Invalid Authorization
      500 : Failure; Internal Server Error
    ```

    This api call is almost identical to the other api-deleters. If given a valid image id, this call will delete the data.
    