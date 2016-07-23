# Getting started


## Install the package
Using the [package manager console](https://docs.nuget.org/consume/package-manager-console) in visual studio run **"Install-Package PaulMiami.AspNetCore.Identity.Authenticator.EntityFrameworkCore"**  
**or**   
By adding the package directly to your ["project.json"](https://docs.microsoft.com/en-us/dotnet/articles/core/deploying/reducing-dependencies) file:
```json
    "dependencies": {
        ...
        "PaulMiami.AspNetCore.Identity.Authenticator.EntityFrameworkCore": "1.0.0"
        ...
     }
```
and run "dotnet restore" in the console.

## Setup Your ApplicationUser model

Instead of inheriting from [IdentityUser](https://docs.asp.net/projects/api/en/latest/autoapi/Microsoft/AspNetCore/Identity/EntityFrameworkCore/IdentityUser/index.html) or [IdentityUser\<TKey\>](https://docs.asp.net/projects/api/en/latest/autoapi/Microsoft/AspNetCore/Identity/EntityFrameworkCore/IdentityUser-TKey/index.html) you "ApplicationUser" class should inherit from "AuthenticatorUser" or "AuthenticatorUser\<TKey\>".

Modify your "ApplicationUser" [DbContext](https://docs.asp.net/projects/api/en/latest/autoapi/Microsoft/AspNetCore/Identity/EntityFrameworkCore/IdentityDbContext/index.html) with the appropriate base class definition.   
Example if your "ApplicationUser" inherits from "AuthenticatorUser":

```csharp
    public class ApplicationDbContext : IdentityDbContext<ApplicationUser, IdentityRole, string>
    {
        ...
    }
```
## Configure the service
 In your ["Startup"](https://docs.asp.net/en/latest/fundamentals/startup.html) class add the "AuthenticatorService" and "AuthenticatorUserStore" in the ["ConfigureServices"](https://docs.asp.net/en/latest/fundamentals/startup.html#the-configureservices-method) method:  
```csharp
    public void ConfigureServices(IServiceCollection services)
    {
        services.AddDbContext<ApplicationDbContext>(options =>
                options.UseSqlite(Configuration.GetConnectionString("DefaultConnection")));

            services.AddIdentity<ApplicationUser, IdentityRole>()
                .AddEntityFrameworkStores<ApplicationDbContext>()
                .AddDefaultTokenProviders()
                .AddAuthenticatorEntityFrameworkStore<ApplicationDbContext>()
                .AddAuthenticator(c =>
                {
                    c.Issuer = "YourCompanyName";
                });

            services.AddMvc();
    }
```
**Note**: call "AddAuthenticatorEntityFrameworkStore" and "AddAuthenticator" always after "AddEntityFrameworkStores", because it is replacing the default [UserStore](https://docs.asp.net/projects/api/en/latest/autoapi/Microsoft/AspNetCore/Identity/EntityFrameworkCore/UserStore/index.html) and [UserManager](https://docs.asp.net/projects/api/en/latest/autoapi/Microsoft/AspNetCore/Identity/UserManager-TUser/index.html).

## Update your database
1. Generate a migration script, run:
```
dotnet ef migrations add Authenticator
```
2. Update your database, run:
```
dotnet ef database update
```

## Use in your Controller

Replace the base [UserManager](https://docs.asp.net/projects/api/en/latest/autoapi/Microsoft/AspNetCore/Identity/UserManager-TUser/index.html) with "AuthenticatorUserManager", it will give you 5 additional methods to deal with managing user's authenticator.

* "GetAuthenticatorEnabledAsync": Checks is the user has an authenticator enabled on his account.
* "GetAuthenticatorParamsAsync": Gets the authenticator parameters for this user.
* "EnableAuthenticatorAsync": Enables the given authenticator for this user (throws if the user already has an authenticator enabled).
* "DisableAuthenticatorAsync": Disables the current authenticator for this user.
* "CreateAuthenticatorAsync": Generate a new authenticator (throws if the user already has an authenticator enabled).

## Examples
* [https://github.com/PaulMiami/Authenticator/tree/master/sample/TestWebApp](https://github.com/PaulMiami/Authenticator/tree/master/sample/TestWebApp) for a simple example of the core library .
* [https://github.com/PaulMiami/Authenticator/tree/develop/sample/TestWebAppIdentity](https://github.com/PaulMiami/Authenticator/tree/develop/sample/TestWebAppIdentity) for an example with [Identity](https://docs.asp.net/en/latest/security/authentication/identity.html) using EntityFramework.