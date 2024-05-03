# Comprehensive User Management System

## Problem Statement

As our platform expands, managing an increasing number of user records, users may associated with multiple programs (tenants). The system needs to efficiently handle user-specific configurations, ensure data security, maintain data integrity, and comply with global data protection regulations.

## Approach

### Identification of Requirements

- **Data Security**: Implement robust security measures to protect personally identifiable information (PII). We will need to plan it.
- **Multi-Tenancy Support**: Design the system to handle multiple tenants without data leakage.
- **Scalability and Performance**: Ensure the database can handle a growing amount of data and user queries efficiently.
- **Compliance with Regulations**: We will need to comply with the DPDP for data protection laws in India.

### System Design

- **Database Schema**: Create a schema that ensures data integrity and supports complex queries efficiently.
- **User Authentication and Authorization**: We will use Keycloak for authentication and a role-based access control service for authorization.

## Solution

Implement a user management system with a focus on security, scalability, and compliance. The system will feature a robust database schema, secure data handling practices, and efficient query performance.

## Database Design

### SQL Table Creation

| Column Name | Data Type         | Description                                               | Default Value | Constraints               | Indexes      |
|-------------|-------------------|-----------------------------------------------------------|---------------|---------------------------|--------------|
| user_id     | uuid              | Unique identifier for the user                            | None          | PRIMARY KEY               | Primary Index|
| username    | varchar(255)      | Username for the user                                     | None          | NOT NULL, UNIQUE          | Unique Index |
| name        | varchar(400)      | Full name of the user                                     | None          | NOT NULL                  |              |
| dob         | date              | Date of birth of the user                                 | None          |                           |              |
| email       | varchar(255)      | Email address of the user                                 | None          |                           |              |
| district    | varchar(255)      | District where the user resides                           | None          |                           |              |
| state       | varchar(255)      | State where the user resides                              | None          |                           |              |
| address     | text              | Complete address of the user                              | None          |                           |              |
| pincode     | varchar(10)       | Postal code of the user's address                         | None          |                           |              |
| created_at  | timestamptz       | Timestamp when the user record was created                | now()         | NOT NULL                  |              |
| updated_at  | timestamptz       | Timestamp when the user record was last updated           | now()         | NOT NULL                  |              |
| mobile      | varchar(20)       | Mobile phone number of the user                           | None          |                           |              |
| created_by  | uuid              | Identifier for the user who created this record           | None          |                           |              |
| updated_by  | uuid              | Identifier for the user who last updated this record      | None          |                           |              |
| tenant_id   | uuid              | Identifier linking the user to a specific tenant          | None          | NOT NULL, FOREIGN KEY     | Foreign Key Index|
| status      | boolean           | Status to indicate if the user is active or inactive      | true          | DEFAULT                   |              |



**Note - At present, both User Personally Identifiable Information (PII) and User Details are stored in the same table. However, we intend to address this by planning for separate storage in the future.**

---

[Cohort Management](https://github.com/tekdi/shiksha-backend/wiki/Cohort-Management)

[Generic Field Entity with FieldValues](https://github.com/tekdi/shiksha-backend/wiki/Generic-Field-Entity-with-FieldValues)

[Tenants](https://github.com/tekdi/shiksha-backend/wiki/Tenants)

![ER Final 2](https://github.com/tekdi/shiksha-backend/assets/8510258/201b18b0-e1ef-416d-be0c-ca12484b0cd9)