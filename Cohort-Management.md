# Cohort Management

## Problem Statement
The system requires a mechanism to manage cohorts, which are groups of users with different contexts, and track the members within each cohort. Additionally, it needs to maintain a record of the roles assigned to each user within a cohort.

## Approach
We will design and implement a database schema to store information about cohorts and their members. This schema will include tables for cohorts and cohort members. The database design will be optimized for efficient querying and management of cohort-related data.

## Solution
- **Cohort Table:** This table will store information about cohorts, including their unique identifiers, names, types, creation timestamps, and other relevant metadata.
- **Cohort Members Table:** This table will maintain records of cohort memberships, specifying the association between users and cohorts, along with timestamps for creation and updates.

### DB Design

#### Cohort Table

| Column Name           | Data Type         | Description                                              |
|-----------------------|-------------------|----------------------------------------------------------|
| cohortId              | UUID              | Primary key                                              |
| name                  | VARCHAR           | Name of the cohort                                       |
| type                  | VARCHAR           | Type of the cohort                                       |
| createdAt             | TIMESTAMP         | Timestamp indicating when the cohort was created         |
| updatedAt             | TIMESTAMP         | Timestamp indicating when the cohort was last updated    |
| attendanceCaptureImage| BOOLEAN           | Indicates whether attendance capture images are enabled  |
| parentId              | VARCHAR           | ID of the parent cohort (if any)                         |
| image                 | VARCHAR           | Path to an image associated with the cohort              |
| referenceId           | VARCHAR           | Reference ID for the cohort                               |
| metadata              | VARCHAR           | Additional metadata related to the cohort                |
| tenantId              | UUID              | Foreign key referencing the Tenants table                |
| programId             | VARCHAR           | ID of the program associated with the cohort             |
| createdBy             | UUID              | ID of the user who created the cohort                    |
| updatedBy             | UUID              | ID of the user who last updated the cohort               |
| status                | BOOLEAN           | Indicates whether the cohort is active or not            |

#### Cohort Members Table

| Column Name           | Data Type         | Description                                               |
|-----------------------|-------------------|-----------------------------------------------------------|
| cohortMembershipId    | UUID              | Primary key                                               |
| createdAt             | DATE              | Date when the membership was created                      |
| updatedAt             | DATE              | Date when the membership was last updated                 |
| cohortId              | UUID              | Foreign key referencing the Cohort table                  |
| userId                | UUID              | Foreign key referencing the Users table                   |
| createdBy             | UUID              | ID of the user who created the membership                 |
| updatedBy             | UUID              | ID of the user who last updated the membership            |

This design will allow for efficient management of cohorts and their members, providing a robust solution for organizing and tracking users within different contexts.

[Cohort Management](https://github.com/tekdi/shiksha-backend/wiki/Cohort-Management)

[Generic Field Entity with FieldValues](https://github.com/tekdi/shiksha-backend/wiki/Generic-Field-Entity-with-FieldValues)

[Tenants](https://github.com/tekdi/shiksha-backend/wiki/Tenants)

![ER Final 2](https://github.com/tekdi/shiksha-backend/assets/8510258/59429a9c-a8d9-4391-893c-19bb3ba563f1)

