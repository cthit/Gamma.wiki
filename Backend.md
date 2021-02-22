The backend is built using [[Java|Why Java?]] and [[Spring]]. We use [[Postgres]] as the database. 

# Gamma's Java Style guide

## Folder structure

This is the folder structure for a given part of the domain, e.g. `User` or `Group`. You would replace the general name of `Entity` with a given name.

```
├─controller
|   ├── response
|   |    └── EntityAddedResponse.java
|   ├── request
|   |    └── AddEntityRequest.java
|   ├── EntityController.java
|   └── EntityAdminController.java
├─data
|   ├── db
|   |    ├── Entity.java
|   |    └── EntityRepository.java
|   └── dto
|        └── EntityDTO.java
└──service
    ├── exception
    |    └── EntityNotFoundException.java
    ├── EntityFinder.java
    └── EntityService.java
```

## Naming conventions

If you read the folder structure above, you'll get a general sense of how the naming works, but there are some cases that need some more explanation.

### Requests
Generally, when working with any kind of Entity, you would build up a requests name with the following blocks:
* `Create` / `Update` / `Delete`
* The name of the entity, e.g. `User` or `Group`
* `Request`

Some examples following this method would be:
* `CreateUserRequest`
* `UpdateGroupRequest`
* `DeleteClientRequest`

There are some cases where you would need to differentiate between an admin request and a non-admin request. In that case, you would add "Admin" after the second step like this:
* `CreateUserAdminRequest`
* `UpdateGroupAdminRequest`
* `DeleteClientAdminRequest`

### Responses
There will be more responses objects to keep track of than requests. For a given Entity, here's how to build up those names:

If there's a successful `GET` request, start with either:
* `Get` / `GetAll`

Followed by the Entity's name in singular, e.g.:
* `User` / `Group` / `Client`

Sometimes however there might be needed to add a word or two before or after the Entity's name to for example describe a filter or a subpart of the Entity. Examples of this are:
* `ActiveGroup`
* `RestrictedUser`
* `UserWithGroups`

If there wasn't a successful `GET`, **a single one** of these actions is needed to describe the action properly. Note that the examples below are not all possible actions, but they should cover a majority.
* `Added`
* `Created`
* `Deleted`
* `Update`
* `NotFound`
* `AlreadyExists`
* `Expired`

Always ended by:
* `Response`

If you're returning an accepted response that doesn't contain any data, such as when you've updated a user you must extend `SuccessResponse`. When you're returning a 4** or 5** error, your response class must extend `ErrorResponse`. If you follow the naming conventions, then messages will look hella fly. For example, `UserEditedResponse` will return a message of `USER_EDITED`.

### Exceptions
Works basically the same as Responses but without the `GET` part.

