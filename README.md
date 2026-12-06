 #Cloud Backup Guardian

**Automated Secure Backup & Recovery System**

A project by **Krishankant**

---

## About

Cloud Backup Guardian is an automated system that copies servers, databases and laptops to encrypted, tamper-proof cloud storage on a schedule, verifies every copy, and restores data on demand.

It targets the common reasons backups fail:

- Backups depend on someone remembering to run them.
- Copies can be reached and encrypted or deleted by an attacker or a mistake.
- Backups are never test-restored, so the first restore happens during an outage.
- Retention is unmanaged.

## Key features

| Area | What it does |
| --- | --- |
| Scheduling | Hourly, daily or weekly policies per source, with retries and automatic expiry |
| Encryption | AES-256 on the source machine, TLS 1.3 in transit, optional customer-managed keys |
| Immutability | Write-once retention locks so copies cannot be edited or deleted early |
| Verification | SHA-256 checksums on every copy and scheduled test restores |
| Recovery | Restore files, whole systems or databases to a chosen point in time, in place or to a new location |
| Access and audit | Roles, multi-factor sign-in, two-person approval for deletes, exportable audit log |

The design follows the 3-2-1 rule: three copies, two kinds of storage, one copy off-site and locked.

## Website prototype

The prototype has eight linked pages:

| Page | Purpose |
| --- | --- |
| Home | Features, how it works, recovery, security, plans and FAQ |
| Sign up | Free-trial form with validation |
| Log in | Sign-in form with validation |
| Dashboard | Run, pause, resume and remove backup policies, create a policy, start a restore, read the activity log |
| Contact | Sales and support form |
| Help center | Searchable, filterable articles |
| System status | Health-check button and sample incident toggle |
| About | Mission and principles |

## Important notes

- This is a **front-end prototype**. Backups, encryption, storage and restores are **simulated on sample data**.
- Sign-up, log-in and contact forms are demonstrations. They store and send nothing.
- The dashboard keeps its sample data in the browser's local storage. "Reset sample data" restores the defaults.
- Pricing and contact emails are placeholders: `[YOUR PRICE]`, `[YOUR SALES EMAIL]`, `[YOUR SUPPORT EMAIL]`.

## Documentation

The full project report is in this repository: `Cloud Backup Guardian Project Report.pdf` (add the exported PDF here).

## Future scope

- Build the backup agent and scheduler for servers, databases and laptops.
- Connect real encrypted, immutable storage and key management.
- Add real accounts, roles and multi-factor sign-in.
- Automate monthly test restores and send alerts to email and chat.
- Export audit logs to external monitoring tools.

## Author

**Krishankant**
B.Tech Computer Engineering, Roll no. 25UGCEN171L
Shri Vishwakarma Skill University, Dudhola
