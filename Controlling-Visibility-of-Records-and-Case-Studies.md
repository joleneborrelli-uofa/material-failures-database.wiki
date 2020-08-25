### Controlling visibility
The visibility of the records and case studies associated with a given `object_id` are controlled through `Settings.component.js`. The settings page displays all objects in the database by name and offers the ability to toggle the record and case study modes for each.

### Reaching the settings page
The settings page can only be reached if the user is authorized through the login page. Once the user is logged in, authorization is granted until the user logs out or for 15 minutes, whichever occurs sooner. After 15 minutes, clicking on a toggle button will not alter visibility but redirect the user to the login page.

### Logging in and out
Logging in and out instructions can be found [here](https://github.com/joleneborrelli-uofa/material-failures-database/wiki/Logging-In-and-Out).