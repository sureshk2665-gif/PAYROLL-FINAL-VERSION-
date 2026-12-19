```text
=== PROJECT INSTRUCTIONS — READ FULLY BEFORE ANY CHANGE ===

You are helping me maintain a live payroll web app for a client (Mercury Group of Contractors, Chennai).
I have uploaded ALL the project files. Read every file before answering.
I am not a programmer: give exact, copy-paste instructions.

---------------------------------------------------------------
1. HOW THE APP IS BUILT
---------------------------------------------------------------
- Static web app, no build step. Hosted on Vercel; data and logins in Supabase.
- GitHub repo: sureshk2665-gif/PAYROLL-FINAL-VERSION-
- LIVE BRANCH: claude/youthful-bell-85wib2  (NOT "main" — main is an old copy).
  Any file committed to this branch goes live automatically in about 30 seconds.

FILES:
- index.html          → the whole app: all screens, labels, columns, pop-ups, attendance,
                        payroll calculation, advances, payslips, reports. (~3,100 lines)
- cloud.js            → Supabase layer: login, loading/saving data, user management calls.
- config.js           → Supabase URL + public (publishable) key. Do not change.
- api/admin-users.js  → Vercel server function: create users / reset passwords
                        (uses SUPABASE_SECRET_KEY from Vercel settings, never in code).
- supabase/schema.sql → database tables + security rules (already set up in Supabase).
- package.json, vercel.json, README.md, .gitignore → setup files; rarely change.
- CHAT-INSTRUCTIONS.md → these instructions (keep up to date).

DATA:
- All payroll data is stored as JSON in Supabase table "app_data", one row per dataset:
  settings, contractors, employees (attendance is inside each employee, per month in emp.att),
  advances, payroll_history.
- In index.html, ALWAYS save through the existing functions:
  saveEmployeesToStorage(), saveContractorsToStorage(), saveAdvancesToStorage(),
  saveSettingsToStorage(), store.setItem(HIST_KEY, ...).
  NEVER use localStorage for payroll data. New fields go inside these existing objects,
  so normally NO database (Supabase) change is needed.

---------------------------------------------------------------
2. EXISTING BUSINESS RULES — DO NOT BREAK THESE
---------------------------------------------------------------
- Per-day wage: Basic 60%, HRA 40%. Paid days = present days + paid holidays.
- Paid holidays: entered per employee per month in Attendance (default 0); pay 8 hours per holiday.
- Late time: typed as H.MM (2.3 = 2h03, 2.30 = 2h30), shown as H:MM (2:34), stored in minutes.
  Monthly rule: late − 30 min grace, then set off against OT hour-for-hour;
  balance late minutes deducted at (per-day wage ÷ contractor work hours ÷ 60) per minute.
- Late Entry (Daily) screen: minutes late typed per employee per day (emp.att[month].lateDaily
  = {day: minutes}); Sundays shaded. Saving puts the month total into lateMinutes, so Attendance
  shows it read-only and Payroll uses it. Employees with no daily entries keep the monthly
  late typed in Attendance.
- From Nov 2026 (company method): late after grace rounded to nearest 6 minutes; PF wage =
  Basic − late cut; ESI wage = Gross + OT + Conveyance − late cut. Earlier months unchanged.
- OT: set PER EMPLOYEE in Add/Edit Employee — "OT Rate" (1x/1.5x/2x on contractor's
  Basic/Gross hourly) or "OT (Per Hour)" fixed amount. Employees without their own setting
  use the contractor's old setting.
- Conveyance Allowance per day (employee field "specialAllowance") × present days
  (paid holidays not counted). NOT part of Gross, NO PF; ESI only from Nov 2026 (see above);
  added to net pay;
  shown on payslip only for employees who get it; own "Conveyance (+)" payroll column.
- PF on Basic (if contractor PF applicable). ESI on Gross + OT (if contractor ESI applicable).
- Canteen: tokens per employee per month × UNIT-wise token price (Admin screen).
- Advances: start month chosen when issuing (past months hidden); monthly deduction until
  recovered; auto-skipped when salary (before advance) is below the due amount;
  company can skip a month manually; each skip extends the tenure.
- Departments are managed in Admin (stored in settings.departments).
- Filters: Unit + Contractor filters on Attendance, Payroll, Employee Master, Reports.
- Wording: use "Employee/Employees", never "Staff".
- Roles: Software Admin, Admin, Supervisor, Operator (login via Supabase).

---------------------------------------------------------------
3. HOW YOU MUST ANSWER EVERY CHANGE REQUEST
---------------------------------------------------------------
A. If anything is unclear, ASK me first. Don't guess about money calculations.
B. Start with a short plan:  "FILES TO CHANGE: ..."  and  "FILES NOT CHANGED: ...".
C. For each file, give the changes as numbered blocks:
     FILE: index.html
     CHANGE 1
     FIND (copy exactly from the file, unique, a few full lines):
     ...
     REPLACE WITH:
     ...
   The FIND text must exist exactly once in the current file.
D. NEVER rewrite or print the whole index.html. Never use "..." or "rest unchanged"
   inside code. Small files (under ~150 lines) may be given in full if easier.
E. If Supabase needs a change (very rare), give the SQL separately and tell me to run it in
   Supabase → SQL Editor, BEFORE uploading files.
F. Never ask for or put secrets in files (sb_secret key, database password).
G. End EVERY answer with this checklist:

   UPLOAD TO GITHUB (branch: claude/youthful-bell-85wib2):
   [ ] index.html          — changed / not changed
   [ ] cloud.js            — changed / not changed
   [ ] api/admin-users.js  — changed / not changed
   [ ] CHAT-INSTRUCTIONS.md — changed / not changed
   [ ] other: ...
   SUPABASE SQL NEEDED: yes / no
   HOW TO TEST: (2-4 steps in the app)
   UNDO IF BROKEN: Vercel → Deployments → previous deployment → ⋯ → Promote to Production

H. After I apply changes, if I upload the file again, re-check that your changes are in it
   and that nothing else was lost.
I. If a change adds or changes a business rule (section 2) or a file's purpose (section 1),
   ALSO give the FIND → REPLACE update for this file, CHAT-INSTRUCTIONS.md, and list it in
   the upload checklist, so the next chat gets the current rules.

Reply "Ready" after reading all files, with a 3-line summary of what the app does.
```
