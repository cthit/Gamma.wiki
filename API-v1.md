# `/api/v1`

**Please note that you'll need** `/api/v1` **before each URI**! So for example `GET /api/v1/groups` 

The easiest and most up-to-date way to get information about the API is to find the method that's called inside the controller for the request you want to make. There you can see what the request body will be if necessary as well as see how the return is designed.

Please note that admins and services with an api-key can access what under **Admin**.

## Activation code

**Admin**

| Method   | URI                             | Controller                           | Description                              |
|----------|---------------------------------|--------------------------------------|------------------------------------------|
| `GET`    | `/admin/activation_codes`       | `ActivationCodeAdminController.java` | Get all current activation codes         |
| `DELETE` | `/admin/activation_codes/{cid}` | `ActivationCodeAdminController.java` | Delete an activation code by a given cid |

## Api key

**Admin**

| Method   | URI                    | Controller                   | Description                          |
|----------|------------------------|------------------------------|--------------------------------------|
| `GET`    | `/admin/api_keys`      | `ApiKeyAdminController.java` | Get information about all api keys   |
| `DELETE` | `/admin/api_keys/{id}` | `ApiKeyAdminController.java` | Delete api key                       |

## Authority

**Admin**

| Method   | URI                | Request params                                 | Controller                      | Description         |
|----------|--------------------|------------------------------------------------|---------------------------------|---------------------|
| `GET`    | `/admin/authority` |                                                | `AuthorityAdminController.java` | Get all authorities |
| `POST`   | `/admin/authority` |                                                | `AuthorityAdminController.java` | Add authority       |
| `DELETE` | `/admin/authority` | {superGroupId}, {postId}, {authorityLevelName} | `AuthorityAdminController.java` | Get all authorities |

## Authority level

**Admin**

| Method   | URI                   | Controller                           | Description                                             |
|----------|-----------------------|--------------------------------------|---------------------------------------------------------|
| `GET`    | `/admin/level`        | `AuthorityLevelAdminController.java` | Get all authority levels                                |
| `POST`   | `/admin/level`        | `AuthorityLevelAdminController.java` | Add an authority level                                  |
| `GET`    | `/admin/level/{name}` | `AuthorityLevelAdminController.java` | Get all authorities with the given authority level name |
| `DELETE` | `/admin/level/{name}` | `AuthorityLevelAdminController.java` | Delete the given authority level name                   |

## Client

**Admin**

| Method   | URI                         | Controller                   | Description               |
|----------|-----------------------------|------------------------------|---------------------------|
| `GET`    | `/admin/clients`            | `ClientAdminController.java` | Get all clients           |
| `POST`   | `/admin/clients`            | `ClientAdminController.java` | Add a client              |
| `PUT`    | `/admin/clients/{clientId}` | `ClientAdminController.java` | Edit client by clientId   |
| `DELETE` | `/admin/clients/{clientId}` | `ClientAdminController.java` | Delete client by clientId |

## Group

**Signed in**

| Method | URI                     | Controller                     | Description                                   |
|--------|-------------------------|--------------------------------|-----------------------------------------------|
| `GET`  | `/groups/{id}`          | `GroupController.java`         | Get group                                     |
| `GET`  | `/groups/minified`      | `GroupMinifiedController.java` | Get all groups                                |

**Admin** 

| Method | URI                    | Controller                  | Description                             |
|--------|------------------------|-----------------------------|-----------------------------------------|
| `GET`  | `/admin/groups`        | `GroupAdminController.java` | Get all groups                          |
| `GET`  | `/admin/groups/active` | `GroupAdminController.java` | Get all groups that's active            |
| `POST`  | `/admin/groups` | `GroupAdminController.java` | Add new group |
| `PUT`  | `/admin/groups/{id}` | `GroupAdminController.java` | Edit group |
| `DELETE`  | `/admin/groups/{id}` | `GroupAdminController.java` | Delete group |

## Membership

**Signed-in**

| Method | URI                         | Controller                  | Description            |
|--------|-----------------------------|-----------------------------|------------------------|
| `GET`  | `/groups/{groupId}/members` | `MembershipController.java` | Get members of a group |

**Admin**

| Method   | URI                               | Request params     | Controller                       | Description                     |
|----------|-----------------------------------|--------------------|----------------------------------|---------------------------------|
| `POST`   | `/admin/groups/{groupId}/members` |                    | `MembershipAdminController.java` | Add user with post to group     |
| `PUT`    | `/admin/groups/{groupId}/members` | {userId}, {postId} | `MembershipAdminController.java` | Edit unofficialName             |
| `DELETE` | `/admin/groups/{groupId}/members` | {userId}, {postId} | `MembershipAdminController.java` | Remove user and post from group |

## Password reset

**Non signed in**

| Method | URI                            | Controller                         | Description                  |
|--------|--------------------------------|------------------------------------|------------------------------|
| `POST` | `/users/reset_password`        | `UserPasswordResetController.java` | Start password reset process |
| `PUT`  | `/users/reset_password/finish` | `UserPasswordResetController.java` | Finish password reset        |

## Post

**Signed in**

| Method | URI             | Controller            | Description          |
|--------|-----------------|-----------------------|----------------------|
| `GET`  | `/groups/posts` | `PostController.java` | Get post information |

**Admin**

| Method   | URI                              | Controller                 | Description                                     |
|----------|----------------------------------|----------------------------|-------------------------------------------------|
| `POST`   | `/admin/groups/posts`            | `PostAdminController.java` | Add group post                                  |
| `PUT`    | `/admin/groups/posts/{id}`       | `PostAdminController.java` | Edit group post                                 |
| `DELETE` | `/admin/groups/posts/{id}`       | `PostAdminController.java` | Delete group post                               |
| `GET`    | `/admin/groups/posts/{id}/usage` | `PostAdminController.java` | Get which groups are using the given group post |

## Supergroup

**Signed in**
| Method | URI                           | Controller                  | Description                   |
|--------|-------------------------------|-----------------------------|-------------------------------|
| `GET`  | `/superGroups`                | `SuperGroupController.java` | Get all supergroups           |
| `GET`  | `/superGroups/{id}`           | `SuperGroupController.java` | Get specific super group      |
| `GET`  | `/superGroups/{id}/subgroups` | `SuperGroupController.java` | Get subgroups of a supergroup |


**Admin** 

| Method   | URI                       | Controller                       | Description         |
|----------|---------------------------|----------------------------------|---------------------|
| `post`   | `/admin/superGroups`      | `SuperGroupAdminController.java` | Add new supergroup  |
| `put`    | `/admin/superGroups/{id}` | `SuperGroupAdminController.java` | Update a supergroup |
| `delete` | `/admin/superGroups/{id}` | `SuperGroupAdminController.java` | Delete a supergroup |

## User

**Non signed in**

| Method | URI             | Controller            | Description           |
|--------|-----------------|-----------------------|-----------------------|
| `POST` | `/users/create` | `UserController.java` | New account with code |

**Signed in**

| Method | URI                  | Controller                    | Description                                              |
|--------|----------------------|-------------------------------|----------------------------------------------------------|
| `GET`  | `/users`             | `UserMinifiedController.java` | Get all users with restricted information                |
| `GET`  | `/users/{id}`        | `UserMinifiedController.java` | Get specific user with restricted information and groups |
| `GET`  | `/users/{id}/avatar` | `UserController.java`         | Redirects to avatar URL for user                         |
| `GET`  | `/users/me`          | `MeController.java`           | Get information about signed in user                     |
| `PUT`  | `/users/me`          | `MeController.java`           | Edit signed in user                                      |

**Admin**

| Method   | URI                                 | Controller                 | Description                                     |
|----------|-------------------------------------|----------------------------|-------------------------------------------------|
| `GET`    | `/admin/users`                      | `AdminUserController.java` | Get more information than minified of all users |
| `GET`    | `/admin/users/{id}`                 | `AdminUserController.java` | Get all information about specific user         |
| `PUT`    | `/admin/users/{id}`                 | `AdminUserController.java` | Edit specific user                              |
| `DELETE` | `/admin/users/{id}`                 | `AdminUserController.java` | Delete specific user                            |
| `PUT`    | `/admin/users/{id}/change_password` | `AdminUserController.java` | Change password for a user                      |

## User approval

**Signed in**

| Method | URI                          | Controller                    | Description                                          |
|--------|------------------------------|-------------------------------|------------------------------------------------------|
| `GET`  | `/users/approval`            | `UserApprovalController.java` | Get the clients that the signed in user has approved |
| `GET`  | `/users/approval/{clientId}` | `UserApprovalController.java` | Remove the approval for the given client             |


**Admin**

| Method | URI                                | Controller                         | Description                                      |
|--------|------------------------------------|------------------------------------|--------------------------------------------------|
| `GET`  | `/admin/users/approval/{clientId}` | `UserApprovalAdminController.java` | Get all users that has approved the given client |

## User gdpr training

**Admin**

| Method | URI                    | Controller                     | Description                                                  |
|--------|------------------------|--------------------------------|--------------------------------------------------------------|
| `GET`  | `/admin/gdpr/minified` | `UserGDPRAdminController.java` | Get all users with some information and gdpr training status |
| `PUT`  | `/admin/gdpr/{userId}` | `UserGDPRAdminController.java` | Edit gdpr training status for a given user                   |

## Whitelist

**Non signed in**

| Method | URI                       | Controller                 | Description                                                               |
|--------|---------------------------|----------------------------|---------------------------------------------------------------------------|
| `POST` | `/whitelist/activate_cid` | `WhitelistController.java` | Tries to activate a cid that has been granted access to create an account |

**Admin**

| Method   | URI                            | Controller                      | Description                          |
|----------|--------------------------------|---------------------------------|--------------------------------------|
| `GET`    | `/admin/users/whitelist`       | `WhitelistAdminController.java` | Get all cids that's on the whitelist |
| `POST`   | `/admin/users/whitelist`       | `WhitelistAdminController.java` | Add array of cids to whitelist       |
| `DELETE` | `/admin/users/whitelist/{cid}` | `WhitelistAdminController.java` | Remove given cid from whitelist      |
