### How to log in
The login page is displayed by `Login.component.js`. The username and password inputs are used to gain authorization and access to the settings page. The login page can be reached manually by the `/login` route in the browser search bar or by clicking the `Log In` button on the homepage. 

### Authorization
The  authorization is completed in `Login.component.js` and on the `login` route of the server. Authorization is managed by `auth.js` which is updated by sending the username and password entered by the user to the `api/login` endpoint. The username and password are only sent to the endpoint if values have been entered in both the username and password inputs. Otherwise, an error message will be displayed to the user.

If the connection to the endpoint is not successful, an error will be thrown. If the connection to the endpoint is successful but the username and/or password are not correct, an error message will be displayed to the user.

### How to log out
Once the settings page is reached, the user is automatically logged out by updating `auth.js` after 15 minutes or when the user clicks on the `Log Out` button, whichever occurs first. After 15 minutes, clicking on a toggle button will not alter visibility but redirect the user to the login page.


