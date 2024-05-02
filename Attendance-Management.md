# Attendance Service Database Schema

## Table: Attendance

The `Attendance` table is designed to store attendance records with contextual data and user information.

### Schema Definition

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
