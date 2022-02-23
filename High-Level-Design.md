# Authentication Epic

## Register

![](https://github.com/gcivil-nyu-org/S2022-Team-4-repo/blob/develop/image/signup%20uml.jpeg)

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
