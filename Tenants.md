# Tenant Management System

## Problem Statement

Each Tenant potentially used for different programs. The system must handle tenant-specific configurations. Moreover, each tenant has associated relationships with users, cohorts, fields, and roles within the system. This integration is crucial for maintaining a cohesive system architecture where all components are consistently synchronised and effectively managed.


### Development Plan
- **API Integration**: Develop APIs that manage CRUD operations on the tenants table.

## Description
The `Tenants` table stores information about tenants in the system.

## DB Design

| Name         | Data Type                    | Constraints          | Description                                  |
|--------------|------------------------------|----------------------|----------------------------------------------|
| tenant_id    | uuid                         | PRIMARY KEY          | Unique identifier for the tenant.            |
| name         | varchar(255)                 | UNIQUE, NOT NULL     | The name of the tenant.                      |
| domain       | varchar(255)                 | UNIQUE, NOT NULL     | The domain associated with the tenant.       |
| created_at   | timestamp with time zone     | NOT NULL, DEFAULT    | The date and time the tenant was created.    |
| updated_at   | timestamp with time zone     | NOT NULL, DEFAULT    | The date and time the tenant was last updated. |
| params       | JSONB                        |                      | Handle tenant-specific configurations.       |