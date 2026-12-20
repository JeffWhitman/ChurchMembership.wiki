# Troubleshooting

| Symptom | Likely layer | Fix |
|---------|--------------|-----|
| Login failed for user 'church_app_login' | SQL auth mode | Enable mixed-mode authentication, restart SQL Server service |
| AADSTS50011 redirect URI mismatch | Entra registration | Add the exact redirect URI under Authentication, Web platform. Do not type into the search filter box |
| Access Denied after sign-in | App Roles | Assign Admin/Editor/Viewer in Enterprise applications, Users and groups |
| Sign out returns 405 | Sign-out link | Identity.Web SignOut is GET-only; use a GET link, not a POST form |
| Signed out but bounced back in | SSO redirect | Do not set postLogoutRedirectUri to an authorized page |
| Workflow: running scripts is disabled | Execution policy | `Set-ExecutionPolicy RemoteSigned -Scope CurrentUser` |
| Runner config shows no questions | PowerShell ISE | Use plain Command Prompt; ISE hides interactive prompts |
| Health check HTTP 0, site loads in browser | PowerShell 302 handling | Use curl.exe to read the status code |
| 500.30 / 500.31 from IIS | App startup | Check Hosting Bundle installed and appsettings.Production.json present in the IIS folder |
| Push does nothing | Runner offline | Start run.cmd as Administrator; queued jobs run |
| NuGet vulnerability warnings | Package versions | Update to latest patch; check transitive packages too |

Method: one stage at a time, verify each, and let the log name the
failing layer. Fix that layer only.
