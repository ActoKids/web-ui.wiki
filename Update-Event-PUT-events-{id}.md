
> **> ## we gonna install JSON Server**
> **> ## Getting started**
> **> ## Install JSON Server**
> **> ## npm install -g json-server**
> **> ## Create a db.json file with some data**
> *******



`{`
  `"values": {`
            `"id": "1",`
            `"user_name": "phu dinh",`
            `"title": "Sport",`
            `"activity_type": "Sport",		`
            `"description": "hello",`
            `"org_name": "zphu",`
            `"location_name": "seattle",`
            `"location_address": "6473 holly",`
            `"contact_name": "phu dinh",`
            `"contact_phone": "394-343-3943",`
            `"contact_email": "dinhxuan_4393@yahoo.com",`
            `"start_date_time": "",`
            `"end_date_time": "",`
            `"frequency": "",`
            `"cost": "",`
            `"picture_url": "",`
            `"min_age": "",`
            `"max_age": "", `
            `"disability_types": "",`
            `"approver": ""`
           
           `}`
          `}`
Start JSON Server

# Json-server --watch db.json

1. JSON objects are surrounded by curly braces {}.
1. JSON objects are written in key/value pairs.
1. Keys must be strings, and values must be a valid JSON data type (string, number, object, array, boolean or null).
1. Keys and values are separated by a colon.
1. Each key/value pair is separated by a comma

1. so updateevent.js when writing method: PUT  when I click the submit button then it sends  to json server 

![665](https://user-images.githubusercontent.com/38090459/53395400-b1889600-3956-11e9-849c-301f60c31bf7.JPG)

Now if you go to http://localhost:3000/values/, you'll get:
{
  "values": {
            "id": "1",
            "user_name": "phu dinh",
            "title": "Sport",
            "activity_type": "Sport",		
            "description": "hello",
            "org_name": "zphu",
            "location_name": "seattle",
            "location_address": "6473 holly",
            "contact_name": "phu dinh",
            "contact_phone": "394-343-3943",
            "contact_email": "dinhxuan_4393@yahoo.com",
            "start_date_time": "",
            "end_date_time": "",
            "frequency": "",
            "cost": "",
            "picture_url": "",
            "min_age": "",
            "max_age": "", 
            "disability_types": "",
            "approver": ""
           
           }
          }
This is a db.json file that it automatically created when I install and start json server:
![1](https://user-images.githubusercontent.com/38090459/53394569-8f8e1400-3954-11e9-8726-3378dfd06748.JPG)
when i start type into field of the form like Washington 
![](https://user-images.githubusercontent.com/38090459/53325971-4f1d9000-3899-11e9-807f-c46810e4255a.JPG)
When you type this link to the browser then it shows my JSON data  have been change to from Seattle to Washington 👍 
![](https://user-images.githubusercontent.com/38090459/53326064-855b0f80-3899-11e9-9251-fe7dac6de0be.JPG)