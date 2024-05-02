# Attendance Service Documentation

## Problem Statement

Organizations need a robust system to track and manage the attendance of individuals across various contexts (e.g., events, classes). This system must handle diverse scenarios, ensure accuracy, and support contextual data.

## Approach

To address these needs, we propose a centralized database to record attendance, which accommodates a variety of data points including user details, attendance status, and related metadata. This system will be designed to support scalability and flexibility in terms of different attendance contexts.

## Solution

The solution involves the implementation of a comprehensive attendance management system encapsulated within a microservice architecture. This system will allow for real-time tracking of attendance data, provide insights through analytics, and offer the flexibility to integrate with other systems via APIs.

## DB Design

### Table: Attendance

The `Attendance` table is designed to store attendance records with contextual data and user information. Here is the schema for managing the database:

#### Schema Definition

```sql
CREATE TABLE IF NOT EXISTS public."Attendance"
(
    "attendanceId" uuid NOT NULL DEFAULT gen_random_uuid(),
    attendance character varying NOT NULL,
    remark character varying,
    image character varying,
    "metaData" character varying,
    "syncTime" character varying,
    session character varying,
    "contextId" uuid,
    "contextType" character varying,
    "createdAt" timestamp with time zone DEFAULT now(),
    "updatedAt" timestamp with time zone DEFAULT now(),
    "tenantId" uuid NOT NULL,
    "userId" uuid NOT NULL,
    "attendanceDate" date NOT NULL DEFAULT now(),
    latitude double precision,
    longitude double precision,
    "createdBy" uuid,
    "updatedBy" uuid,
    CONSTRAINT "Attendance_pkey" PRIMARY KEY ("attendanceDate", "userId"),
    CONSTRAINT "Attendance_attendanceId_key" UNIQUE ("attendanceId"),
    CONSTRAINT "Attendance_tenantId_fkey" FOREIGN KEY ("tenantId")
        REFERENCES public."Tenants" ("tenantId") MATCH SIMPLE
        ON UPDATE CASCADE
        ON DELETE CASCADE,
    CONSTRAINT "Attendance_userId_fkey" FOREIGN KEY ("userId")
        REFERENCES public."Users" ("userId") MATCH SIMPLE
        ON UPDATE CASCADE
        ON DELETE CASCADE
)
```

#### Columns and Constraints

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
| createdBy        | uuid                        | ID of the user who created the attendance record        | None                      |

 None                                                | None                                           |
| updatedBy        | uuid                        | ID of the user who last updated the attendance record   | None                      | None                                                | None                                           |

### Indexes

- **Unique Index on attendanceId**: Ensures that each attendance record has a unique identifier.

This design provides a robust framework for tracking attendance effectively across various settings and ensures data integrity and reliability.
```

This revised document is well-structured to explain the problem, approach, solution, and database design in a clear and organized manner.