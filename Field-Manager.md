# Generic Field Entity with FieldValues

## Problem Statement
The integration of a generic field entity system with FieldValues is essential to facilitate the flexible management of various data types across different entities.

## Approach
The approach involves utilizing the FieldValues table to store values associated with specific fields, enabling their usage across diverse entities such as users, cohorts, and more.

## Solution
The solution consists of implementing a database schema comprising tables for FieldValues, Fields, Users, and Cohorts, each serving a specific purpose in managing data related to the entities.

## Database Schema

### FieldValues Table
| Column Name           | Data Type         | Description                                              |
|-----------------------|-------------------|----------------------------------------------------------|
| value                 | VARCHAR           | Value of the field.                                      |
| fieldValuesId         | uuid              | Unique identifier for each field value.                  |
| itemId                | uuid              | Identifier of the associated entity (e.g., userId for users, cohortId for cohorts). |
| fieldId               | uuid              | Identifier of the field.                                  |
| createdAt             | TIMESTAMP         | Timestamp for creation.                                   |
| updatedAt             | TIMESTAMP         | Timestamp for last update.                                |
| createdBy             | uuid              | Creator of the field value.                              |
| updatedBy             | uuid              | Last updater of the field value.                         |

### Fields Table
| Column Name           | Data Type         | Description                                              |
|-----------------------|-------------------|----------------------------------------------------------|
| fieldId               | uuid              | Unique identifier for the field.                          |
| assetId               | VARCHAR           | Asset identifier.                                        |
| context               | VARCHAR           | Context of the field.                                    |
| groupId               | VARCHAR           | Group identifier.                                        |
| name                  | VARCHAR           | Name of the field.                                       |
| label                 | VARCHAR           | Label for the field.                                      |
| defaultValue          | VARCHAR           | Default value of the field.                              |
| type                  | VARCHAR           | Type of the field.                                       |
| note                  | TEXT              | Additional notes.                                        |
| description           | TEXT              | Description of the field.                                |
| state                 | TEXT              | State of the field.                                      |
| required              | BOOLEAN           | Indicates if the field is required.                      |
| ordering              | INTEGER           | Ordering of the field.                                   |
| metadata              | TEXT              | Metadata associated with the field.                       |
| access                | VARCHAR           | Access level for the field.                              |
| onlyUseInSubform      | BOOLEAN           | Indicates if the field is used only in subforms.         |
| tenantId              | uuid              | Identifier of the tenant.                                |
| createdAt             | TIMESTAMP         | Timestamp for creation.                                   |
| updatedAt             | TIMESTAMP         | Timestamp for last update.                                |
| createdBy             | VARCHAR           | Creator of the field.                                    |
| updatedBy             | VARCHAR           | Last updater of the field.                               |
| contextId             | uuid              | Context identifier.                                      |
| render                | VARCHAR           | Render type for the field.                               |
| contextType           | VARCHAR           | Type of the context.                                     |
| fieldParams           | JSONB             | Additional parameters for the field.                     |

### Users Table
| Column Name           | Data Type         | Description                                              |
|-----------------------|-------------------|----------------------------------------------------------|
| userId                | uuid              | Unique identifier for the user.                          |
| username              | VARCHAR           | Username of the user.                                    |
| name                  | VARCHAR           | Name of the user.                                        |
| role                  | VARCHAR           | Role of the user.                                        |
| dob                   | DATE              | Date of birth of the user.                               |
| email                 | VARCHAR           | Email address of the user.                               |
| district              | VARCHAR           | District of the user.                                    |
| state                 | VARCHAR           | State of the user.                                       |
| address               | TEXT              | Address of the user.                                     |
| pincode               | VARCHAR           | Pincode of the user.                                     |
| createdAt             | TIMESTAMP         | Timestamp for creation.                                   |
| updatedAt             | TIMESTAMP         | Timestamp for last update.                                |
| mobile                | NUMERIC           | Mobile number of the user.                               |
| createdBy             | uuid              | Creator of the user.                                     |
| updatedBy             | uuid              | Last updater of the user.                                |
| tenantId              | uuid              | Identifier of the tenant.                                |
| status                | BOOLEAN           | Status of the user.                                      |

### Cohort Table
| Column Name           | Data Type         | Description                                              |
|-----------------------|-------------------|----------------------------------------------------------|
| cohortId              | uuid              | Unique identifier for the cohort.                        |
| name                  | VARCHAR           | Name of the cohort.                                      |
| type                  | VARCHAR           | Type of the cohort.                                      |
| createdAt             | TIMESTAMP         | Timestamp indicating when the cohort was created.        |
| updatedAt             | TIMESTAMP         | Timestamp indicating when the cohort was last updated.   |
| attendanceCaptureImage| BOOLEAN           | Indicates whether attendance capture images are enabled.|
| parentId              | VARCHAR           | ID of the parent cohort (if any).                        |
| image                 | VARCHAR           | Path to an image associated with the cohort.             |
| referenceId           | VARCHAR           | Reference ID for the cohort.                             |
| metadata              | VARCHAR           | Additional metadata related to the cohort.               |
| tenantId              | uuid              | Foreign key referencing the Tenants table.               |
| programId             | VARCHAR           | ID of the program associated with the cohort.            |
| createdBy             | uuid              | ID of the user who created the cohort.                   |
| updatedBy             | uuid              | ID of the user who last updated the cohort.              |
| status                | BOOLEAN           | Indicates whether the cohort is active or not.           |

## Implementation Details
- Utilize the provided database schema to implement the generic field entity system in your application.
- Ensure proper handling of field values associated with different entities.
- Implement CRUD operations for managing fields, field values, users, and cohorts.
- Incorporate necessary validation and access control mechanisms to maintain data integrity and security.

## Conclusion
The generic field entity system with FieldValues provides a versatile solution for managing diverse data requirements across various entities. By adhering to the provided schema and implementation guidelines, you can effectively incorporate this system into your application, ensuring efficient data management and flexibility.

This documentation serves as a comprehensive guide for understanding and implementing the generic field entity system with FieldValues. For further assistance or inquiries, please refer to the provided contact information.