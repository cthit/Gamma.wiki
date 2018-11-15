| **Title**            | Add An Authority                                          |
|----------------------|-----------------------------------------------------------|
| **Description**        | Uses a reference to a Post, a Group and an AuthorityLevel |
| **URL**              | `/admin/authorization`                                    |
| **Method**           | **POST**                                                  |
| **Data Params**      | <code> {"post": "126e2a5-bce2-40f5-aa7e-e5018cc5174e", "group":"126e2a5-bce2-40f5-aa7e-e5018cc5174e", "authority":"126e2a5-bce2-40f5-aa7e-e5018cc5174e"  </code> |
| **Success Response** | **Code:** 200 **Content:** AUTHORITY_ADDED

| **Title**            | Get An Authority                                          |
|----------------------|-----------------------------------------------------------|
| **URL**              | `/admin/authorization/{id}`                               |
| **Method**           | **GET**                                                   |
| **URL Parameters**   | id: "126e2a5-bce2-40f5-aa7e-e5018cc5174e"                 |
| **Success Response** | **Code:** 202 **Content:** `{"FKITGroup":"digIT", "Post":"Ledamot", "Internal_id":"126e2a5-bce2-40f5-aa7e-e5018cc5174e", "AuthorityLevel":"126e2a5-bce2-40f5-aa7e-e5018cc5174e"}` 

| **Title**            | Get All Authorities                                       |
|----------------------|-----------------------------------------------------------|
| **URL**              | `/admin/authorization`                                    |
| **Method**           | **GET**                                                   |
| **Success Response** | **Code:** 202 **Content:** `[{"FKITGroup":"digIT", "Post":"Ledamot", "Internal_id":"126e2a5-bce2-40f5-aa7e-e5018cc5174e", "AuthorityLevel":"126e2a5-bce2-40f5-aa7e-e5018cc5174e"}]` 


| **Title**            | Get all Users Who has a specified authority                |
|----------------------|-----------------------------------------------------------|
| **Comment**          | Uses the ID of an AuthorizationLevel object               | 
| **URL**              | `/admin/authorization/user_authorities/{authorityLevel}`  |
| **Method**           | **GET**                                                   |
| **URL Parameters**   | id: "126e2a5-bce2-40f5-aa7e-e5018cc5174e"                 |
| **Success Response** | **Code:** 202  **Content:** [{"nick": "Portals"....}]



| **Title**            | Add an Authority Level                                    |
|----------------------|-----------------------------------------------------------|
| **Comment**          | Uses the ID of an AuthorizationLevel object               | 
| **URL**              | `/admin/authorization/level`                              |
| **Method**           | **POST**                                                  |
| **Data Params**      | <code> `"authorizationLevel":"admin"` <code>              |
| **Success Response** | **Code:** 200  **Content:** "AUTHORITY_LEVEL_ADDED"




