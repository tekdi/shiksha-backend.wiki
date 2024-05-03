# Tenants

## Description
The `Tenants` table stores information about tenants in the system.

## Columns

| Name         | Data Type                    | Constraints          | Description                                  |
|--------------|------------------------------|----------------------|----------------------------------------------|
| tenant_id    | uuid                         | PRIMARY KEY          | Unique identifier for the tenant.            |
| name         | varchar(255)                 | UNIQUE, NOT NULL     | The name of the tenant.                      |
| domain       | varchar(255)                 | UNIQUE, NOT NULL     | The domain associated with the tenant.       |
| created_at   | timestamp with time zone     | NOT NULL, DEFAULT    | The date and time the tenant was created.    |
| updated_at   | timestamp with time zone     | NOT NULL, DEFAULT    | The date and time the tenant was last updated. |



