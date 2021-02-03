The Item entity is the more complex across the API. It has the following relationships with other entities:

- **Supplier**: Many-to-Many. Suppliers can exist without items and viceversa.
- **Price Reduction**: One-to-Many. Price reductions must have an item and associated and will be removed it the item is deleted.
- **Deactivation Reason**: One-to-Many. As the price reductions, it has the same restrictions associated.
- **User**: Many-to-One. Users and items can exist withouth each other, but inthe item´s creation, it must be a valid user.

