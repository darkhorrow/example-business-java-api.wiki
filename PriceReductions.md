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
