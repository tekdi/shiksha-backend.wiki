= Generic Field Entity with FieldValues =

== Overview ==
The generic field entity system provides a flexible way to manage different types of data across various entities. It utilizes the FieldValues table to store values associated with specific fields, identified by their unique field IDs. These fields can be utilized with different entities, such as users, cohorts, and more.

== Database Schema ==

=== FieldValues Table ===
| Column Name           | Data Type         | Description                                              |
|-----------------------|-------------------|----------------------------------------------------------|
| value                 | character varying | Value of the field.                                      |
| fieldValuesId         | uuid              | Unique identifier for each field value.                  |
| itemId                | uuid              | Identifier of the associated entity (e.g., userId for users, cohortId for cohorts). |
| fieldId               | uuid              | Identifier of the field.                                  |
| createdAt             | timestamp with time zone | Timestamp for creation.                           |
| updatedAt             | timestamp with time zone | Timestamp for last update.                        |
| createdBy             | uuid              | Creator of the field value.                              |
| updatedBy             | uuid              | Last updater of the field value.                         |

=== Fields Table ===
| Column Name           | Data Type         | Description                                              |
|-----------------------|-------------------|----------------------------------------------------------|
| fieldId               | uuid              | Unique identifier for the field.                          |
| assetId               | character varying | Asset identifier.                                        |
| context               | character varying | Context of the field.                                    |
| groupId               | character varying | Group identifier.                                        |
| name                  | character varying | Name of the field.                                       |
| label                 | character varying | Label for the field.                                      |
| defaultValue          | character varying | Default value of the field.                              |
| type                  | character varying | Type of the field.                                       |
| note                  | text              | Additional notes.                                        |
| description           | text              | Description of the field.                                |
| state                 | text              | State of the field.                                      |
| required              | boolean           | Indicates if the field is required.                      |
| ordering              | integer           | Ordering of the field.                                   |
| metadata              | text              | Metadata associated with the field.                       |
| access                | character varying | Access level for the field.                              |
| onlyUseInSubform      | boolean           | Indicates if the field is used only in subforms.         |
| tenantId              | uuid              | Identifier of the tenant.                                |
| createdAt             | timestamp with time zone | Timestamp for creation.                           |
| updatedAt             | timestamp with time zone | Timestamp for last update.                        |
| createdBy             | character varying | Creator of the field.                                    |
| updatedBy             | character varying | Last updater of the field.                               |
| contextId             | uuid              | Context identifier.                                      |
| render                | character varying | Render type for the field.                               |
| contextType           | character varying | Type of the context.                                     |
| fieldParams           | jsonb             | Additional parameters for the field.                     |

=== Users Table ===
| Column Name           | Data Type         | Description                                              |
|-----------------------|-------------------|----------------------------------------------------------|
| userId                | uuid              | Unique identifier for the user.                          |
| username              | character varying | Username of the user.                                    |
| name                  | character varying | Name of the user.                                        |
| role                  | character varying | Role of the user.                                        |
| dob                   | date              | Date of birth of the user.                               |
| email                 | character varying | Email address of the user.                               |
| district              | character varying | District of the user.                                    |
| state                 | character varying | State of the user.                                       |
| address               | text              | Address of the user.                                     |
| pincode               | character varying | Pincode of the user.                                     |
| createdAt             | timestamp with time zone | Timestamp for creation.                           |
| updatedAt             | timestamp with time zone | Timestamp for last update.                        |
| mobile                | numeric           | Mobile number of the user.                               |
| createdBy             | uuid              | Creator of the user.                                     |
| updatedBy             | uuid              | Last updater of the user.                                |
| tenantId              | uuid              | Identifier of the tenant.                                |
| status                | boolean           | Status of the user.                                      |


== Implementation Details ==
* Utilize the provided database schema to implement the generic field entity system in your application.
* Ensure proper handling of field values associated with different entities.
* Implement CRUD operations for managing fields, field values, users, and cohorts.
* Incorporate necessary validation and access control mechanisms to maintain data integrity and security.

== Conclusion ==
The generic field entity system with FieldValues provides a versatile solution for managing diverse data requirements across various entities. By adhering to the provided schema and implementation guidelines, you can effectively incorporate this system into your application, ensuring efficient data management and flexibility.

This documentation serves as a comprehensive guide for understanding and implementing the generic field entity system with FieldValues. For further assistance or inquiries, please refer to the provided contact information.
