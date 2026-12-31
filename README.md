# ServiceNow Employee Data 2 — Automated Employee Onboarding Application

An automated employee data management and onboarding application built on the **ServiceNow** platform using a custom standard table (`u_employee_data_2`), dynamic client-side validation, UI policies, server-side Business Rules, Record Producers, and Role-Based Access Controls (ACLs).

---

## Project Overview

The **Employee Data 2** application streamlines the HR and IT onboarding workflow by centralizing new-hire data, validating contact details in real time, auto-generating unique Employee IDs, and automatically creating IT provisioning tasks whenever a new hire requires a laptop.

> **Architecture Note:** All scripts and configurations were migrated from an initial remote table prototype to a standard ServiceNow database table (`u_employee_data_2`) to ensure reliable record persistence, native Business Rule execution, and full ACL support.

---

## Repository Structure

```text
servicenow-employee-data-2/
├── README.md
├── .gitignore
├── docs/
│   ├── table_schema.md
│   ├── ui_policy_and_record_producer.md
│   └── acl_security_matrix.md
└── scripts/
    ├── client_scripts/
    │   └── validate_email_onchange.js
    └── business_rules/
        ├── before_insert_generate_emp_id.js
        └── after_insert_laptop_provisioning.js
```

---

## Key Features & Platform Components

| Component | Name / Target | Purpose |
| :--- | :--- | :--- |
| **Custom Table** | `Employee Data 2` (`u_employee_data_2`) | Standard database table storing 8 core onboarding fields. |
| **Client Script** | `Validate Employee Email` (`onChange`) | Validates corporate/standard email format in real time on the form. |
| **UI Policy** | `Toggle Laptop Model Field` | Dynamically shows and enforces `u_laptop_model` as mandatory when `u_laptop_required` is checked. |
| **Before Business Rule** | `Auto-Generate Employee ID & Status` | Generates a sequential `EMP-XXXX` ID and defaults `u_onboarding_status` to `Pending` before insert. |
| **After Business Rule** | `Trigger IT Laptop Provisioning` | Automatically creates an IT provisioning task when `u_laptop_required` is `true`. |
| **Record Producer** | `New Employee Onboarding Request` | Self-service portal form mapped directly to `u_employee_data_2`. |
| **ACLs** | `u_employee_data_2.*` | Enforces role-based read, write, create, and delete permissions. |

---

## Quick Setup in a ServiceNow PDI

1. **Create the Table:** Navigate to **System Definition → Tables**, create `Employee Data 2` (`u_employee_data_2`), and add the 8 fields defined in [`docs/table_schema.md`](docs/table_schema.md).
2. **Add Client Script:** Navigate to **System Definition → Client Scripts**, create an `onChange` script on `u_email`, and paste [`scripts/client_scripts/validate_email_onchange.js`](scripts/client_scripts/validate_email_onchange.js).
3. **Configure UI Policy:** Follow [`docs/ui_policy_and_record_producer.md`](docs/ui_policy_and_record_producer.md) to set up the dynamic Laptop Model visibility/mandatory rule and Record Producer.
4. **Add Business Rules:** Navigate to **System Definition → Business Rules** and create the **Before Insert** and **After Insert/Update** rules using the files in `scripts/business_rules/`.
5. **Apply ACLs:** Elevate to `security_admin` and configure the table/field ACLs documented in [`docs/acl_security_matrix.md`](docs/acl_security_matrix.md).

---

## Contributors

* **Ebenezer Podili**
* **M. Yathin Siddhartha**
* **Ch. Surya**
* **Shashank**
* **Khalid**
