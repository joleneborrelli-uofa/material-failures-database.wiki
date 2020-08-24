### Introduction
The React router provides a way to navigate pages in the application while maintaining navigation history. The entry point of the router is contained in `client/src/index.js`.

### Router paths
The following router paths are described in `Router.component.js`:

#### /


The base url navigates to `Home.component.js`. 
When `Home.component.js` is loaded, the `/api/display` endpoint is called and the objects contained in the database are displayed. Links to the record and case study pages are displayed depending on whether the `record` and `case-study` fields are set to `on` in the database's `display` table. The links generated have their paths set to one of `/case-study/(object_id)` or `/record/(object_id)`. 

####  /:selector/:id

The selector is one of `record` or `case-study`. The id is the `object_id`. The `/:selector/:id` path navigates to `Selector.component.js` which loads `RecordApi.component.js` or `CaseStudyApi.component.js` depending on which selector was clicked.

####  /settings


The `/settings` path navigates to `Settings.component.js`. As it is a protected route, the user must be authorized to access it. To learn more about authorization, see [Authorization](https://github.com/joleneborrelli-uofa/material-failures-database/wiki/Logging-In-and-Out#authorization) .

#### /login

The `/login` path navigates to `Login.component.js`. To learn more about logging in, see [How to Login](https://github.com/joleneborrelli-uofa/material-failures-database/wiki/Logging-In-and-Out#how-to-log-in).

