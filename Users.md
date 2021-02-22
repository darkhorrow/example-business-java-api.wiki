# Introduction

The User entity represents a person with access to specific endpoints of the API, based on its role. It has relationships with both Item and DeactivationReason as the creator of any of those entities.

# Example

An user´s representation in JSON may look like below:

    [
        {
            "id": 1,
            "username": "user",
            "password": null,
            "role": "USER",
            "token": null
        },
        {
            "id": 51,
            "username": "admin",
            "password": null,
            "role": "ADMIN",
            "token": null
        }
    ]

---
**NOTE**

In all GET methods, the password and token should appear as **null**. The token is only received as a result of login.

---

A **@JSONBackReference** is used in the items attribute of the User to avoid a recursive JSON representation.

# Controller endpoints

The API expose the following endpoints to manipulate items:

- [**![#d1d1d1](https://placehold.it/10/d1d1d1/000000?text=+) GET**] [**Path: /users**] [**Accessible by: ADMIN**]
    - Returns a Iterable<UserDTO>, representing all the users existing in the database.


- [**![#ffc400](https://placehold.it/10/ffc400/000000?text=+) POST**] [**Path: /users**] [**Accessible by: ADMIN**]
    - Saves the UserDTO present in the request body.



- [**![#ffc400](https://placehold.it/10/ffc400/000000?text=+) POST**] [**Path: /login**] [**Accessible by: USER, ADMIN**]
    - Manages the login, using the UsertDTO username and password present in the request body. It returns the existing item in the database (if the login success) along with a authentication token to use in the API calls.



- [**![#FF0000](https://placehold.it/10/FF0000/000000?text=+) DELETE**] [**Path: /users/{code}**] [**Accessible by: ADMIN**]
    - Removes the user present in the request body.



# Errors

- **Error 400 BAD REQUEST - The username and password must be non-empty.**
  - It is thrown when the request body does not present a JSON object with *username* and *password* in it and not being empty as well.


- **Error 400 BAD REQUEST - The user to save is missing.**
  - It is thrown when the UserDTO to save is missing in the request body.


- **Error 400 BAD REQUEST - A username must be provided.**
  - It is thrown when the UserDTO to save has a null or empty *username* in the request body.


- **Error 400 BAD REQUEST - A password must be provided.**
  - It is thrown when the UserDTO to save has a null or empty *password* in the request body.


- **Error 400 BAD REQUEST - The user to delete is missing.**
  - It is thrown when the UserDTO to delete is missing in the request body.


- **Error 401 UNAUTHORIZED - The user and/or password is incorrect.**
  - It is thrown when the user or password in the login are incorrect or if the UserDTO passed is null.


- **Error 404 NOT FOUND - The user to remove does not exist.**
  - It is thrown when the user to remove does not exist in the database.


- **Error 409 CONFLICT - Invalid username, 'Username_1' already exists.**
  - It is thrown when a new user is trying to be created with the username of an existing one.

- **Error 409 CONFLICT - At least a single admin must exist in the system.**
  - It is thrown when a user is trying to be deleted and it is the last existing admin.
