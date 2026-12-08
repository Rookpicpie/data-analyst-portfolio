# Data Dictionary

## employees.csv
- employee_id: Unique employee identifier (expected key)
- employee_name: Employee full name
- department: Business department
- job_title: Employee role
- location: Office location
- joining_date: Employee joining date
- employment_status: Current employment status
- email: Synthetic work email

## assets.csv
- asset_id: Asset identifier (expected unique key; duplicates intentionally present)
- asset_type: Type of IT equipment
- asset_model: Device model
- serial_number: Manufacturer/device serial number
- assigned_employee_id: Employee assigned the asset; blank means unassigned
- purchase_date: Purchase date
- warranty_expiry: Warranty expiry date
- asset_status: Current asset status
- purchase_cost_inr: Purchase cost in INR

## tickets.csv
- ticket_id: Unique support ticket identifier
- employee_id: Employee who raised the ticket
- created_date: Ticket creation date
- issue_category: Support issue category
- issue_description: Short issue description
- priority: Ticket priority
- assigned_team: Team handling the ticket
- ticket_status: Current ticket status
- resolution_hours: Time to resolve in hours; populated for closed tickets

## Known raw-data quality issues
See the project README for the intentionally introduced data-quality issues. These files are synthetic training data.
