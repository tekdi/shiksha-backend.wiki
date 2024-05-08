This documentation outlines the schema for a Role-Based Access Control (RBAC) system implemented in PostgreSQL. The system includes several interconnected tables designed to manage user roles, privileges, and mappings between roles, privileges, tenants, and users.

## Tables Overview

- **Privileges**: Defines individual access rights or permissions.
- **Roles**: These are roles will be for user.
- **RolePrivilegesMapping**: Maps roles to their respective privileges.
- **UserRolesMapping**: Associates users with specific roles.
- **Tenants**: Each Tenant potentially used for different programs. The system must handle tenant-specific configurations. Represents distinct entities or domains that segregate data across different users and roles.

### Privileges Table

The `Privileges` table stores information about specific privileges or permissions that can be granted.

| Column        | Type                        | Description                              |
|---------------|-----------------------------|------------------------------------------|
| privilegeId   | uuid                        | Primary key, uniquely identifies a privilege. |
| name          | varchar(255)                | Name of the privilege.                   |
| code          | varchar(255)                | A unique code for the privilege.         |
| createdBy     | uuid                        | ID of the user who created the record.   |
| updatedBy     | uuid                        | ID of the user who last updated the record. |
| createdAt     | timestamp with time zone    | Timestamp when the record was created.   |
| updatedAt     | timestamp with time zone    | Timestamp when the record was last updated. |

### Roles Table

These roles will be designated for the user.

| Column        | Type                        | Description                              |
|---------------|-----------------------------|------------------------------------------|
| roleId        | uuid                        | Primary key, uniquely identifies a role. |
| name          | varchar(255)                | Name of the role.                        |
| code          | varchar(255)                | A unique code for the role.              |
| tenantId      | uuid                        | References the `Tenants` table; links the role to a specific tenant. |
| createdBy     | uuid                        | ID of the user who created the record.   |
| updatedBy     | uuid                        | ID of the user who last updated the record. |
| createdAt     | timestamp with time zone    | Timestamp when the record was created.   |
| updatedAt     | timestamp with time zone    | Timestamp when the record was last updated. |

### RolePrivilegesMapping Table

This table maps roles to privileges, allowing a role to have multiple privileges.

| Column             | Type                        | Description                                    |
|--------------------|-----------------------------|------------------------------------------------|
| rolePrivilegesId   | uuid                        | Primary key, uniquely identifies a mapping.    |
| roleId             | uuid                        | Foreign key linked to the `Roles` table.       |
| privilegeId        | uuid                        | Foreign key linked to the `Privileges` table.  |
| createdBy          | uuid                        | ID of the user who created the record.         |
| updatedBy          | uuid                        | ID of the user who last updated the record.    |
| createdAt          | timestamp with time zone    | Timestamp when the record was created.         |
| updatedAt          | timestamp with time zone    | Timestamp when the record was last updated.    |

### UserRolesMapping Table

Associates users with roles within specific tenants.

| Column         | Type                        | Description                              |
|----------------|-----------------------------|------------------------------------------|
| userRolesId    | uuid                        | Primary key, uniquely identifies a user-role mapping. |
| userId         | uuid                        | Foreign key linked to the `Users` table. |
| roleId         | uuid                        | Foreign key linked to the `Roles` table. |
| tenantId       | uuid                        | Foreign key linked to the `Tenants` table. |
| createdBy      | uuid                        | ID of the user who created the record.   |
| updatedBy      | uuid                        | ID of the user who last updated the record. |
| createdAt      | timestamp with time zone    | Timestamp when the record was created.   |
| updatedAt      | timestamp with time zone    | Timestamp when the record was last updated. |

### Tenants Table

Represents entities that can own data and have users and roles under them.

| Column        | Type                        | Description                              |
|---------------|-----------------------------|------------------------------------------|
| tenantId      | uuid                        | Primary key, uniquely identifies a tenant. |
| name          | text                        | Name of the tenant.                      |
| domain        | text                        | The domain associated with the tenant.   |
| createdAt     | timestamp with time zone    | Timestamp when the tenant was created.   |
| updatedAt     | timestamp with time zone    | Timestamp when the tenant was last updated. |


![RBAC ER](https://github.com/tekdi/shiksha-backend/assets/8510258/8c81065e-113c-43c3-9027-f20d56939554)
