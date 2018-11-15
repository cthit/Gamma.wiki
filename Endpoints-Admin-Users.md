| **Title**            | Add user                     |
|----------------------|------------------------------|
| **Explanation**      | Admin Adds a User            |
| **URL**              | `/admin/users`               |
| **Method**           | **POST**                     |
| **Data Params**      | <code> {   cid:"abcde",  password: "password123",   nick: "Portals",   firstName: "Sven",   lastName: "Svensson", email:"abcde@student.chalmers.it"  "userAgreement": true,   acceptanceYear: 2018 } </code> |
| **Success Response** | **Code:** 202    

| **Title**            | Get all users                |
|----------------------|------------------------------|
| **URL**              | `/admin/users`               |
| **Method**           | **GET**                      |
| **URL Parameters**   | None                         |
| **Success Response** | **Code:** 200  **Content:** `[{"nick": "Portals"....}]`    


| **Title**            | Edit a User                                |
|----------------------|------------------------------              |
| **URL**              | `/admin/users/{id}`                        |
| **Method**           | **PUT**                                    |
| **URL Parameters**   | id: "126e2a5-bce2-40f5-aa7e-e5018cc5174e"  |
| **Success Response** | **Code:** 202  **Content:** "USER_EDITED"    


| **Title**            | Delete a User                              |
|----------------------|------------------------------              |
| **URL**              | `/admin/users/{id}`                        |
| **Method**           | **DELETE**                                 |
| **URL Parameters**   | id: "126e2a5-bce2-40f5-aa7e-e5018cc5174e"  |
| **Success Response** | **Code:** 202  **Content:** "USER_DELETED"    


| **Title**            | Change password                            |
|----------------------|------------------------------              |
| **Explanation**      | Admin changes a Users password             |
| **URL**              | `/admin/users/{id}/change_password`        |
| **Method**           | **PUT**                                    |
| **URL Parameters**   | id: "126e2a5-bce2-40f5-aa7e-e5018cc5174e"  |
| **Success Response** | **Code:** 202  **Content:** "PASSWORD_CHANGED"    