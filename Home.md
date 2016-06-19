> **Home**

**TextbookProject** is an Google Appengine project designed to create, store, edit, and read everything with regards to a college level textbook.

*© 2016 [eduNetSystems.com](http://www.edunetsystems.com/)*

## **Resources**

- [EduNetSystems.com](http://www.edunetsystems.com)
- [Product Website]()
- [Installing Google Appengine and Cloud Storage](GCS Install)

## **Dependencies**

- [Julien Schmidt's httprouter](https://github.com/julienschmidt/httprouter)
- [Google's Appengine](https://cloud.google.com/appengine/)
- [Google's Cloud Storage](https://cloud.google.com/storage/)
- [Golang Package: Retrievable](https://github.com/Esseh/retrievable)

## **Installation**

- Installation is handled simply with git terminal commands: 
```
git clone https://github.com/johnRedden/TextbookProject.git
```

## **Deployment**

- To deploy, change `app.yaml` and `Globals.go` to your project id and GCS Bucket id respectively then run the command:
```
goapp deploy
```
