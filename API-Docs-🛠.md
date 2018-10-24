# Introduction

This documentation is for outlining the API endpoints that may be called on an active deep.ditch web application instance.

## Notes

### JSON Input
The application expects JSON input and thus the following header must be set:

```
  -H 'Accept: application/json'
```

### Authorization header
For protected routes, you must specify your API Token (a JWT which can be generated from within the deep.ditch web application) in the header of your request:

```
  -H 'Authorization: Bearer eyJ0eX(...).eyJpc3M(...).9ZVcDHGyF(...)' 
```

## Table of Contents
### Authorization
  - [Login](#login)
  - [Register](#register)
  - [Logout](#logout)
  - [Get Current User](#get-current-user)
### User Management
  - [Get Current Users](#get-current-users)
  - [Get Pending Invitations](#get-pending-invitations)
  - [Invite a User](#invite-a-user)
  - [Revoke Invitation](#revoke-invitation)
  - [Remove a User](#remove-a-user)
### Road Damage
  - [Get List of Road Damages](#get-list-of-road-damages)
  - [Get Verified Damage Images](#get-verified-damage-images)
  - [Get A Road Damage](#get-a-road-damage)
  - [Report a Road Damage](#report-a-road-damage)
  - [Verify a Road Damage Report](#verify-a-road-damage-report)
  - [Set Status on a Road Damage Report](#set-status-on-a-road-damage-report)
### API Keys
  - [Generate an API Token](#generate-an-api-token)
  - [Expire an API Token](#expire-an-api-token)
### Machine Learning Models
  - [Upload a Machine Learning Model](#upload-a-machine-learning-model)
  - [Get Latest Machine Learning Model](#get-latest-machine-learning-model)

-----
# Authorization

### Login
- **Description:** A user can login 
- **Verb:** `POST` 
- **Endpoint:** `/api/login`
- **Controller**: `AuthController`

**Request Header:**

`Content-Type: application/json`

**Request Input:**

```
{
  "email": "name@place.com",
  "password": "tencharacterpassword"
}
```
**Response:**

```
Content-Type: application/json
status: 200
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
**Error Response(s):** 

- Incorrect credentials
```
{
 "error": "Invalid email or password!"
}
```

-----

### Register
- **Description:** Register a user to use the application 
- **Verb:** `POST` 
- **Endpoint:** `/api/register` 
- **Controller**: `AuthController`

**Request Header:**

`Content-Type: application/json`

**Request Input:**

```
{
  "name": "userName",
  "email": "email",
  "password": "password",
  "organization": "organizationName"
}
```

**Request Response:**

```
Content-Type: application/json \
status: 200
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

**Error Response(s):**

- Email has already been registered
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
- Email is invalid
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
- Password is of insufficient length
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
`Content-Type:` `application/json` \
`status:` `201`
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
## Get Current User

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
`Content-Type:` `application/json` \
`status:` `201`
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
## Get Users in Organization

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
`Content-Type:` `application/json` \
`status:` `201`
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
## Invite a User to Organization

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
`Content-Type:` `application/json` \
`status:` `201`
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
## Get Pending User Invitations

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
`Content-Type:` `application/json` \
`status:` `201`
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
## Revoke a User Invitation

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
`Content-Type:` `application/json` \
`status:` `201`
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
## Remove a User From and Organization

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
`Content-Type:` `application/json` \
`status:` `201`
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
## Get List of Road Damage Instances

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
`Content-Type:` `application/json` \
`status:` `201`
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
## Get Verified Damage Images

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
`Content-Type:` `application/json` \
`status:` `201`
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
## Get a Specific Road Damage Instance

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
`Content-Type:` `application/json` \
`status:` `201`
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
## Report Road Damage

The mobile application uploads damage reports

`POST` `/api/road-damage/new` 

**Controller**: name \
**Authorization**: General User

### Input
`Content-Type:` `multipart/form-data;` \
`Authorization:` `Bearer eyJ0eXAiO...`
#### Image Part
`Content-Disposition:` `form-data;` \
`name="image";` \
`filename="name.jpg"` \
`Content-Type:` `image/jpeg`
```
rawimagedata….
```
#### Data Part
`Content-Disposition:` `form-data;` \
`name="data"`
`Content-Type:` `application/json`
```
{
  location: { 
    latitude: 43.7586, 
    longitude: 37.2246 
  },
  direction: "NE", // One of <"N", "NE", "E", "SE", "S", "SW", "W", "NW">
  damages: [
    {
      "type": "D01", 
      "confidence": .7 // Value bounded on [0-1]
    },
    ...
  ]
}
```
### Response
`Content-Type:` `application/json` \
`status:` `201`
### Error Response
#### User is not logged in
```
{
  "error": "Unauthenticated."
}
```
-----
## Generate an API Token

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
`Content-Type:` `application/json` \
`status:` `201`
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
## Expire an API Token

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
`Content-Type:` `application/json` \
`status:` `201`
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
## Verify a Road Damage Report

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
`Content-Type:` `application/json` \
`status:` `201`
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
## Set Status on Road Damage Report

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
`Content-Type:` `application/json` \
`status:` `201`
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
## Upload a New Machine Learning Model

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
`Content-Type:` `application/json` \
`status:` `201`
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
## Get Latest Machine Learning Model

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
`Content-Type:` `application/json` \
`status:` `201`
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
`Content-Type:` `application/json` \
`status:` `201`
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
