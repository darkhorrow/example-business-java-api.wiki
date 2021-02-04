# Introduction

The purpose of this page is to represent the inner structure of the API and its key functions, alongside with some of the implementation decisions taken into account per entity.

# Structure

The structure of the model in the API is as shown in the UML diagram below. The relationship of each entity is displayed and is explained as well in the page of every entity in this wiki.

![UML Diagram](images/uml_diagram_drawio.jpg)

# Main restrictions of the model

The entities in the database must satisfy the following conditions:

- **Item**
  - Both price and description must always be not null.
  - Creator must be provided on item creation. However, an item could have no creator if an admin deletes it from the database.
  - The item code is unique among themselves and cannot be null.
  - The creation date is established to the current date by default, but can be changed.
  - If an item is deleted, its associated price reductions are removed as well. This does not happen with the suppliers.
  - If its state is DISCONTINUED, only an ADMIN can edit the item.


- **Supplier**
  - The name is unique and not null.
  - The country may be null.
  - In the same way that with the items, deleting a supplier does not remove its items of the database.


- **Price Reduction**
  - The price reduction code is unique among themselves and cannot be null.
  - Both amountDeducted and endDate must be given on creation. The attribute startDate will be the current date if its null.
  - An item cannot have two price reductions associated in the same date interval.
  - A price reduction must be associated to an item.
  - If the parent item is deleted, the price reduction will be removed as well, but deleting a price reduction does not remove the item.


- **Deactivation Reason**
  - Must be associated to a item.
  - The deactivationReason attribute cannot be null.
  - Like an item, the creator user must be given on creation. However, it could be null at some point because the user has been deleted.


- **User**
  - Both username and password must be not-null.
  - Username is unique.
  - The role by default is USER, unless its specified to be an ADMIN in its creation.
  - Items and users may exists without each other at some point.
