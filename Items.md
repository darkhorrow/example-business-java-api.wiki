# Introduction

The Item entity is the more complex across the API. It has the following relationships with other entities:

- **Supplier**: Many-to-Many. Suppliers can exist without items and vice-versa.
- **Price Reduction**: One-to-Many. Price reductions must have an item and associated and will be removed it the item is deleted.
- **Deactivation Reason**: One-to-Many. As the price reductions, it has the same restrictions associated.
- **User**: Many-to-One. Users and items can exist without each other, but in the item´s creation, it must be a valid user.

# Example

An item´s representation in JSON may look like below:

    {
        "id": 1,
        "code": 1234567890,
        "description": "Description",
        "price": 34.34,
        "state": "ACTIVE",
        "suppliers": [
            {
                "id": 1,
                "name": "Supplier 1",
                "country": "ES"
            }
        ],
        "priceReductions": [
            {
                "id": 1,
                "code": 1234567890,
                "amountDeducted": 10.0,
                "startDate": "2021-02-03T10:09:24.685",
                "endDate": "2025-02-03T10:09:24.685"
            }
        ],
        "deactivationReasons": [],
        "creationDate": "2021-02-03T10:09:24.683",
        "creator": {
            "id": 1,
            "username": "user",
            "password": "$2y$12$D60xEptjzpebptOYTrKMPetO/.f0IKABOXRAxfiVH/mvCjtvZ1fca",
            "role": "USER",
            "token": null
        }
    }

# Controller endpoints

The API expose the following endpoints to manipulate items:

- [![#d1d1d1](https://placehold.it/10/d1d1d1/000000?text=+) GET] [Path: /items] [Accessible by: USER, ADMIN]
    - Returns a Iterable<ItemDTO>, representing all the items existing in the database.


- [![#d1d1d1](https://placehold.it/10/d1d1d1/000000?text=+) GET] [Path: /items/cheapest] [Accessible by: USER, ADMIN]
    - Returns a Iterable<ItemDTO>, representing the cheapest items per supplier existing in the database.


- [![#d1d1d1](https://placehold.it/10/d1d1d1/000000?text=+) GET] [Path: /items/{code}] [Accessible by: USER, ADMIN]
    - Returs the ItemDTO whose code matches the code passed as path variable.



- [![#ffc400](https://placehold.it/10/ffc400/000000?text=+) POST] [Path: /items] [Accessible by: USER, ADMIN]
    - Saves the ItemDTO present in the request body.



- [![#0000FF](https://placehold.it/10/0000FF/000000?text=+) PUT] [Path: /items/{code}] [Accessible by: USER, ADMIN]
    - Updates the item in the database with the code passed as path variable, applying the changes stated in the ItemDTO present in the request body.


- [![#0000FF](https://placehold.it/10/0000FF/000000?text=+) PUT] [Path: /items/deactivate/{code}] [Accesible by: USER, ADMIN]
    - Updates the item in the database with the code passed as path variable, changin its state to DISCONTINUED and creating a Deactivation Reason, that must be present in the request body.



- [![#FF0000](https://placehold.it/10/FF0000/000000?text=+) DELETE] [Path: /items] [Accessible by: ADMIN]
    - Removes the item present in the request body.
