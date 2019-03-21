# Form Fix
In this sprint, I separate the form into three sections: Event Information, Organization Information and Address&Time information, in order to make it more clear to users. In the CreateForm.js (event information), I made all the radio buttons vertical. Added two more options to the disability type. Add a function to the code that fixed the problem that allowed user to remove the type from array when they unselect it, the pervious code will keep adding types to array only.
----------------------------------------------
Here is how the form works:
1. UserForm.js is the controller that defined all the state and the function that control the form page to jump to the next page and back to the previous page.
2.CreateEvent.js is the page that allow user input the information of event. 
3.OrgInfo.js is the page that allow user to enter all the information for the host organization
4.AddressTime.js is the page that allow user to input event address and time information
5.ReviewPage.js is the page that allow user to check the information that entered by user in the previous pages.
6.Success.js is the page that show the message that user successfully create the event
----------------------------------------------
![](https://user-images.githubusercontent.com/34496812/54714277-ca2b3c80-4b0d-11e9-94c2-af50b8405021.png)
![](https://user-images.githubusercontent.com/34496812/54714280-cb5c6980-4b0d-11e9-9324-aa7e394f2d1c.png)
The Event Information form, it contain all the information about the event. Such as Title, cost, disability type...
![](https://user-images.githubusercontent.com/34496812/54714283-cc8d9680-4b0d-11e9-8acb-4e67d6ef20ba.png)
The next Page is the Organization Information form, it contain all the information about the organization, and the contact information.
![](https://user-images.githubusercontent.com/34496812/54728027-771aaf00-4b38-11e9-8db2-a584e74db1a1.png)
Some new code added to this page. In the continue function, i added some code to handle checkbox of disability type from previous page. Allow user to remove the type from array when they unselect.
![](https://user-images.githubusercontent.com/34496812/54714290-cdbec380-4b0d-11e9-9ff4-9d4dc9e246a5.png)
The next page is the Address& Time Form, it contains the address and time information of the event.
