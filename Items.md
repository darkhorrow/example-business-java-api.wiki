# Introduction

The Item entity is the more complex across the API. It has the following relationships with other entities:

- **Supplier**: Many-to-Many. Suppliers can exist without items and viceversa.
- **Price Reduction**: One-to-Many. Price reductions must have an item and associated and will be removed it the item is deleted.
- **Deactivation Reason**: One-to-Many. As the price reductions, it has the same restrictions associated.
- **User**: Many-to-One. Users and items can exist withouth each other, but inthe item´s creation, it must be a valid user.

# Example

An item´s representation in JSON may look like beelow:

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
