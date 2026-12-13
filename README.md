# Hartek CNF Management Portal

Responsive web app / installable PWA starter. All application files are in this one folder (no subdirectories).

## Included
- Five tabs: Dashboard, CNF Generated, CNF Preparation, Closed CNFs, All Projects.
- Responsive mobile layout and PWA manifest.
- CNF workbook-inspired fields and line-item calculations (existing vs amended qty/rate, ex-works values and variation).
- Supply and Service approval route generation, conditional Engineering/BD review, optional DGM Projects, CEO threshold escalation and SCM closure.
- Approval/rejection comments, approval history, PO details and supporting-file metadata.
- Project Head-only project creation control with server-side password verification.
- Email notification endpoint, ready for SMTP configuration.

## Run locally
Requires Node.js 18+.

```bash
npm install
npm start
```
Open http://localhost:3000. Browser data for CNFs is stored in localStorage in that browser.

## Configure email
Set environment variables before starting the server:

```bash
SMTP_HOST=smtp.yourcompany.com
SMTP_PORT=587
SMTP_SECURE=false
SMTP_USER=your-mailbox@yourcompany.com
SMTP_PASS=your-mailbox-password
MAIL_FROM=CNF Portal <your-mailbox@yourcompany.com>
PROJECT_HEAD_PASSWORD=use-a-long-unique-secret
npm start
```
Use your organization's approved SMTP relay / credentials. Never commit credentials to GitHub.

The notification endpoint is `/api/notify`. It sends a message when the frontend submits, routes, rejects or closes a CNF, if SMTP is configured.

## Important production items
This package is a working prototype, not a production-ready multi-user approval system. Before deployment:
1. Add organization SSO / server-side user authentication and role authorization for every approval action. The role selector is a workflow preview and is not an identity check.
2. Move CNF records and projects from browser localStorage to a database with audit logs, backups and concurrency controls. The included server persists only project names.
3. Implement a server-side 48-hour reminder scheduler using persisted pending-approval timestamps and the actual assigned approver email. The prototype records timestamps but does not run a durable reminder job.
4. Upload documents to private object storage; this prototype stores attachment names and sizes only, not file bytes.
5. Configure email templates, approver directory, escalation rules, HTTPS, secrets management and audit retention.
6. Test routing against the approved Hartek delegation-of-authority matrix before production.

## Workflow interpretation
The stated service workflow lists Construction Manager, Construction Head, Project Head and BU Head, then CEO when applicable. It also says to move a CNF to SCM after Level 4 or Level 5. These statements conflict. This prototype preserves the full listed approval chain through Project Head / BU Head / conditional CEO, then routes to SCM for closure. Confirm whether SCM should instead receive service CNFs immediately after Construction Manager or Construction Head approval.
