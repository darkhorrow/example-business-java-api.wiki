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

- [**![#d1d1d1](https://placehold.it/10/d1d1d1/000000?text=+) GET**] [**Path: /items**] [****Accessible by: USER, ADMIN****]
    - Returns a Iterable<ItemDTO>, representing all the items existing in the database.


- [**![#d1d1d1](https://placehold.it/10/d1d1d1/000000?text=+) GET**] [**Path: /items/cheapest**] [**Accessible by: USER, ADMIN**]
    - Returns a Iterable<ItemDTO>, representing the cheapest items per supplier existing in the database.


- [**![#d1d1d1](https://placehold.it/10/d1d1d1/000000?text=+) GET**] [**Path: /items/{code}**] [**Accessible by: USER, ADMIN**]
    - Returns the ItemDTO whose code matches the code passed as path variable.



- [**![#ffc400](https://placehold.it/10/ffc400/000000?text=+) POST**] [**Path: /items**] [**Accessible by: USER, ADMIN**]
    - Saves the ItemDTO present in the request body.



- [**![#0000FF](https://placehold.it/10/0000FF/000000?text=+) PUT**] [**Path: /items/{code}**] [**Accessible by: USER, ADMIN**]
    - Updates the item in the database with the code passed as path variable, applying the changes stated in the ItemDTO present in the request body.


- [**![#0000FF](https://placehold.it/10/0000FF/000000?text=+) PUT**] [**Path: /items/deactivate/{code}**] [**Accesible by: USER, ADMIN**]
    - Updates the item in the database with the code passed as path variable, changing its state to DISCONTINUED and creating a Deactivation Reason, that must be present in the request body.



- [**![#FF0000](https://placehold.it/10/FF0000/000000?text=+) DELETE**] [**Path: /items**] [**Accessible by: ADMIN**]
    - Removes the item present in the request body.

# Errors

- **Error 400 BAD REQUEST - The item to save is missing.**
  - It is thrown when the request body does not present a JSON object when trying to save an item.



- **Error 400 BAD REQUEST - An item must have a valid price.**
  - It is thrown when the price attribute is <= 0, null or not a number at all.



- **Error 400 BAD REQUEST - An item must have a valid code.**
  - It is thrown when the code attribute is null.


- **Error 400 BAD REQUEST - An item must have a non-empty description.**
  - It is thrown when the description attribute is null or empty ("" string is empty).


- **Error 400 BAD REQUEST - A empty code has been provided.**
  - It is thrown when the code is not passed as a parameter when updating an item.


- **Error 400 BAD REQUEST - The item with the updates is missing.**
  - It is thrown when the item with the changes to update is null in the request body.


- **Error 403 FORBIDDEN - This action cannot be done with the current user.**
  - It is thrown when either the AuthenticationFacade or the UserRepository cannot retrieve the user when saving a new item or updating a existing one.


- **Error 404 NOT FOUND - The item 'Item_Code' does not exist.**
  - It is thrown when trying to retrieve a item with a non-existing code.


- **Error 409 CONFLICT - The item 'Item_Code' has DISCONTINUED state, it cannot be modified.**
  - It is thrown when a non-administrator user tries to update a DISCONTINUED item.


- **Error 409 CONFLICT - Invalid item, 'Item_Code' already exists.**
  - It is thrown when a new item is trying to be created with the code of an existing one.


- **Error 409 CONFLICT - Expected to update the item 'Item_Code_1', item 'Item_Code_2' given.**
  - It is thrown when an item with *Item_Code_2* is present in the request, instead of having *Item_Code_1* or even, null. This is done to ensure the client does not send by mistake the update of another object.
