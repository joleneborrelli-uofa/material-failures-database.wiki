### Controlling visibility
The visibility of the records and case studies associated with a given object id are controlled through `Settings.component.js`. The settings page displays all objects in the database by name and offers the ability to toggle the record and case study modes for each.

### Reaching the settings page
The settings page can only be reached if the user is authorized. Authorization is handled by `auth.js` which is updated by logging in on the login page displayed by `Login.component.js`. The login page can be reached manually by the `/login` route in the browser search bar or by clicking the `Log In` button on the homepage. 

### Logging in
Log in instructions can be found [here](