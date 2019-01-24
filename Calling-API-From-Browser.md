
Welcome to the WebUI Wiki page!

## Calling API in Browser
In order to call the API in a browser, a JavaScript script is used within an HTML file. The script is currently embedded into the HTML, but as we progress, all scripts will be in a JS folder. Below is the script used:

    <script>
        const ENDPOINT = 'https://f8m8j1183j.execute-api.us-east-1.amazonaws.com/prod/ad440TestFunction';
        let message;
        function myFunction() {
            fetch(ENDPOINT)
                .then(res => res.json())
                .then(myJson => {
                    console.log(myJson);
                    message = myJson.messageToErik;
                    date = myJson.todaysDate;
                    document.getElementById("demo").innerHTML = message;
                    document.getElementById("date").innerHTML = date;
                })
                .catch(err => console.log(err));
        }
    </script>

The ENDPOINT is the Lambda function created by Jon. The body of the HTML contains a button which invokes the myFunction() script. When invoked this calls the API and provides the data for the message and date which appears in a browser. 'messageToErik' and 'todaysDate' are ID's defined in the API.