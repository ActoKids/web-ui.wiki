#  Add Event Page
Add Event Page allow user to create a new event. User need to fill in the event information such as event name,date... on this page. After hitting the Continue button, it will jump to the confirm page, which shows all the information entered by user from previous page. User can check the information on confirm page, if everything is correct,then hit "Confirm & continue" button, it will jump to the success page,which means create event successfully or if the information is not correct, user can hit the "back" button, back to the previous page do more change.
# Components

* AddEventForm.js
  * EvenForm.js
  * ReviewPage.js
  * Success.js

## AddEventForm.js
AddEventForm.js is like a controler, it initialized the empty fields of event, and contain three functions -- nextStep(), prevStep() and handleChange(). The handleChange function will handle the fields change after user's input. The nextStep and prevStep function allow user to go to next or previous page by hitting "continue" or "back" button.
##EventForm.js
EventForm.js is the first screen, which allow user to enter the information of event.

![](https://user-images.githubusercontent.com/34496812/52317921-0304bd00-2977-11e9-9e82-d120068a572b.png)
## ReviewPage.js
ReviewPage.js allow user to check the information from previous page before post.
![](https://user-images.githubusercontent.com/34496812/52317946-19ab1400-2977-11e9-8e31-d337c9aacdb2.png)
![](https://user-images.githubusercontent.com/34496812/52317950-1e6fc800-2977-11e9-9cf6-db3911345f7f.png)
## Success.js
Success.js shows the message after create event successfully.
![](https://user-images.githubusercontent.com/34496812/52317956-229be580-2977-11e9-9e0b-095495e87fb8.png)


