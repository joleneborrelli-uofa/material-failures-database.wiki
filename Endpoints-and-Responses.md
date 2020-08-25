### api/login

#### POST

##### Parameters
````
{
    username : /.*/,
    password : /.*/
}
````

##### Call
`axios.post( 'api/login', { username : <String>, password : <String> } )`

##### Response
* If error in response:
````             
{ 
    data : 
    {
        message: Error in login response: <Error> 
    }
}
```` 

* If incorrect password
````             
{ 
    data : 
    {
        message: 'Incorrect password' 
    }
}
```` 

* If incorrect username and/or password
````             
{ 
    data : 
    {
        message: 'Incorrect username or password' 
    }
}
```` 

* If correct username and password
````             
{ 
    data : 
    {
        redirectUrl: '/settings'
    }
}
```` 

### api/settings

#### GET

##### Parameters
None

##### Call
`axios.get( '/api/settings' )`

##### Response
* If error in response:
````             
{ 
    data : 
    {
        message: Error in settings response: <Error> 
    }
}
```` 
* If no error in response:
````
{
    data : 
    [ 
        {
            object_id : <Integer>
            case_study: <String>,
            record    : <String>,
            path      : <String>
        },
        {
            ....
        }
    ]
}
````

#### POST

##### Parameters
````
{
    fieldString  : /['record'|'case_study'] = ['on'|'off']/,
    objectString : /'object_id' = [0-9]+/
}
````
##### Call
`axios.post( 'api/settings', { fieldString : <String>, objectString : <String> } )`

##### Response
* If error in response:
````             
{ 
    data : 
    {
        message: Error in toggle response: <Error> 
    }
}
```` 
* If no error in response:
None
### api/display

#### GET

### api/record

#### GET

### api/study

#### GET

### api/visibility/prompt

#### GET

### api/visibility/field

#### GET