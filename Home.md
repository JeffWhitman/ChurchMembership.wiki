# Church Membership

A colorful ASP.NET Core MVC application for maintaining a church membership roll, events and recurring classes calendars, and a staff directory with photos.

Built as a hands-on learning project covering repository + service layers, least-privilege SQL Server security, Microsoft Entra ID sign-in with App Roles, GitHub, and CI/CD deployment to local IIS with a self-hosted GitHub Actions runner.

## Features

- Member directory with full CRUD
- Events calendar (month view, multi-day events, list view)
- Recurring classes calendar (weekly, every two weeks, monthly)
- Staff directory with photo upload, Admin-only editing
- Home page with "This week at church" and upcoming events/classes
- Entra ID sign-in required; App Roles Admin / Editor / Viewer
  - Viewer: read-only
  - Editor: create and edit members, events, classes
  - Admin: everything, including delete and staff editing

## Tech stack

- ASP.NET Core MVC, .NET 10, Entity Framework Core
- SQL Server with a least-privilege SQL login (not Windows authentication)
- Microsoft.Identity.Web for Entra ID
- Bootstrap and jQuery, stained-glass theme
- GitHub Actions self-hosted runner deploying to local IIS

## Wiki pages

- [[Architecture]]
- [[Database-and-Security]]
- [[Secrets]]
- [[Deployment-CI-CD]]
- [[Troubleshooting]]

