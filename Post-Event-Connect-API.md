# How the pages work:
## UserForm.js
### UserForm.js is like a controler, it creates the state of the form and five methods. nextStep() and prevStep() allow user to go to the next page and go back to the previous page. handleChange() will assign the new value that entered by user to the states. handleData() will add the second and miliseconds to the materialize data format in order to match with the datatime format in AWS. handleArray() will add user's checkbox selection to the disability_type array. 
## CreateEvent.js
### CreateEvent.js is the main page of the form, that allow user to input event information. after user input information to the form, handleChange(), handleDate() and handleArray() will be called to change the value of the states. User can click submit button go to the next page.
![](https://user-images.githubusercontent.com/34496812/53919910-473fb780-4020-11e9-8be6-8bf286134760.png)
![](https://user-images.githubusercontent.com/34496812/53919913-4ad33e80-4020-11e9-806c-0d9d2f85c840.png)
## ReviewPage.js
### ReviewPage.js is the page that allow user to review the information entered by themselves in the CreateEvent.js form. Once they confirm information all correct, the can click the Continue button in the bottom of the page. The fetch function will be called to send user's input to the API endpoint. 
![](https://user-images.githubusercontent.com/34496812/53919927-50308900-4020-11e9-879e-8a17dc9d1007.png)
![](https://user-images.githubusercontent.com/34496812/53919933-53c41000-4020-11e9-9996-2876ef07a5e7.png)
![](https://user-images.githubusercontent.com/34496812/53919935-54f53d00-4020-11e9-9919-6177809dfe99.png)
## Success.js
### Success.js is the page show the message that user successfully upload the event. You can open the console of the browser to check the status, if API successfully get data, you will see the event_id in the console.
![](https://user-images.githubusercontent.com/34496812/53919938-56bf0080-4020-11e9-9ff1-e2c944201178.png)
![](https://user-images.githubusercontent.com/34496812/53919942-57f02d80-4020-11e9-97b3-1bb1503b0cb1.png)