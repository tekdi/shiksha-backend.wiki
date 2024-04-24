# Technical Document

## Problem Statement
The system requires a robust database design to manage user information securely while adhering to best practices for data privacy and security.

## Approach
To address the problem statement, we have opted for a modularized approach where sensitive personally identifiable information (PII) is separated from general user information. This allows for better data management, access control, and compliance with privacy regulations.

## Solution
The solution involves creating two database tables: Users and UserPII.

**Note - At present, both User Personally Identifiable Information (PII) and User Details are stored in the same table. However, we intend to address this by planning for separate storage in the future.**

### Users Table
This table stores general user information excluding sensitive personally identifiable information (PII).

| Column Name | Data Type       | Constraints                       | Description                                 |
|-------------|-----------------|-----------------------------------|---------------------------------------------|
| userId      | uuid            | NOT NULL                          | Primary key                                 |
| username    | varchar(255)    | NOT NULL, UNIQUE                  | User's username                            |
| name        | varchar(400)    | NOT NULL                          | User's name                                |
| createdAt   | timestamp       | DEFAULT now()                     | Timestamp indicating user's creation time  |
| updatedAt   | timestamp       | DEFAULT now()                     | Timestamp indicating user's last update time |
| mobile      | numeric         |                                   | User's mobile number                       |
| createdBy   | uuid            |                                   | ID of the user who created this record    |
| updatedBy   | uuid            |                                   | ID of the user who last updated this record |
| tenantId    | uuid            | NOT NULL                          | Foreign key referencing Tenants table      |
| status      | boolean         | DEFAULT true                      | Status of the user (active/inactive)       |

### UserPII Table
This table stores personally identifiable information (PII) of users.

| Column Name | Data Type       | Constraints                       | Description                                 |
|-------------|-----------------|-----------------------------------|---------------------------------------------|
| userId      | uuid            | NOT NULL                          | Foreign key referencing Users table        |
| email       | varchar(255)    |                                   | User's email address                       |
| dob         | date            |                                   | User's date of birth                       |
| district    | varchar(255)    |                                   | User's district                            |
| state       | varchar(255)    |                                   | User's state                               |
| address     | text            |                                   | User's address                             |
| pincode     | varchar(10)     |                                   | User's pincode                             |

---

### DB Design
The database design involves creating two tables: Users and UserPII. Users table stores general user information while UserPII table stores sensitive personally identifiable information (PII) of users. This separation ensures better data management, access control, and compliance with privacy regulations.

**Note - At present, both User Personally Identifiable Information (PII) and User Details are stored in the same table. However, we intend to address this by planning for separate storage in the future.**

---

[Cohort Management](https://github.com/tekdi/shiksha-backend/wiki/Cohort-Management)

[Generic Field Entity with FieldValues](https://github.com/tekdi/shiksha-backend/wiki/Generic-Field-Entity-with-FieldValues)

[Tenants](https://github.com/tekdi/shiksha-backend/wiki/Tenants)

![ER Final 2](https://github.com/tekdi/shiksha-backend/assets/8510258/201b18b0-e1ef-416d-be0c-ca12484b0cd9)