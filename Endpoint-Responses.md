### api/login

#### _POST_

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

***

### api/settings

#### _GET_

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
            object_id : <Integer>,
            case_study: <String>,
            record    : <String>,
            path      : <String>,
            name      : <String>
        },
        ....
    ]
}
````

#### _POST_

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


***

### api/display

#### _GET_

##### Parameters
None

##### Call
`axios.get( '/api/display' )`

* If error in response:
````             
{ 
    data : 
    {
        message: Error in display table response: <Error> 
    }
}
```` 
* If no error in response:
````
{
    data : 
    [ 
        {
            object_id : <Integer>,
            case_study: <String>,
            record    : <String>,
            path      : <String>
        },
        ....
    ]
}
````

***

### api/record

#### _GET_

##### Parameters
````
{ 
    params: 
    { 
        id : /[0-9]+/
    } 
} 
````
##### Call
`axios.get( 'api/record', { params : { id : <String> } } )`

##### Response
* If error in response:
````             
{ 
    data : 
    {
        message: Error in record tables response: <Error> 
    }
}
```` 
* If no error in response: (Empty objects and arrays, and keys without values will be removed from the response)
````
{
    data : 
    [ 
        {
            object : 
            {
                object_id : <Integer>,
                name      : <String>,

                (field name) : 
                [
                    <String>,
                    ...
                ],

                (field name) : 
                {
                    (field name) : <String>,
                    ...
                },
                ....
            }, 
            material    : 
            {
                (field name) : 
                [
                    <String>,
                    ...
                ],

                (field name) : 
                {
                    (field name) : <String>,
                    ...
                },
                ....
            }, 
            processing : 
            {
                (field name) : 
                [
                    <String>,
                    ...
                ],

                (field name) : 
                {
                    (field name) : <String>,
                    ...
                },
                ....
            },  
            environment : 
            {
                (field name) : 
                [
                    <String>,
                    ...
                ],

                (field name) : 
                {
                    (field name) : <String>,
                    ...
                },
                ....
            },  
            use : 
            {
                (field name) : 
                [
                    <String>,
                    ...
                ],

                (field name) : 
                {
                    (field name) : <String>,
                    ...
                },
                ....
            }, 
            reference : 
            [
                <String>,
                ...
            ],
            manifest  : 
            [
                {
                    (field name) : <String>,
                    ...
                },
                ...
            ],
            conclusion :
            [
                {
                    (field name) : <String>,
                    ...
                }
            ],
            fault_tree : 
            [
                <String>
            ]
        }
    ]
}
````

***

### api/study

#### _GET_

##### Parameters
````
{ 
    params: 
    { 
        id            : /[0-9]+/,
        visibleTables : [ /.*/, ...]
    } 
} 
````
##### Call
`axios.get( 'api/study', { params : { id : <String>, visibleTables : <Array of Strings> } } )`

##### Response
* If error in response:
````             
{ 
    data : 
    {
        message: Error in case study tables response: <Error> 
    }
}
```` 
* If no error in response: (Empty objects and arrays, and keys without values will be removed from the response)
````
{
    data : 
    [ 
        {
            object : 
            {
                object_id : <Integer>,
                name      : <String>,

                (field name) : 
                [
                    <String>,
                    ...
                ],

                (field name) : 
                {
                    (field name) : <String>,
                    ...
                },
                ....
            }, 
            material    : 
            {
                (field name) : 
                [
                    <String>,
                    ...
                ],

                (field name) : 
                {
                    (field name) : <String>,
                    ...
                },
                ....
            }, 
            processing : 
            {
                (field name) : 
                [
                    <String>,
                    ...
                ],

                (field name) : 
                {
                    (field name) : <String>,
                    ...
                },
                ....
            },  
            environment : 
            {
                (field name) : 
                [
                    <String>,
                    ...
                ],

                (field name) : 
                {
                    (field name) : <String>,
                    ...
                },
                ....
            },  
            use : 
            {
                (field name) : 
                [
                    <String>,
                    ...
                ],

                (field name) : 
                {
                    (field name) : <String>,
                    ...
                },
                ....
            }, 
            manifest  : 
            [
                {
                    (field name) : <String>,
                    ...
                },
                ...
            ]
        }
    ]
}
````

***

### api/visibility/prompt

#### _GET_

##### Parameters
````
{ 
    params: 
    { 
        id : /[0-9]+/
    } 
} 
````
##### Call
`axios.get( '/api/visibility/prompt', { params : { id : <String> } } )`

##### Response
* If error in response:
````             
{ 
    data : 
    {
        message: Error in prompt visibility table response: <Error> 
    }
}
```` 
* If no error in response: 
````
{
    data : 
    [ 
        {
            object : 
            {
                (field name) : ['on'|'off'],
                ....
            }, 
            material : 
            {
                (field name) : ['on'|'off'],
                ....
            }, 
            processing : 
            {
                (field name) : ['on'|'off'],
                ....
            }, 
            environment : 
            {
                (field name) : ['on'|'off'],
                ....
            },  
            use : 
            {
                (field name) : ['on'|'off'],
                ....
            }
        }
    ]
}
````

***

### api/visibility/field

#### _GET_

##### Parameters
````
{ 
    params: 
    { 
        id : /[0-9]+/
    } 
} 
````
##### Call
`axios.get( '/api/visibility/field', { params : { id : <String> } } )`

##### Response
* If error in response:
````             
{ 
    data : 
    {
        message: Error in field visibility table response: <Error> 
    }
}
```` 
* If no error in response: 
````
{
    data : 
    [ 
        <String>,
        ...  
    ]
}
````