| **Title**            | Get users                                                |
|----------------------|----------------------------------------------------------|
| **URL**              | `/users`                                                 |
| **Method**           | **GET**                                                  |
| **URL Parameters**   | None                                                     |
| **Success Response** | **Code:** 200  **Content:** `[{"nick": "Portals"....}]`  |

| **Title**            | Create user                                                                                                                                                                       |
|----------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **URL**              | `/users`                                                                                                                                                                          |
| **Method**           | **POST**                                                                                                                                                                          |
| **URL Parameters**   | None                                                                                                                                                                              |
| **Data Params**      | <code> {   code: "AEBJKIWL",   password: "password123",   nick: "Portals",   firstName: "Sven",   lastName: "Svensson",   "userAgreement": true,   acceptanceYear: 2018 } </code> |
| **Success Response** | **Code:** 200  **Content:** `[{"nick": "Portals"....}]`                                                                                                                           |