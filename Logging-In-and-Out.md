### How to log in
The login page is displayed by `Login.component.js`. The username and password inputs are used to gain authorization and access to the settings page. The login page can be reached manually by the `/login` route in the browser search bar or by clicking the `Log In` button on the homepage. 

### Authorization
Authorization is completed client-side in `Login.component.js` and server-side at the `api/login` endpoint. The username and password are sent to the endpoint if values have been entered in both the username and password inputs. Once the correct username and password are verified server-side, `auth.js` is updated by `Login.component.js` and the user is redirected to the settings page. 

If the connection to the endpoint is not successful, an error will be thrown. If the connection to the endpoint is successful but the username and/or password are not correct or an input is left blank, an error message will be displayed to the user.

### How to log out

Once the user is logged in, authorization is granted until the user logs out by clicking the `Log Out` button on the settings page or after 15 minutes have elapsed, whichever occurs sooner. After 15 minutes, clicking on a toggle button will not alter visibility but redirect the user to the login page. The user's authorization status is updated in `auth.js` by a timeout callback set when the user logged in. 
