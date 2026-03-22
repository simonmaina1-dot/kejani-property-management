## Key Features
# Authentication
Register/Login (Landlord & Tenant)
Session management

# Property Management
Add property
Edit/Delete property

# Tenant Management
Add tenants
Assign tenants to properties

# Rent Tracking
Monthly rent amount
Due dates
Payment status (Paid / Pending)

# Dashboard
Total income
Pending payments
Tenant list

# Database Design (SQLite)
## Users Table
id
username
email
password
role (landlord/tenant)
## Properties Table
id
name
location
rent_amount
owner_id (FK -> Users)
## Tenants Table
id
name
phone
property_id (FK)
## Payments Table
id
tenant_id (FK)
amount
date_paid
status (paid/pending)

## water-bill Management
1. meter reading tracking (previous and current)
2. water bill calculation
3. water bill payment tracking

# water billing
    cost per unit
    monthly bill per tenant

## COMBINED BILLING
- Shows
    a.rent per house
    b. water bill per house
    c. Total due
