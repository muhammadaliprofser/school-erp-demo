# School & College Management ERP — Demo by Muhammad Ali

## Live demo (front-end)
GitHub Pages demo: public school/college website + Super Admin, Student, Parent, Teacher, Accountant, Librarian, Transport Manager, HR Manager and Exam Controller portals in one app. CRUD for students, teachers, parents, admissions, attendance, exams/results, fees, library, transport, hostel, HR/payroll, inventory, LMS courses, homework and notices. Data is saved in the browser (localStorage) so changes survive refresh. Search, status filter, pagination, CSV export, print fee voucher/result card/summary, charts, dark/light mode.

Demo logins (filled automatically on the login screen): admin/admin123, student/student123, parent/parent123, teacher/teacher123, accounts/accounts123, library/library123, transport/transport123, hr/hr123, exams/exams123.

**Honest note:** GitHub Pages is static hosting. Node.js/PostgreSQL cannot run there, so the live demo is a front-end demonstration with sample data. No real payment, SMS, WhatsApp, GPS or biometric integration is claimed in the demo.

## Backend code (for the real client system)
`backend/` contains a Node.js + Express API structure: JWT authentication, role + permission middleware, allow-listed generic CRUD controllers, rate limiting, Helmet and CORS. `database/schema.sql` is the PostgreSQL schema with foreign keys, checks and indexes. Copy `.env.example` to `.env` on the server and fill real values there — never commit `.env`.

### Run locally
1. Create a PostgreSQL database and run `psql "$DATABASE_URL" -f database/schema.sql`.
2. `cp .env.example .env` and set DATABASE_URL and a long random JWT_SECRET.
3. `npm install && npm start` — API on http://localhost:4000, health check at /api/health.

### Real deployment needs
Server/VPS or cloud hosting for Node + PostgreSQL, domain + HTTPS, the school's own email/SMS/WhatsApp/payment credentials for those integrations, backup schedule, and admin account setup with a strong password.

Design ideas used from the installed skill packs (3D/motion/UI/UX): magnetic buttons, scroll progress, reveal animations, tilt and spotlight cards, mega menu, radial quick actions, toast stack, skeleton loading, bento grid, dark mode. Original code, no repository code copied or run.
