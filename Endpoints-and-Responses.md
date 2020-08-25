### api/login

#### POST

##### Parameters
````
{
    username : <String>,
    password : <String>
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
    fieldString  : <String>    = 'on'|'off',
    objectString : 'object_id' = <String>
}
````
##### Call
`axios.post( 'api/settings', { fieldString : <String>, objectString : <String> } )`

##### Response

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