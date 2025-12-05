# companyLogin Documentation

## Overview

`companyLogin` is the main class of the companyAzureLogin NuGet package. It provides a unified interface for Azure AD authentication and Microsoft Graph API integration across both console applications and ASP.NET Core web applications.

## Features

- **Dual-Context Support**: Works seamlessly in both console apps and web applications
- **Microsoft Graph Integration**: Pre-configured Graph clients for user-scoped and app-only operations
- **Token Management**: Handles token acquisition, caching, and renewal automatically
- **Email Sending**: Built-in methods for sending emails via Microsoft Graph API
- **Azure SDK Integration**: Provides `TokenCredential` objects for use with Azure SDKs

## Installation

```bash
dotnet add package companyAzureLogin
```

## Configuration

The class relies on `BaseCredsRetriever` to load Azure AD configuration. Ensure your application runs in an environment with access to the encrypted Tenant ID and Client ID.

### `LoadSettingsForIdentityAuthentication()`

Helper method that automatically loads Azure AD settings from `BaseCredsRetriever` and configures `MicrosoftIdentityOptions`. Supports optional parameter overrides for multi-tenant or testing scenarios.

```csharp
// Basic usage
.AddMicrosoftIdentityWebApp(BaseCredsRetriever.LoadSettingsForIdentityAuthentication())

// With overrides
.AddMicrosoftIdentityWebApp(
    BaseCredsRetriever.LoadSettingsForIdentityAuthentication(
        overwriteTenantId: "different-tenant-id"))
```

## Constructors

### Console Application

```csharp
public companyLogin(bool forceLoginRightNow = true, bool logToConsole = true)
```

Initiates interactive browser-based authentication, caches tokens locally, and automatically finds an available localhost port for OAuth redirect.

### Web Application

```csharp
public companyLogin(GraphServiceClient userGraph, ITokenAcquisition tokenAcquisition, 
    IHttpContextAccessor httpContextAccessor, ILogger<companyLogin>? logger)
```

Called by the DI container. Not used directly in application code.

## Key Properties

- **`UserGraph`**: Microsoft Graph client for user-scoped operations
- **`AppGraph`**: Microsoft Graph client for app-only operations (requires client secret)
- **`LoggedInUser`**: Currently authenticated user's profile
- **`Creds`**: Access to underlying credentials retriever

## Key Methods

### `GetTokenCredentialForApp()`

Returns a `TokenCredential` for app-only authentication, compatible with Azure SDKs.

```csharp
TokenCredential token = login.GetTokenCredentialForApp();
```

### `GetTokenCredentialForUserAsync()`

Returns a `TokenCredential` for user-scoped authentication in web applications.

```csharp
TokenCredential token = await login.GetTokenCredentialForUserAsync();
```

### `SendMailAsUserAsync(Message message, string fromEmail, bool saveToSent)`

Sends email using app-only permissions on behalf of a specified user.

```csharp
await login.SendMailAsUserAsync(message, "sender@company-fuel.co.uk");
```

### `SendMailAsCurrentUserAsync(Message message, bool saveToSent)`

Sends email as the currently authenticated user.

```csharp
await login.SendMailAsCurrentUserAsync(message);
```

## Usage Examples

### Console Application

```csharp
using companyAzureLogin;
using Azure.Core;

// Initialize with interactive login
companyLogin login = new companyLogin(true);

// Get app-only token credential for Azure services
TokenCredential token = login.GetTokenCredentialForApp();

// Use with company Database (companyAzureDataAccess package)
TradingContext context = companyDatabase.GetContext<TradingContext>(token);

// Access Microsoft Graph
var user = login.LoggedInUser;
Console.WriteLine($"Authenticated as: {user.DisplayName}");
```

### ASP.NET Core Web Application

#### Program.cs Configuration

```csharp
using Microsoft.AspNetCore.Authentication.OpenIdConnect;
using Microsoft.Identity.Web;
using companyAzureLogin;

var builder = WebApplication.CreateBuilder(args);

builder.Services
    .AddAuthentication(OpenIdConnectDefaults.AuthenticationScheme)
    .AddMicrosoftIdentityWebApp(BaseCredsRetriever.LoadSettingsForIdentityAuthentication())
    .EnableTokenAcquisitionToCallDownstreamApi(new[] { "User.Read" })
    .AddDistributedTokenCaches()
    .AddMicrosoftGraph()
    .AddcompanyLogin()
    .SetcompanyDbConnectionObjectAsSingleton(token =>
        companyCredentials.GetBasePostgresqlcreds(token));

builder.Services.AddcompanyRedisConnection(keyPrefix: "YourAppName");
builder.Services.RegisterDbContext<TradingContext>(companyDatabaseName.trading.ToString());

var app = builder.Build();
app.UseAuthentication();
app.UseAuthorization();
app.Run();
```

#### Controller Usage

```csharp
[Authorize]
[ApiController]
[Route("api/[controller]")]
public class EmailController : ControllerBase
{
    private readonly companyLogin _login;

    public EmailController(companyLogin login) => _login = login;

    [HttpPost("send")]
    public async Task<IActionResult> SendEmail([FromBody] EmailRequest request)
    {
        var message = new Message
        {
            Subject = request.Subject,
            Body = new ItemBody { ContentType = BodyType.Html, Content = request.Body },
            ToRecipients = request.Recipients.Select(r => new Recipient
            {
                EmailAddress = new EmailAddress { Address = r }
            }).ToList()
        };

        await _login.SendMailAsCurrentUserAsync(message);
        return Ok("Email sent successfully");
    }

    [HttpGet("profile")]
    public async Task<IActionResult> GetProfile()
    {
        var user = await _login.UserGraph.Me.GetAsync();
        return Ok(new { user.DisplayName, user.Mail, user.JobTitle });
    }
}
```

## Token Caching

**Console Apps**: Tokens cached in local application data folder (`msalcache.bin`)

**Web Apps**: Managed by Microsoft Identity Web via `.AddDistributedTokenCaches()` and `.AddcompanyRedisConnection()`

## Required Permissions

**User-Scoped**: `User.Read`, `Mail.Send`

**App-Only**: `User.Read.All`, `Mail.Send`

## Migration Notes

**Deprecated methods** (use alternatives):
- `TokenCredentialAsync()` → `GetTokenCredentialForUserAsync()`
- `SendMailAsync()` → `SendMailAsUserAsync()` or `SendMailAsCurrentUserAsync()`

## Best Practices

1. Use dependency injection in web applications
2. Handle token expiration with try-catch blocks
3. Use app-only flows for background services
4. Use user-scoped flows for user-context operations
5. Enable logging for troubleshooting
