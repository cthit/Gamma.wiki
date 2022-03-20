The backend is built using Java and Spring. We use Postgres as the database. 

# Why Java?
Yes.

# Exceptions 
* RuntimeException if it's something that you should not be wrong with. For example, a supergroup for a group.
* Exception if it's something a user has provided that can be wrong. For example, a name for a group that is already used. 

# Versions
Some entities, such as users or groups, have a `version`. 
This is to make sure that a stale object cannot be used when updating. 
If two separate users have opened a given group, and one of them updates the name, for example.
Then, when the other user tries to update, say the group type, a `StaleDomainObjectException` will be thrown, indicating that the user needs to get the updated group before updating the group type. 

# Authentication
There are five different ways of authenticating. 

* `UsernamePasswordAuthenticationToken`

Set when a user is authenticating with a cid and password. The principal that follows is an `InternalPrincipal`. This is used for interacting with the frontend. Note that we're using Spring Security's implementation of `UserDetails` called `User` (not to be confused with `GammaUser`). This is changed into `UserPrincipal` with `UpdateUserPrincipalFilter`. `User` is what's being saved in the session. Note that authorities are always null for `User`, and they are loaded in with the filter.
* `JwtAuthenticationToken`

Set when a user is authenticating with a client by OAuth2. It's *only* used in `UserInfoMapper` and never saved as a principal.
* `ApiAuthenticationToken`

Set when a service is using the API. The principal is `ApiPrincipal`.

When bootstrap is run, this authentication is set to `LocalRunnerPrincipal`.