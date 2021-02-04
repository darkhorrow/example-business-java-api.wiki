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


- [![#d1d1d1](https://placehold.it/10/d1d1d1/000000?text=+) GET] [Path: /suppliers/{name}] [Accessible by: USER, ADMIN]
    - Returs the SupplierDTO whose name matches the name passed as path variable.



- [![#ffc400](https://placehold.it/10/ffc400/000000?text=+) POST] [Path: /suppliers] [Accessible by: USER, ADMIN]
    - Saves the SupplierDTO present in the request body.



- [![#0000FF](https://placehold.it/10/0000FF/000000?text=+) PUT] [Path: /suppliers/{name}] [Accessible by: USER, ADMIN]
    - Updates the supplier in the database with the name passed as path variable, applying the changes stated in the SupplierDTO present in the request body.


# Errors

- **Error 400 BAD REQUEST - The supplier to save is missing.**
  - It is thrown when the request body does not present a JSON object when trying to save a supplier.

- **Error 400 BAD REQUEST - An supplier must have a non-empty name.**
  - It is thrown when the name attribute is null or empty ("" string is empty).


- **Error 400 BAD REQUEST - A empty name has been provided.**
  - It is thrown when the name is not passed as a parameter when updating a supplier.


- **Error 400 BAD REQUEST - The supplier with the updates is missing.**
  - It is thrown when the supplier with the changes to update is null in the request body.


- **Error 404 NOT FOUND - The supplier 'Supplier_Name' does not exist.**
  - It is thrown when trying to retrieve a supplier with a non-existing name.


- **Error 409 CONFLICT - Invalid supplier, 'Supplier_Name' already exists.**
  - It is thrown when a new supplier is trying to be created with the name of an existing one.


- **Error 409 CONFLICT - Expected to update the supplier 'Supplier_Name_1', supplier 'Supplier_Name_2' given.**
  - It is thrown when a supplier with *Supplier_Name_2* is present in the request, instead of having *Supplier_Name_1* or even, null. This is done to ensure the client does not send by mistake the update of another object.
