# Introduction

The User entity represents a person with access to specific endpoints of the API, based on its role. It has relationships with both Item and DeactivationReason as the creator of any of those entities.

# Example

An user´s representation in JSON may look like below:

    [
        {
            "id": 1,
            "username": "user",
            "password": "$2y$12$D60xEptjzpebptOYTrKMPetO/.f0IKABOXRAxfiVH/mvCjtvZ1fca",
            "role": "USER",
            "token": null
        },
        {
            "id": 51,
            "username": "admin",
            "password": "$2y$12$P/Q2wezFN6XbCUIgixbO4OXmkzSAKLwWRsqFN7vQ/vN3gmrKKCKma",
            "role": "ADMIN",
            "token": null
        }
    ]

A *@JSONBackReference* is used in the items attribute of the User to avoid a recursive JSON representation.

# Controller endpoints

The API expose the following endpoints to manipulate items:

- [![#d1d1d1](https://placehold.it/10/d1d1d1/000000?text=+) GET] [Path: /users] [Accessible by: ADMIN]
    - Returns a Iterable<UserDTO>, representing all the users existing in the database.


- [![#ffc400](https://placehold.it/10/ffc400/000000?text=+) POST] [Path: /users] [Accessible by: ADMIN]
    - Saves the UserDTO present in the request body.



- [![#ffc400](https://placehold.it/10/ffc400/000000?text=+) POST] [Path: /login] [Accessible by: USER, ADMIN]
    - Manages the login, using the UsertDTO username and password present in the request body. It returns the existing item in the database (if the login success) along with a authentication token to use in the API calls.



- [![#FF0000](https://placehold.it/10/FF0000/000000?text=+) DELETE] [Path: /users/{code}] [Accessible by: ADMIN]
    - Removes the user present in the request body.
