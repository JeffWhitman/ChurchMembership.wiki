# Secrets

Rule: **code is copied, secrets are placed.** Nothing real is ever
committed to this repository. `appsettings.json` holds placeholders.

## Where real values live

| Environment | Location |
|-------------|----------|
| Development | .NET User Secrets (outside the project folder) |
| Local IIS (Production) | `appsettings.Production.json` in the IIS folder only |
| Future | Azure Key Vault, read via the app's Entra identity |

## Development setup

```
dotnet user-secrets init
dotnet user-secrets set "ConnectionStrings:ChurchMembershipDb" "Server=localhost;Database=ChurchMembershipDb;User Id=church_app_login;Password=YOUR-PASSWORD;Encrypt=True;TrustServerCertificate=True;"
dotnet user-secrets set "AzureAd:TenantId" "your-tenant-id"
dotnet user-secrets set "AzureAd:ClientId" "your-client-id"
```

User Secrets override `appsettings.json` in Development, so the app
runs with real values while the committed file shows placeholders.

## Deploying to another machine

Secrets do not travel with the code. On the new machine:

1. Run the SQL scripts, then `ALTER LOGIN` to a password for that machine.
2. Create `appsettings.Production.json` in that machine's IIS folder.
3. Add that machine's redirect URI to the Entra app registration.
4. For development there, repeat the User Secrets commands.

A secret that ever enters git history is compromised forever, even if
deleted later. Placeholders in the repo prevent that entire class of
accident.
