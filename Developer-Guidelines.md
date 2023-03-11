Here are a few guidelines when working on this project ranging from technical to methodical guidelines:

# Definition of Done (Github Issues)
The Definition of Done (DoD) has to be fulfilled when the issue wants to receive the status DONE.

## General
- All acceptance criteria in the description are fulfilled
- The code is merged to the main branch OR the GitHub WIKI is updated

## Documentation
- All relevant documentation is updated
  - Document should always be updated when noted in the Issue
- Issues regarding ONLY documentation have to be closed via a comment stating the changes made to the wiki

## Review & testing
- Code changes done on the main-branch have to be done via a pull request
- Reviewer HAS to be someone other then the main contributor of the incoming branch

## Closing an Issue
- An issue will be closed at the end of the sprint review when
  - The majority of the developers say the quality is good AND the stakeholder doesn't have any problems with it
- This means issues should only be closed during the sprint review


# GIT
## Code Changes
When a developer makes new changes to the codebase a new branch should be used and merged via a PR that is linked with the fitting issue.
naming for branches should be: _feature/issuenumber-shorttitle => Example: feature/6-backend-setup_

# Backend

## Local Development Installation
1. Install .NET 7 & Visual Studio 2022
2. Install RavenDB (https://ravendb.net/learn/inside-ravendb-book/reader/4.0/2-zero-to-ravendb#setting-ravendb-on-your-machine)
3. Change RavenDB port to 6969 (currently our connection string for local development)

## Creating API Endpoints
Base the implementation of new endpoints on the structure of existing endpoints.

Look at this dummy sample of an endpoint returning a user profile from ravenDb:

```
using Microsoft.AspNetCore.Mvc;
using Raven.Client.Documents;

namespace Backend.Controllers { 

    [ApiController]
    [Route("[controller]")]
    public class UserProfileController : ControllerBase
    {

        private readonly ILogger<UserProfileController> _logger;
        private readonly IDocumentStore _store;

        public UserProfileController(ILogger<UserProfileController> logger)
        {
            _logger = logger;
            // read ravendb store via lazy loading
            _store = DocumentStoreHolder.Store;
        }


        [HttpGet(Name = "GetCurrentUserProfile")]
        public DefaultReturn<UserProfile, DefaultError> Get(string guid)
        {
            _logger.LogDebug("UserProfile GET requesed");
            UserProfile? data = null;

            // get session for raven db
            using (var session = _store.OpenSession())
            {
                // use linq or rql to load Userprofile
                data= session.Query<UserProfile>().Where(x => x.InternalGuid == guid).FirstOrDefault();
            }
            
            var error = new DefaultError();
            if (data == null)
            {
                error.ErrorCode = "10";
                error.ErrorText = $"Userporfile with ID {guid} not found";
            }

            return new DefaultReturn<UserProfile, DefaultError>()
            {
                Data = data,
                Error = error,
                Success = data == null ? false : true // only return sucessfull if userprofile was found
            };
        }
    }
}
```

The following points are important to follow:
- Try using DefaultReturn when possible as the return type. With generics

```
using System.Collections.Generic;
using System.Text.Json.Serialization;

[Serializable]
public class DefaultReturn<TData, TError>
{
    public bool Success { get; set; } = false;

    public TData? Data { get; set; }

    public TError? Error { get; set; }
}
```

- DefaultReturn can be adjusted to the matched entity that needs to be returned. In this example, the data ("JSON") that should be returned is UserProfile.

```
using System.Collections.Generic;
using System.Text.Json.Serialization;

[Serializable]
public class UserProfile
{
    public string DisplayName { get; set; } = "";

    public string Token { get; set; } = "";

    public string ImageUrl { get; set; } = "";

    [JsonIgnore]
    public string InternalGuid { get; set; } = "";

}
```

- Same goes for the second generic parameter for DefaultReturn, which describes the ErrorData. For most cases, the default entity of DefaultError can be used, which contains an error code and an error text

```using System.Collections.Generic;
using System.Text.Json.Serialization;

[Serializable]
public class DefaultError
{
    public string ErrorCode { get; set; }  = "";
    public string ErrorText { get; set; } = "";`

}
```

# Frontend

## Local Development Installation
1. Install Node 16.15.1
2. Run npm install in react-client folder
3. npm start to run application (make sure port is 3000 for development)

Use the existing api.ts helper class to write API calls. For most use cases the helper method fetchWithDefaults can be used for fast and correctly handling of API calls.

Important to note:
- Keep api.types.ts up to date. When backend has a new return data type then the interface should also be available as typescript interface. We want to avoid using any as a API data type
```
export interface IApiData{
    // extend when new endpoint is defined 
    data: string | IUserProfile; 
}
```

- Default Value is strucucted the same as in the backend
```
export interface IDefaultReturn {
    success: boolean;
    data: IApiData | undefined;
    error: IError;
}
```

