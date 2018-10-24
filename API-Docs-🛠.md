
# Introduction

This documentation is for outlining the API endpoints that may be called on an active deep.ditch web application instance.

## Notes

This is an HTTP REST API. The requests are made via HTTP.

### JSON Input
The application expects JSON input and thus the following header must be set:

```
  -H 'Accept: application/json'
```

### JSON Output
The application will return a JSON response in all cases.

### Authorization header
For protected routes, you must specify your API Token (a JWT which can be generated from within the deep.ditch web application) in the header of your request:

```
  -H 'Authorization: Bearer eyJ0eX(...).eyJpc3M(...).9ZVcDHGyF(...)' 
```

### Endpoint Documentation Format

**Name of Endpoint**
- **Description:** Describes what the endpoint is to be used for
- **Verb:** The HTTP verb to be used for the request (i.e. GET, POST, etc)
- **Endpoint:** All API endpoints are prefixed with '/api/' and followed by a unique name, i.e. '/api/login'
- **Controller**: The controller within our codebase that would handle this request

**Request Header:**

States the parameters that must be set in the header for this HTTP request

**Minimum Role**: 

Any valid JWT for the deep.ditch web application will have an associated role: 
General User
Organization Administrator
Model Training Application

An Organization Administrator is a special role which may perform all of the actions a General User can.
Any API Token generated in the deep.ditch web application has the role of "Organization Administrator".

A Model Training Application role only allows specific actions, and cannot perform all of the actions that a general user can.

**Request Header:** 

The `Content-Type` header is always required:

```
Content-Type: application/json 
```

If the API Endpoint requires authorization, an authorization token must be set as well:

```
Authorization: Bearer eyJ0eXAiO...
```

**Request Input** 

Must be provided as JSON input

In this document, we will specify what input types are being expected and what input types may be required or optional. For example:

```
{
  "name": string, required
  "email": string, required
  "password": string, required
  "organization": string, optional
}
```

**Request Response**

The JSON output of a successful request as well as the HTTP status code that you should expect:
```
Content-Type: application/json
status: 200
{
  "message": "Successfully logged out"
}
```

**Error Response(s)**
- Description of possible response
```
Content-Type: application/json
status: 401
{
  "error": "Unauthenticated."
}
```

***

# Table of Contents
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

***

# Authorization

## Login
- **Description:** A user can login 
- **Verb:** `POST` 
- **Endpoint:** `/api/login`
- **Controller**: `AuthController`
- **Minimum Role**: None

**Request Header:**

`Content-Type: application/json`

**Request Input:**

```
{
  "email": string, required
  "password": string, required, minimum 10 characters
}
```
**Request Response:**

```
Content-Type: application/json
status: 200
{
"user": {
    "id": 12,
    "name": "Docs",
    "email": "docs@deep.ditch",
    "role": "user",
    "created_at": { ... },
    "updated_at": { ... },
    "organization": {
      "id": 1,
      "name": "Organization Name",
      "address": "123 Woodward Ave",
      "city": "Detroit",
      "state": "Michigan",
      "zip": 48202,
      "created_at": { ... },
      "updated_at": { ... }
    }
  },
  "access_token": "eyJ0eX..."
}
```
**Error Response(s):** 

- Incorrect credentials
```
Content-Type: application/json 
status: 422
{
 "error": "Invalid email or password!"
}
```

## Register
- **Description:** Register a user to use the application 
- **Verb:** `POST` 
- **Endpoint:** `/api/register` 
- **Controller**: `AuthController`
- **Minimum Role**: None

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
Content-Type: application/json
status: 200
{
  "user": {
    "id": 12,
    "name": "Docs",
    "email": "docs@deep.ditch",
    "role": "user",
    "created_at": { ... },
    "updated_at": { ... },
    "organization": {
      "id": 1,
      "name": "Default Organization",
      "address": "123 Woodward Ave",
      "city": "Detroit",
      "state": "Michigan",
      "zip": 48202,
      "created_at": { ... },
      "updated_at": { ... }
    }
  }
}
```

**Error Response(s):**

- Email has already been registered
```
Content-Type: application/json 
status: 422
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
Content-Type: application/json 
status: 422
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
Content-Type: application/json 
status: 422
{
  "message": "The given data was invalid.",
  "errors": {
    "password": [
      "The password must be at least 10 characters."
    ]
  }
}
```

## Logout
- **Description:** Invalidate the JWT provided in the header
- **Verb:** `GET` 
- **Endpoint:** `/api/logout` 
- **Controller**: `AuthController`
- **Minimum Role**: General User

**Request Header:**

```
  -H 'Accept: application/json'
  -H 'Authorization: Bearer eyJ0eX(...).eyJpc3M(...).9ZVcDHGyF(...)' 
```

**Request Header:** 

```
Content-Type: application/json
Authorization: Bearer eyJ0eXAiO...
```

**Request Input** 

```
{
}
```

**Request Output**

```
Content-Type: application/json 
status: 200
{
  "message": "Successfully logged out"
}
```

**Error Response(s)**

- No token provided or expired token provided
```
Content-Type: application/json 
status: 401
{
  "error": "Unauthenticated."
}
```

## Get Current User

- **Description:** Use the token in the header to get the current user information
- **Verb:** `GET` 
- **Endpoint:** `/api/me` 
- **Controller**: `AuthController`
- **Minimum Role**: General User

**Request Header:**

```
Content-Type: application/json
Authorization: Bearer eyJ0eXAiO...
```

**Request Input**
```
{
}
```

**Response Output**

```
Content-Type: application/json
status: 200
{
}
```

**Error Response(s)**
- No token provided or expired token provided
```
Content-Type: application/json 
status: 401
{
  "error": "Unauthenticated."
}
```

## Get Users in Organization
- **Description:** Get the users in the organization associated with the user in the token specified in the request header
- **Verb:** `GET` 
- **Endpoint:** `/api/user` 
- **Controller**: `UserController`
- **Minimum Role**: Organization Administrator

**Request Header:**

```
Content-Type: application/json
Authorization: Bearer eyJ0eXAiO...
```

**Request Input**
```
{
  email: string, optional, email to filter output by
  name: string, optional, name to filter output by,
  role: string, optional, role to filter output by (user, admin, ml-trainer)
}
```

**Response Output**

```
Content-Type: application/json
status: 200
{
  "users": [
    {
      "id": 4,
      "name": "Administrator",
      "email": "admin@admin.com",
      "role": "admin",
      "created_at": { ... },
      "updated_at": { ... },
      "organization": {
        "id": 1,
        "name": "Default Organization",
        "address": "123 Woodward Ave",
        "city": "Detroit",
        "state": "Michigan",
        "zip": 48202,
        "created_at": { ... },
        "updated_at": { ... }
      }
    },
      ...
    },
     {
      "id": 12,
      "name": "Docs",
      "email": "docs@deep.ditch",
      "role": "admin",
      "created_at": { ... },
      "updated_at": { ... },
      "organization": {
        "id": 1,
        "name": "Default Organization",
        "address": "123 Woodward Ave",
        "city": "Detroit",
        "state": "Michigan",
        "zip": 48202,
        "created_at": { ... },
        "updated_at": { ... }
      }
    }
  ]
}
```

**Error Response(s)**
- No results found
```
Content-Type: application/json 
status: 422
{
  "error": "No users found."
}
```
- No token provided or expired token provided
```
Content-Type: application/json 
status: 401
{
  "error": "Unauthenticated."
}
```

## Get Pending Invitations
- **Description:** Get the pending invitations associated with your organization
- **Verb:** `GET` 
- **Endpoint:** `/api/user/invite` 
- **Controller**: `UserController`
- **Minimum Role**: Organization Administrator

**Request Header:**

```
Content-Type: application/json
Authorization: Bearer eyJ0eXAiO...
```

**Request Input**
```
{
}
```

**Response Output**
A list of pending invitations
```
Content-Type: application/json
status: 200
{
  "pending_invitations": [
    {
      "id": 6,
      "email": "invit@ation.com",
      "created_at": { ... },
      "updated_at": { ... },
      "organization": {
        "id": 1,
        "name": "Default Organization",
        "address": "123 Woodward Ave",
        "city": "Detroit",
        "state": "Michigan",
        "zip": 48202,
        "created_at": { ... },
        "updated_at": { ... }
      }
    },
    {
	    ...
    },
    {
      "id": 9,
      "email": "me@hassanb.com",
      "created_at": { ... },
      "updated_at": { ... },
      "organization": {
        "id": 1,
        "name": "Default Organization",
        "address": "123 Woodward Ave",
        "city": "Detroit",
        "state": "Michigan",
        "zip": 48202,
        "created_at": { ... },
        "updated_at": { ... }
      }
    }
  ]
}
```

**Error Response(s)**

## Invite a User
- **Description:** Send an email invitation to an email address inviting the email addresses owner to register to the system and be joined to the organization
- **Verb:** `POST` 
- **Endpoint:** `/api/user/invite/new` 
- **Controller**: `UserController`
- **Minimum Role**: Organization Administrator

**Request Header:**

```
Content-Type: application/json
Authorization: Bearer eyJ0eXAiO...
```

**Request Input**
```
{
  email: string, required, email of user to invite
}
```

**Response Output**
A list of pending invitations including the new one
```
Content-Type: application/json
status: 200
{
  "pending_invitations": [
    {
      "id": 6,
      "email": "invit@ation.com",
      "created_at": { ... },
      "updated_at": { ... },
      "organization": {
        "id": 1,
        "name": "Default Organization",
        "address": "123 Woodward Ave",
        "city": "Detroit",
        "state": "Michigan",
        "zip": 48202,
        "created_at": { ... },
        "updated_at": { ... }
      }
    },
    {
	    ...
    },
    {
      "id": 9,
      "email": "me@hassanb.com",
      "created_at": { ... },
      "updated_at": { ... },
      "organization": {
        "id": 1,
        "name": "Default Organization",
        "address": "123 Woodward Ave",
        "city": "Detroit",
        "state": "Michigan",
        "zip": 48202,
        "created_at": { ... },
        "updated_at": { ... }
      }
    }
  ]
}
```

**Error Response(s)**
- User already invited
```
Content-Type: application/json 
status: 422
{
  "message": "The given data was invalid.",
  "errors": {
    "email": [
      "The email has already been taken."
    ]
  }
}

```
- Invalid email
```
Content-Type: application/json 
status: 422
{
  "message": "The given data was invalid.",
  "errors": {
    "email": [
      "The email must be a valid email address."
    ]
  }
}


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
