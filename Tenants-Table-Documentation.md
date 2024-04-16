# Tenants Table

## Description
The `Tenants` table stores information about tenants in the system.

## Columns

| Name       | Data Type   | Constraints                        | Description                                                      |
|------------|-------------|------------------------------------|------------------------------------------------------------------|
| tenantId   | UUID        | NOT NULL, PRIMARY KEY, DEFAULT     | Unique identifier for the tenant.                                |
| name       | TEXT        | NOT NULL                           | Name of the tenant.                                              |
| domain     | TEXT        | NOT NULL                           | Domain associated with the tenant.                                |
| createdAt  | TIMESTAMP   | NOT NULL, DEFAULT (CURRENT_TIMESTAMP) | Timestamp indicating when the tenant was created.               |
| updatedAt  | TIMESTAMP   | NOT NULL, DEFAULT (CURRENT_TIMESTAMP) | Timestamp indicating when the tenant was last updated.          |

## Constraints

- PRIMARY KEY constraint on `tenantId`: Ensures uniqueness of the `tenantId` column.
- NOT NULL constraint on `name`: Requires that the `name` column must have a value.
- NOT NULL constraint on `domain`: Requires that the `domain` column must have a value.
- DEFAULT constraint on `createdAt`: Sets the default value of `createdAt` to the current timestamp when a new record is inserted.
- DEFAULT constraint on `updatedAt`: Sets the default value of `updatedAt` to the current timestamp when a new record is inserted or updated.


