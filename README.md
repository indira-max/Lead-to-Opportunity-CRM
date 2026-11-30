**Salesforce Lead to Opportunity CRM**

## 1. **Project Overview**

This project is a hands-on Salesforce Administration project developed using Sales Cloud. It focuses on managing the sales process, starting from lead creation and qualification through opportunity management and closure.

## 2. Project Environment

The application was developed and tested in a Salesforce Trailhead Playground using Salesforce Lightning Experience.

## 3. Salesforce Features Implemented

### Lead Management

 ## Lead Configuration
 
- Created custom Lead fields, including Product Interest, Budget, and Follow-Up Date.
- Configured Compact Layouts, Dynamic Forms, Actions, and formula fields.

 ## Lead Automation

- Configured Lead Assignment Rules to route leads to queues based on Lead Source.
- Created a Lead Auto-Response Rule to acknowledge incoming leads.
- Created email templates for lead creation and qualification notifications.

## Lead Conversion and Data Management 

- Configured Lead Conversion to convert qualified leads into Accounts, Contacts, and Opportunities.
- Implemented Lead List Views to organize and filter leads.
- Implemented a Lead Scoping Rule.

### Opportunity Management

- Created Enterprise Sales and SMB Sales Opportunity Record Types.
- Configured Sales Processes for different sales categories.
- Implemented an Enterprise Sales Path and SMB Sales Path to guide users through sales stages.
- Configured Validation Rules to enforce business requirements.
- Implemented a Discount Approval Process based on discount percentages.
- Configured Email Automation for opportunity-related processes.
- Created Compact Layouts, Dynamic Forms, and Actions.


### Duplicate Management

- Created Matching Rules for Accounts, Leads, and Contacts.
- Configured Duplicate Rules to identify duplicate records.
- Tested duplicate record identification using matching criteria.

### Security and Access Management

 ## Users and Roles

- Created Salesforce users for the sales team.
- Created a Role Hierarchy consisting of Sales Director, Sales Manager, and Sales Representative.
- Assigned users to their respective roles.
- Configured the organizational reporting structure.(listview, rolehierarcy)

## Profiles and Field-Level Security (FLS)

- Configured a custom Profile for sales users.
- Configured Field-Level Security for Budget and Rating fields on the Lead object.
- Set appropriate field permissions to control field visibility and edit access.
- Configured Rating fields as Read-Only where required.

## Organization-Wide Defaults (OWD)

- Configured OWD for Leads, Accounts, and Opportunities as Private to establish baseline record-level access.

## Sharing Rules

- Configured Opportunity Sharing Rules to extend record access to the appropriate sales users or groups based on sharing criteria.

## Role based Record Visibility

- Configured Role Hierarchy to support record visibility between Sales Representatives, Sales Managers, and Sales Directors.
- Reviewed record access based on organizational roles and sharing settings.


