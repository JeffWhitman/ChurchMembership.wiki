# Database and Security

## Schema as numbered scripts

The schema lives in idempotent, numbered SQL scripts under `sql/`,
run in order:

1. `01_CreateDatabaseAndTable.sql` - database and Members table
2. `02_CreateLoginUserRole.sql` - login, user, role, permissions
3. `03_SeedData.sql` - fictional sample members
4. `04_CreateEventsAndClasses.sql` - events and recurring classes
5. `05_CreateStaff.sql` - staff directory

Numbered idempotent scripts were chosen over a database project:
for a solo project they keep every security step visible and runnable
by hand. Database projects (schema-as-code with dacpacs) shine on
teams; here they would be tooling overhead.

## Least-privilege SQL login

The application does not use Windows authentication and never connects
as sa or db_owner. Instead:

- Login `church_app_login` (server level: gets into the building)
- User `church_app_user` (database level: gets into the office)
- Role `ChurchAppRole` with only SELECT, INSERT, UPDATE, DELETE
  on the application's tables

If the app is ever compromised, the attacker inherits four-table CRUD,
not the whole server. That is least privilege in practice.

SQL Server must have mixed-mode authentication enabled for the SQL
login to work.

## Package hygiene

Direct and transitive NuGet packages are checked for vulnerabilities
(`dotnet list package --vulnerable --include-transitive`) in the
pipeline, and versions are kept on the latest patch release.
