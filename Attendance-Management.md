# Attendance Service Database Schema

## Table: Attendance

The `Attendance` table is designed to store attendance records with contextual data and user information.

### Schema Definition

Certainly! I'll integrate the constraints and indexes into the column table in the Markdown document to provide a consolidated view of the schema information. This will make it easier to understand the relationships and uniqueness enforced on each column.

Here’s the updated GitHub wiki page:

```markdown
# Attendance Service Database Schema

## Table: Attendance

The `Attendance` table is designed to store attendance records with contextual data and user information.

### Schema Definition


### Columns

| Column Name      | Data Type                   | Description                                             | Default Value             | Constraints                                          | Indexes                                        |
|------------------|-----------------------------|---------------------------------------------------------|---------------------------|-----------------------------------------------------|------------------------------------------------|
| attendanceId     | uuid                        | Unique identifier for the attendance record             | gen_random_uuid()         | Unique, Part of Foreign Key                         | Unique Index on `attendanceId`                |
| attendance       | character varying           | Status of attendance (e.g., 'present', 'absent')        | None                      | None                                                | None                                           |
| remark           | character varying           | Optional remarks about the attendance record            | None                      | None                                                | None                                           |
| image            | character varying           | Optional field to store image data or references        | None                      | None                                                | None                                           |
| metaData         | character varying           | Additional metadata for the attendance record           | None                      | None                                                | None                                           |
| syncTime         | character varying           | The synchronization time of the record                  | None                      | None                                                | None                                           |
| session          | character varying           | A session identifier related to the attendance          | None                      | None                                                | None                                           |
| contextId        | uuid                        | Context ID associated with the attendance               | None                      | None                                                | None                                           |
| contextType      | character varying           | Type of context (e.g., 'class', 'event')                | None                      | None                                                | None                                           |
| createdAt        | timestamp with time zone    | Timestamp when the record was created                   | now()                     | None                                                | None                                           |
| updatedAt        | timestamp with time zone    | Timestamp when the record was last updated              | now()                     | None                                                | None                                           |
| tenantId         | uuid                        | Tenant's ID, foreign key                                | None                      | Foreign Key referencing `Tenants` table             | None                                           |
| userId           | uuid                        | User's ID marked for attendance, foreign key            | None                      | Foreign Key referencing `Users` table, Part of PK   | None                                           |
| attendanceDate   | date                        | Date of attendance, part of primary key                 | now()                     | Part of Primary Key                                 | None                                           |
| latitude         | double precision            | Geographical latitude where the attendance was recorded | None                      | None                                                | None                                           |
| longitude        | double precision            | Geographical longitude where the attendance was recorded| None                      | None                                                | None                                           |
| createdBy        | uuid                        | ID of the user who created the attendance record        | None                      | None                                                | None                                           |
| updatedBy        | uuid                        | ID of the user who last updated the attendance record   | None                      | None                                                | None                                           |


- **Unique Index on attendanceId**: Ensures that each attendance record has a unique identifier.

This schema provides a comprehensive system for tracking and managing attendance with flexibility for various contexts and

 user scenarios.
```

This version integrates the constraint and index information directly into the column table for a clear, consolidated overview of the schema characteristics.