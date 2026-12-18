# HA HR | Human Resources Management

**PHP · MySQL · Arabic-first · Multi-branch HR prototype**

A native PHP human resources portfolio project for centralized employee administration, attendance and workforce workflows. The existing repository name `hr` is retained to preserve links and history.

[العربية](README.ar.md) · [Security](SECURITY.md) · [Contributing](CONTRIBUTING.md) · [Legacy guides](docs/README.md)

> **Development prototype — not production-ready.** This is an early source snapshot. Its modules and database schema demonstrate intended workflows, but authentication, authorization, database compatibility, file handling, payroll and exports need end-to-end verification and hardening before any real employee data is used.

## Business scope

| Workflow | Current source coverage |
| --- | --- |
| Organization | Branch records and branch-level employee management |
| Employees | Employee listing, create/edit/delete flows and profiles |
| Attendance | Manual entry, attendance reports and CSV-oriented ZKTeco import |
| Scheduling and leave | Shift definitions/assignment and leave records |
| Payroll | Base salary, rewards and penalties, payroll calculation and report/export endpoints |
| Operations | Task management, notifications and basic dashboard KPIs |
| Documents | Employee document metadata and upload/download workflows |
| Administration | Login, logout, permission management pages and employee/attendance/salary JSON endpoints |

The modules above are represented in code; not all are verified operational. The attendance importer reads CSV-like data exported from a device, not a live biometric device integration. Payroll export code is an early implementation, not validated Excel/PDF output or statutory payroll compliance.

## Architecture

The project uses page-based PHP modules rather than a unified MVC framework. Database scripts describe an HR relational schema.

| Path | Purpose |
| --- | --- |
| `config/` | Database connection and application constants |
| `includes/` | Shared header, footer and session check |
| `admin/` | Administration and permission screens |
| `branches/`, `employees/` | Organization and employee records |
| `attendance/`, `shifts/`, `leaves/` | Workforce time and scheduling |
| `salaries/`, `rewards/`, `penalties/` | Payroll-related records |
| `tasks/`, `notifications/`, `documents/` | Employee operations |
| `dashboard/`, `api/` | Basic KPIs and JSON endpoints |
| `installer/schema.sql` | Initial schema proposal |
| `docs/` | Historical developer/user guides; verify against source |

## Development setup

Use an isolated local or staging environment with PHP 8.x, PDO MySQL, MySQL/MariaDB and a web server. The current snapshot contains mixed database-driver usage and references to assets and export dependencies that are not included; resolve these before expecting all screens to work.

1. Clone the repository into an isolated development directory; never use real staff records during evaluation.
2. Create a dedicated empty development database and inspect `installer/schema.sql`. Review the installer and schema in staging; do not expose the installer over the public internet.
3. Review `config/db.php` and `config/constants.php`. Move deployment values to private environment configuration and use a least-privilege database account. Do not use a privileged/root account or empty password for a deployment.
4. Establish a verified administrative setup flow with a locally generated password hash. There is no supported default administrative login in this public documentation.
5. Restore reviewed static assets and determine the dependencies for reports; restrict uploads to private storage. Complete the security work below before publishing an instance.

## Quality checklist / roadmap

- Unify the PDO data-access path, validate schema and migration compatibility, and add parameterized queries and input validation consistently.
- Implement a consistent login/session/role model and review all page and API authorization checks.
- Require CSRF protection for state changes and safe file handling and access controls.
- Verify attendance import, shifts, leave, payroll totals, exports and Arabic PDF output with synthetic fixtures.
- Restore missing frontend/export dependencies; add reproducible installation, CI, automated tests and audit-event history.
- Confirm browser behavior, accessibility, responsive layout and privacy requirements before real use.

No CI workflow or standalone automated test suite is present in this source snapshot. The existing user/developer guides describe intended features and may not match every current code path.

## Privacy and project status

HR and payroll contain highly confidential employee information. Never publish real employee data, salaries, uploaded documents, database exports, access credentials or biometric records. Report issues privately using [SECURITY.md](SECURITY.md).

This is a public source snapshot for review; no open-source license has been granted.

## Related HA projects

- [HA Metals](https://github.com/AhmedFarouk/ha-metals) — precious metals market data and API.
- [HA Metals Accounts](https://github.com/AhmedFarouk/ha-metals-accounts) — customer balance ledger.
- [HA WhatsApp Price Publisher](https://github.com/AhmedFarouk/ha-whatsapp-price-publisher) — configurable price update publishing.
