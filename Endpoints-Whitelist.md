| **Title**            | Send cid for activation code |
|----------------------|------------------------------|
| **URL**              | `/whitelist/activate_cid`    |
| **Method**           | **POST**                     |
| **Data Params**      | `{"cid": "abcdef"}`          |
| **Success Response** | **Code:** 200                |
| **Description**      | Creates an activation code and emails it to the Chalmers mail of the cid if the user has been whitelisted as a member of the IT section, or manually. |

| **Title**            | Add cid to whitelist |
|----------------------|----------------------|
| **URL**              | `/whitelist/add`         |
| **Method**           | **POST**             |
| **Data Params**      | `{"cid": "abcdef"}`  |
| **Success Response** | **Code:** 200        |