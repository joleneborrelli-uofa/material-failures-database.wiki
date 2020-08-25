### How to log in
The login page is displayed by `Login.component.js`. The username and password inputs are used to gain authorization and access to the settings page. The login page can be reached manually by the `/login` route in the browser search bar or by clicking the `Log In` button on the homepage. 

### Authorization
The  authorization is completed in `Login.component.js` and on the `login` route of the server. Authorization is managed by `auth.js` which is updated by sending the username and password entered by the user to the `api/login` endpoint. The username and password are only sent to the endpoint if values have been entered in both the username and password inputs. Otherwise, an error message will be displayed to the user.

If the connection to the endpoint is not successful, an error will be thrown. If the connection to the endpoint is successful but the username and/or password are not correct, an error message will be displayed to the user.

### How to log out

Once the user is logged in, authorization is granted until the user logs out by clicking on the `Log Out` button on the settings page or after 15 minutes have elapsed, whichever occurs sooner. After 15 minutes, clicking on a toggle button will not alter visibility but redirect the user to the login page. The user's authorization status is updated in `auth.js` by a timeout callback set when the user logged in. 
