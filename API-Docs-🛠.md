## Template

description

`GET` `/api/` 

**Controller**: name \
**Authorization**: General User

### Input
`Content-Type:` `application/json` \
`Authorization:` `Bearer eyJ0eXAiO...`
```
{

}
```

### Response
`Content-Type:` `application/json`
```
{

}
```
### Error Response
#### description
```
{

}
```
-----
## Login

A user can login

`POST` `/api/login` 

**Controller**: name

### Input
`Content-Type:` `application/json`
```
{
  "email": "name@place.com",
  "password": "tencharacterpassword"
}
```

### Response
`Content-Type:` `application/json`
```
{
"user": {
    "id": 12,
    "name": "Docs",
    "email": "docs@deep.ditch",
    "role": "user",
    "created_at": {
      "date": "2018-10-20 17:50:37.000000",
      "timezone_type": 3,
      "timezone": "UTC"
    },
    "updated_at": {
      "date": "2018-10-20 17:50:37.000000",
      "timezone_type": 3,
      "timezone": "UTC"
    },
    "organization": {
      "id": 1,
      "name": "Organization Name",
      "address": "123 Woodward Ave",
      "city": "Detroit",
      "state": "Michigan",
      "zip": 48202,
      "created_at": null,
      "updated_at": null
    }
  },
  "access_token": "eyJ0eX..."
}
```
### Error Response
#### Incorrect credentials
```
{
 "error": "Invalid email or password!"
}
```
-----
## Register 

Register a user to use the application

`POST` `/api/register` 


### Input
`Content-Type:` `application/json`
```
{
  "name": "userName",
  "email": "email",
  "password": "password",
  "organization": "organizationName"
}
```

### Response
`Content-Type:` `application/json`
```
{
  "user": {
    "id": 12,
    "name": "Docs",
    "email": "docs@deep.ditch",
    "role": "user",
    "created_at": {
      "date": "2018-10-20 17:50:37.000000",
      "timezone_type": 3,
      "timezone": "UTC"
    },
    "updated_at": {
      "date": "2018-10-20 17:50:37.000000",
      "timezone_type": 3,
      "timezone": "UTC"
    },
    "organization": {
      "id": 1,
      "name": "Default Organization",
      "address": "123 Woodward Ave",
      "city": "Detroit",
      "state": "Michigan",
      "zip": 48202,
      "created_at": null,
      "updated_at": null
    }
  }
}
```
### Error Response
#### Email has already been registered
```
{
  "message": "The given data was invalid.",
  "errors": {
    "email": [
      "The email has already been taken."
    ]
  }
}
```
#### Email is invalid
```
{
  "message": "The given data was invalid.",
  "errors": {
    "email": [
      "You must provide a valid email address."
    ]
  }
}
```
#### Password is of insufficient length
```
{
  "message": "The given data was invalid.",
  "errors": {
    "password": [
      "The password must be at least 10 characters."
    ]
  }
}
```
-----
## Logout

Invalidate the JWT for the current user

`GET` `/api/logout` 

**Controller**: name \
**Authorization**: General User

### Input
`Content-Type:` `application/json` \
`Authorization:` `Bearer eyJ0eXAiO...`

### Response
`Content-Type:` `application/json`
```
{
  "message": "Successfully logged out"
}
```
### Error Response
#### description
```
{
  "error": "Unauthenticated."
}
```
-----
