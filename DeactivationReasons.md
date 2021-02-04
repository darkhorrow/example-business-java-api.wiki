# Introduction

The DeactivationReason entity represents a log of a deactivation made to an item with a specific reason introduced by a user existing in the database.

# Example

A deactivation´s representation in JSON may look like below:

    {
        "id": 2,
        "deactivationReason": "Items is no longer available from Supplier 1",
        "creator": {
            "id": 51,
            "username": "admin",
            "password": "$2y$12$P/Q2wezFN6XbCUIgixbO4OXmkzSAKLwWRsqFN7vQ/vN3gmrKKCKma",
            "role": "ADMIN",
            "token": null
        }
    }

A *@JSONBackReference* is used in the item attribute of the DeactivationReason to avoid a recursive JSON representation.

# Controller endpoints

The API expose the following endpoints to manipulate items:

- [**![#d1d1d1](https://placehold.it/10/d1d1d1/000000?text=+) GET**] [**Path: /price-reductions**] [**Accessible by: ADMIN**]
    - Returns a Iterable<DeactivationReasonDTO>, representing all the deactivations existing in the database.

# Errors

- **Error 400 BAD REQUEST - The deactivation reason is missing.**
  - It is thrown when the request body does not present a JSON object when trying to deactivate an item.



- **Error 400 BAD REQUEST - A deactivation must have a non-empty reason.**
  - It is thrown when the deactivationReason attribute is null or empty.
