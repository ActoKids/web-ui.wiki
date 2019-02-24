# Post Event: Connect forms to corresponding API endpoints: Create>POST/events
## 1. Install JSON Server
## Get a full fake REST API for the test purpose
### install server--    npm install -g json-server
### create a json file with default value--   json-server --watch event.json
### start JSON server at localhost:3000
![](https://user-images.githubusercontent.com/34496812/53069674-a97db180-3491-11e9-970c-34879c63001b.png)
## 2. Run Add Event Project
### Then run the add event project on localhost:3001. And enter the event information in the text area
![](https://user-images.githubusercontent.com/34496812/53296841-0e564600-37c9-11e9-9fed-2a470be56750.png)
![](https://user-images.githubusercontent.com/34496812/53296846-1615ea80-37c9-11e9-9bad-ef81dbdbdfdc.png)
![](https://user-images.githubusercontent.com/34496812/53296849-1dd58f00-37c9-11e9-9a50-b67bfab41021.png)
Click the "submit" button, jump to the success page. The information data will be generated to JSON format.
![](https://user-images.githubusercontent.com/34496812/53296950-a56fcd80-37ca-11e9-981f-87fea8902ab4.png)
## 4. Refresh JSON Server
### Then back to the localhost:3000 (json server). All the information data has been updated to the server.
![](https://user-images.githubusercontent.com/34496812/53296852-229a4300-37c9-11e9-8872-d8c711a252eb.png)