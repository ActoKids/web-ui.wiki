Dashboard for SuperAdmin and Organization

The dashboard that will be displayed will be slightly different depending on the credentials of who has logged in to the application.

The dashboard was built with create-react-application. Using react the app is able to reuse multiple components. The code is destructured making the organization of files clean. The virtual DOM improves the performance of the app by algorithmically determining which changes to be applied to the real DOM.

The dashboard now has clickable links to the event details page. This page is meant to expand on the information about the event, and will have functionality to edit, delete, approve, or deny an event as well.

The app works by using BrowserRouter, Switch, and Route from react-router-dom. The BrowserRouter houses the components that are routed through App.js and the Switch organizes links to other components. The primary component is Dashboard.js, this is a stateful component. This means that it takes in the state, which is kept in a redux store inside of eventReducer.js. The nav bar is a stateless component, it is purely a UI feature, which has it's links populated from SignedInLinks.js and SignedOutLinks.js, which are also stateless. The dashboard is populated with two stateless components, which is meant to destructure the code. EventSummary.js creates the cards which are scrolled through on the dashboard, and EventList.js creates a list of EventSummary UI objects.

When a user clicks on an event in the dashboard, the Link ability of react-router-dom brings the user to getDetails.js. This stateful component currently calls an API which can be found [here](https://my.api.mockaroo.com/events.json?key=ab42ca00). This API was created using mokaroo.com data with a 'fake' API. The JSON data is fetched and used to set the state to the specific event that was clicked on.

The Dashboard page and all of its children components now exists within an AWS S3 bucket and can be viewed at [2edusite.com](2edusite.com), or at [www.2edusite.com](www.2edusite.com)