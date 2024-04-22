= Generic Field Entity with FieldValues =

== Overview ==
The generic field entity system provides a flexible way to manage different types of data across various entities. It utilizes the FieldValues table to store values associated with specific fields, identified by their unique field IDs. These fields can be utilized with different entities, such as users, cohorts, and more.

== Database Schema ==

=== FieldValues Table ===
Stores values associated with fields.
* **Columns:**
  - `value`: Value of the field.
  - `fieldValuesId`: Unique identifier for each field value.
  - `itemId`: Identifier of the associated entity (e.g., userId for users, cohortId for cohorts).
  - `fieldId`: Identifier of the field.
  - `createdAt`: Timestamp for creation.
  - `updatedAt`: Timestamp for last update.
  - `createdBy`: Creator of the field value.
  - `updatedBy`: Last updater of the field value.

=== Fields Table ===
Defines the properties of each field.
* **Columns:**
  - `fieldId`: Unique identifier for the field.
  - `assetId`: Asset identifier.
  - `context`: Context of the field.
  - `groupId`: Group identifier.
  - `name`: Name of the field.
  - `label`: Label for the field.
  - `defaultValue`: Default value of the field.
  - `type`: Type of the field.
  - `note`: Additional notes.
  - `description`: Description of the field.
  - `state`: State of the field.
  - `required`: Indicates if the field is required.
  - `ordering`: Ordering of the field.
  - `metadata`: Metadata associated with the field.
  - `access`: Access level for the field.
  - `onlyUseInSubform`: Indicates if the field is used only in subforms.
  - `tenantId`: Identifier of the tenant.
  - `createdAt`: Timestamp for creation.
  - `updatedAt`: Timestamp for last update.
  - `createdBy`: Creator of the field.
  - `updatedBy`: Last updater of the field.
  - `contextId`: Context identifier.
  - `render`: Render type for the field.
  - `contextType`: Type of the context.
  - `fieldParams`: Additional parameters for the field.

=== Users Table ===
Stores information about users.
* **Columns:**
  - `userId`: Unique identifier for the user.
  - `username`: Username of the user.
  - `name`: Name of the user.
  - `role`: Role of the user.
  - `dob`: Date of birth of the user.
  - `email`: Email address of the user.
  - `district`: District of the user.
  - `state`: State of the user.
  - `address`: Address of the user.
  - `pincode`: Pincode of the user.
  - `createdAt`: Timestamp for creation.
  - `updatedAt`: Timestamp for last update.
  - `mobile`: Mobile number of the user.
  - `createdBy`: Creator of the user.
  - `updatedBy`: Last updater of the user.
  - `tenantId`: Identifier of the tenant.
  - `status`: Status of the user.

=== Cohort Table ===
Stores information about cohorts.
* **Columns:**
  - `cohortId`: Unique identifier for the cohort.
  - `createdAt`: Timestamp for creation.
  - `updatedAt`: Timestamp for last update.
  - `attendanceCaptureImage`: Indicates if attendance capture image is enabled.
  - `parentId`: Parent identifier.
  - `name`: Name of the cohort.
  - `type`: Type of the cohort.
  - `image`: Image associated with the cohort.
  - `referenceId`: Reference identifier.
  - `metadata`: Metadata associated with the cohort.
  - `tenantId`: Identifier of the tenant.
  - `programId`: Program identifier.
  - `createdBy`: Creator of the cohort.
  - `updatedBy`: Last updater of the cohort.
  - `status`: Status of the cohort.

== Implementation Details ==
* Utilize the provided database schema to implement the generic field entity system in your application.
* Ensure proper handling of field values associated with different entities.
* Implement CRUD operations for managing fields, field values, users, and cohorts.
* Incorporate necessary validation and access control mechanisms to maintain data integrity and security.

== Conclusion ==
The generic field entity system with FieldValues provides a versatile solution for managing diverse data requirements across various entities. By adhering to the provided schema and implementation guidelines, you can effectively incorporate this system into your application, ensuring efficient data management and flexibility.

This documentation serves as a comprehensive guide for understanding and implementing the generic field entity system with FieldValues. For further assistance or inquiries, please refer to the provided contact information.
