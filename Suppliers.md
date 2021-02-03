# Introduction

The Supplier entity is the one that may hold a list of items,
being the only one relationship that this entity has with others,
in a Many-to-Many way.

# Example

A supplier´s representation in JSON may look like below:

    {
        "id": 1,
        "name": "Supplier 1",
        "country": "ES"
    }

A *@JSONBackReference* is used in the items attribute of the Supplier to avoid a recursive JSON representation.

# Controller endpoints

The API expose the following endpoints to manipulate items:

- [![#d1d1d1](https://placehold.it/10/d1d1d1/000000?text=+) GET] [Path: /suppliers] [Accessible by: USER, ADMIN]
    - Returns a Iterable<SupplierDTO>, representing all the suppliers existing in the database.


- [![#d1d1d1](https://placehold.it/10/d1d1d1/000000?text=+) GET] [Path: /suppliers/with-items/with.reductions] [Accesible by: USER, ADMIN]
    - Returns a Iterable<SupplierDTO>, representing the items with any price reduction existing in the database.


- [![#d1d1d1](https://placehold.it/10/d1d1d1/000000?text=+) GET] [Path: /items/{name}] [Accessible by: USER, ADMIN]
    - Returs the SupplierDTO whose name matches the name passed as path variable.



- [![#ffc400](https://placehold.it/10/ffc400/000000?text=+) POST] [Path: /suppliers] [Accessible by: USER, ADMIN]
    - Saves the SupplierDTO present in the request body.

    

- [![#0000FF](https://placehold.it/10/0000FF/000000?text=+) PUT] [Path: /suppliers/{name}] [Accessible by: USER, ADMIN]
    - Updates the supplier in the database with the name passed as path variable, applying the changes stated in the SupplierDTO present in the request body.
