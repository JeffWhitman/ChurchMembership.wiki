# Architecture

## Layers

- **Controllers** handle HTTP, authorization, and view models only.
- **Services** hold business rules (for example, expanding recurring
  class schedules into occurrences, scoping what each role may do).
- **Repositories** are the only layer that talks to Entity Framework Core.
- **Data** holds the DbContext and entity configurations.
- **Views** are Razor with Bootstrap, jQuery, floating labels, and a
  stained-glass theme.

Keeping data access behind repositories and rules in services means
controllers stay thin and the rules can be tested without a web server.

## Authorization

Microsoft Entra ID via Microsoft.Identity.Web. Three App Roles are
defined in the app registration and assigned in Enterprise applications:

| Role   | View | Create/Edit | Delete | Edit staff |
|--------|------|-------------|--------|------------|
| Viewer | yes  | no          | no     | no         |
| Editor | yes  | yes         | no     | no         |
| Admin  | yes  | yes         | yes    | yes        |

Buttons are hidden without the role, and controllers enforce the same
rules server-side, so direct URLs hit an Access Denied page.
Local development can run in a labeled dev mode (auto-Admin) while
Entra IDs are placeholders; once real IDs are configured, sign-in is
required for everything.

Sign-out uses a GET link (Identity.Web's SignOut action is GET-only)
and lands on Microsoft's signed-out page so SSO does not bounce the
user straight back in.
