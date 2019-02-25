# Post Event: Connect forms to corresponding API endpoints: Create>POST/events
In order to test the code for post event. We will connect it with the local json server endpoint and test it. 
## Since the test is on localhost, you can download the code from dev branch https://github.com/ActoKids/web-ui, then follow the following steps below to test it on your localhost.
### The main part of this task is the fetch below. It need a endpoint -- we will use localhost:3000/values, because we use the json server on local
### The method is "POST" because this task is post event.
### The next important part is we need to use JSON.stringify() method to generate the data into json format, and the "Content-type" will be "application/json", because we post the data in json. If update success, it will show the response in json format
---------------------------------
Here is the fetch code.
---------------------------------
fetch("http://localhost:3000/values", {
      method: "POST", // or 'PUT'

      body: JSON.stringify(data), // data can be `string` or {object}!
      headers: {
        "Content-Type": "application/json"
      }
    })
      .then(res => res.json())
      .then(response => console.log("Success:", JSON.stringify(response)))
      .catch(error => console.error("Error:", error));
---------------------------------

# Testing:
## 1. Setup the project
Download the dev branch to your local at https://github.com/ActoKids/web-ui. 
CD the project, run npm install in terminal or powershell.
## 2. Install & Run Json server
https://dzone.com/articles/zero-code-rest-with-json-server helpful website.
![](https://user-images.githubusercontent.com/34496812/53368721-59be4080-38fe-11e9-8825-6b9ee52ebbc8.png)
CD the project, run 'npm install -g json-server' to install the json server to local.
![](https://user-images.githubusercontent.com/34496812/53368730-5d51c780-38fe-11e9-82bc-1f7b4f7f6cbc.png)
The folder called 'json-server' will be created after install the json server.
![](https://user-images.githubusercontent.com/34496812/53368742-62167b80-38fe-11e9-8d74-d526b2392ebe.png)
Then create a json file with default value in the json-server folder.
![](https://user-images.githubusercontent.com/34496812/53368754-69d62000-38fe-11e9-8088-844d8e4fefd6.png)
![](https://user-images.githubusercontent.com/34496812/53368758-6cd11080-38fe-11e9-8f6d-060cd6a73074.png)
Then run 'json-server --watch event.json' to start the server at localhost:3000, 
![](https://user-images.githubusercontent.com/34496812/53368765-70649780-38fe-11e9-9904-4dc7515a12dd.png)
You can see the json file data at localhost:3000/values.
## 3. Start project and update the data
![](https://user-images.githubusercontent.com/34496812/53369139-62fbdd00-38ff-11e9-8499-1f90f84c746a.png)
![](https://user-images.githubusercontent.com/34496812/53369144-65f6cd80-38ff-11e9-87ac-715e637fbae3.png)
![](https://user-images.githubusercontent.com/34496812/53369146-67c09100-38ff-11e9-9d3e-00946a2df086.png)
Then run the project on localhost:3001 , by running --- 'npm start'
 You will see the dashboard page once it runs. 
Click create event button, Enter the information of event, click submit to update
## 4.Check data on server
![](https://user-images.githubusercontent.com/34496812/53369327-cf76dc00-38ff-11e9-89b2-626944933207.png)
Then go back to the localhost:3000/values, refresh it, you will see the data has been updated
## Conclusion:
### So the test runs good on local json server
Pull request ---https://github.com/ActoKids/web-ui/pull/20

