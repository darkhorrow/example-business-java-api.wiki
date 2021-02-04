# Introduction

The PriceReduction entity represents a simple discount associated to a specific Item. Hence, its only relationship is with Item entity in a Many-to-One way.

# Example

An price reduction´s representation in JSON may look like below:

    {
        "id": 1,
        "code": 1234567890,
        "amountDeducted": 10.0,
        "startDate": "2021-02-03T10:09:24.685",
        "endDate": "2021-02-03T10:09:24.685"
    }

A *@JSONBackReference* is used in the item attribute of the PriceReduction to avoid a recursive JSON representation.

# Controller endpoints

The API expose the following endpoints to manipulate items:

- [![#d1d1d1](https://placehold.it/10/d1d1d1/000000?text=+) GET] [Path: /price-reductions] [Accessible by: USER, ADMIN]
    - Returns a Iterable<PriceReductionDTO>, representing all the price reductions existing in the database.


- [![#d1d1d1](https://placehold.it/10/d1d1d1/000000?text=+) GET] [Path: /price-reductions/{code}] [Accessible by: USER, ADMIN]
    - Returs the PriceReductionDTO whose code matches the code passed as path variable.



- [![#ffc400](https://placehold.it/10/ffc400/000000?text=+) POST] [Path: /price-reductions] [Accessible by: USER, ADMIN]
    - Saves the PriceReductionDTO present in the request body.



- [![#0000FF](https://placehold.it/10/0000FF/000000?text=+) PUT] [Path: /price-reductions/{code}] [Accessible by: USER, ADMIN]
    - Updates the price reduction in the database with the code passed as path variable, applying the changes stated in the PriceReductionDTO present in the request body.


# Errors

- **Error 400 BAD REQUEST - The price reduction to save is missing.**
  - It is thrown when the request body does not present a JSON object when trying to save a price reduction.



- **Error 400 BAD REQUEST - A price reduction must have the amount deducted > 0.**
  - It is thrown when the *amountDeducted* attribute is <= 0, or null.


- **Error 400 BAD REQUEST - A price reduction must me applied to an item.**
  - It is thrown when the *item* attribute is null, so no item is being associated.


- **Error 400 BAD REQUEST - A price reduction must have an end date.**
  - It is thrown when the *endDate* attribute is null.


- **Error 400 BAD REQUEST - End date should be a date after start date.**
  - It is thrown when the *endDate* attribute is before *startDate* attribute or *endDate* is before current date when *startDate* is null.


- **Error 400 BAD REQUEST - A empty code has been provided.**
  - It is thrown when the code is not passed as a parameter when updating a price reduction.


- **Error 400 BAD REQUEST - The price reduction with the updates is missing.**
  - It is thrown when the price reduction with the changes to update is null in the request body.


- **Error 404 NOT FOUND - The price reduction 'Reduction_Code' does not exist.**
  - It is thrown when trying to retrieve a price reduction with a non-existing code.


- **Error 409 CONFLICT - Invalid price reduction, 'Reduction_Code' already exists.**
  - It is thrown when a new price reduction is trying to be created with the code of an existing one.


- **Error 409 CONFLICT - Expected to update the price reduction 'Reduction_Code_1', price reduction 'Reduction_Code_2' given.**
  - It is thrown when an price reduction with *Reduction_Code_2* is present in the request, instead of having *Reduction_Code_1* or even, null. This is done to ensure the client does not send by mistake the update of another object.
