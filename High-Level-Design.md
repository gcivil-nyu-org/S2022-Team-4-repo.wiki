# Authentication Epic

## Register

![](https://github.com/gcivil-nyu-org/S2022-Team-4-repo/blob/develop/image/signup%20uml.jpeg)

The above UML sequence diagram depicts the flow of registration/signup. The user would be facilitated with two ways to register. For one, the user could simply add in all the details and send a request to the server. The server would then check with the db if the account already exists. If yes, the user would be prompted to enter a new email. If not, the user would be shown an acknowledgment and redirected to the Homepage.
Secondly, users could use a third-party registration method such as Google Account, Meta, etc. In which if the user account is already registered then the user will be logged in and redirected to the respective Homepage while if the account doesn't already exist then the user will be added to the database and acknowledged about the registration 

## Login

![](https://github.com/gcivil-nyu-org/S2022-Team-4-repo/blob/develop/image/login%20uml.png)

The Login UML Sequence Diagram shows how the flow of the login. The user is presented with two ways to log in. One is traditional login with credentials and the other is logging in with third-party accounts(such as Google, Facebook, etc). For the first method, the user is required to fill in the username and password. Then the server validates if the credentials are present in the database or not. If present the user is redirected to the homepage. If not an error message shows "No account registered" and redirects the user to the signup page. However if the user chooses to use third-party login, then the respective API is called to validate the user and if validated, the user is redirected to the homepage else error is displayed.
# Searching Epic

## Hardware Stores

![](https://github.com/gcivil-nyu-org/S2022-Team-4-repo/blob/develop/image/hardware%20uml.png)

User can search for nearby hardware stores by sending their location and the radius in which they want. Then the frontend would send the request to the backend which would fetch details from Google API. Then again from the list of stores , user can view the detailed infromation of one store by clicking on it which would return the Photos, Phone No and ratings

## Nearby People

![](https://github.com/gcivil-nyu-org/S2022-Team-4-repo/blob/develop/image/nearby%20uml.png)

In order to search the nearby people, we offer multiple parameters using which the user can play with to achieve the effective results. So, here we can see that the user is prompted the parameters to select. If the parameters aren't in the required format, then the system shall prompt for the error message and ask the user to enter in the appropriate parameters. Once the proper parameters are validated, the database is invoked by the server in the backend to query for the proper/effective results. Here we shall make use of the sql operations in order to provide the results to the user.

## Tasks

![](https://github.com/gcivil-nyu-org/S2022-Team-4-repo/blob/develop/image/task%20uml.png)

Users can search for tasks. They type in task names and select filters in the searching bar. Then the frontend would send requests to the backend. The backend would query data to our database. the data would send back to the front. Frontend calls Google Maps API to display tasks' location in the map, and list results.

# Delopyment Diagram

![](https://github.com/gcivil-nyu-org/S2022-Team-4-repo/blob/develop/image/delopyment%20diagram.jpeg)

The Client would access our application from the web browser. The website request would go to Heroku which hosts our application. Application requires cloud functions and database to satisfy functionalities. We also use Google API to show neaby hardware stores to our users.
