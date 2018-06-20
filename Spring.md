Website: https://spring.io/

It's awesome. 

## How the data flows through the project
Every table has a corresponding [[Entity]]. To modify the database directly using these entities, you'll have to use a [[Repository]]. Now, a [[Service]] defines the actual functions which are going to be used on entities, sometimes you shouldn't support everything that Spring Data JPA gives us. [[Service]] sort of helps use know how we can modify one or more entities. [[Controller]] is what receives HTTP requests, and goes to one or more [[Service]] to get or set data. [[Service]] who in turn talks to the [[Repository]], who in their turn talks to one or more [[entities|Entity]]. 

Here's a diagram showing of a dummy request to the Gamma backend might happen: 

![spring diagram](https://www.websequencediagrams.com/cgi-bin/cdraw?lz=Q29udHJvbGxlci0-U2VydmljZTogR2V0IGluZm9ybWF0aW9uIGZyb20gb25lIG9yIG1vcmUgcwAkBgoAKwctPlJlcG9zaXRvcnk6IFVzZXMgdGhlIHIADAkgdG8gdGFsawADBWgAOgZlcgoALAotPlNwcmluZyBFbnRpdHk6IEpQQQBKCgoAEA0AYA5SZXR1cm5zAD4OAIFBCAAVCACBHwkAgWUKOgAxCA&s=earth)