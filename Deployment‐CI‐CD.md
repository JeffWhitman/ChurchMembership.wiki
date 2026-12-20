# Deployment and CI/CD

Push to `main` and the site updates itself:

1. A **self-hosted GitHub Actions runner** on the target PC picks up
   the job. GitHub's cloud runners cannot reach localhost IIS, so the
   runner lives where IIS lives. One runner per repository.
2. Checkout, set up .NET 10 SDK, restore, build Release.
   A broken build stops here; the running site is never touched.
3. Vulnerability check (visible, non-blocking).
4. Publish to a staging folder.
5. `deploy/Deploy-ToIis.ps1` stops the app pool, mirrors staging into
   the IIS folder with robocopy while preserving
   `appsettings.Production.json` and uploaded staff photos, then
   restarts the pool.
6. Health check requests the site and requires HTTP 200 or 302.
   302 means redirect to Entra sign-in: app up, security on.

## IIS shape

- Site and app pool: `ChurchMembership`, No Managed Code
- Binding: `http://localhost:8080`
- Physical path: `C:\inetpub\ChurchMembership`
- App-pool identity has read/execute on the site and modify on
  `wwwroot\images\staff` for photo uploads
- .NET Hosting Bundle installed (the Hosting Bundle download, not the
  plain x64 runtime, which lacks IIS support)

## Runner notes

- Interactive `run.cmd`, run as Administrator so it can stop and start
  the app pool. Pushes queue while it is closed; nothing breaks.
- Register it from a plain Command Prompt. PowerShell ISE hides the
  interactive configuration prompts.
- One-time: `Set-ExecutionPolicy RemoteSigned -Scope CurrentUser`,
  or workflow script steps fail with "running scripts is disabled."
- The health check uses `curl.exe` because Windows PowerShell 5.1
  throws on a 302 with `-MaximumRedirection 0` and hides the response,
  making a healthy site look dead.
