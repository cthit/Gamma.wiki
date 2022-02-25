The backend is built using Java and Spring. We use Postgres as the database. 

# Why Java?
There are multiple reasons why Java was chosen. 
Here are some, in no particular order: 

* IT students learn Java in their first year, which makes it easier for new digIT to work with such an important application as Gamma. 
They don't have the hurdle of learning a new language AND a massive framework at the same time. 
* Spring is an excellent framework, which fitted the requirements of Gamma quite well. 
The question that some have though is why not use Kotlin? See the last point. 
* digIT '18, who created v1.0 of Gamma, felt comfortable with Java at the time. 
They felt they didn't want to focus on learning a new language. 
They wanted to develop Gamma as fast as possible since the last two account solutions were in dire of a replacement. 
Instability and incompatibility were often the keywords used when describing the last two account solutions. 

# Exceptions 
* RuntimeException if it's something that you should not be wrong with. For example, a supergroup for a group.
* Exception if it's something a user has provided that can be wrong. For example, a name for a group that is already used. 

# Versions
Some entities, such as users or groups, have a `version`. 
This is to make sure that a stale object cannot be used when updating. 
If two separate users have opened a given group, and one of them updates the name for example.
Then, when the other user tries to update say the group type, a `StaleDomainObjectException` will be thrown, indicating that the user needs to get the updated group before updating the group type. 

# Authentication
There are five different ways of authenticating. 

* `UsernamePasswordAuthenticationToken`

Set when a user is authenticating with cid and password. The principal that follows is an `InternalPrincipal`. This is used for interacting with the frontend.
* `JwtAuthenticationToken`

Set when a user is authenticating with a client by OAuth2. The principal that follows is an `ExternalPrincipal`. 
* `ApiAuthenticationToken`

Set when a service is using the API. The principal is either `ApiPrincipal` or `ClientApiPrincipal` if the `ApiKey` is connected to a `Client`.
* `BootstrapAuthentication`

When bootstrap is run, this authentication is set. 
 