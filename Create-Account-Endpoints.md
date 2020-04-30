| **Title**            | Send cid for activation code |
|----------------------|------------------------------|
| **URL**              | `/whitelist/activate_cid`    |
| **Method**           | **POST**                     |
| **Data Params**      | `{"cid": "abcdef"}`          |
| **Success Code**     | **Code:** 202                |
| **Success Response** | `ACTIVATION_CODE_ADDED`      |
| **Description**      | Creates an activation code and emails it to the Chalmers mail of the cid if the user has been whitelisted as a member of the IT section, or manually. |

| **Title**            | Create Account       |
|----------------------|----------------------|
| **URL**              | `/users/create`      |
| **Method**           | **POST**             |
| **Success Code**     | **Code:** 202        |
| **Success Response** | `USER_CREATED`       |
| **Description**      | Creates a new ITUser, if the provided cid corresponds to the provided Code in the database. |

**Example Request:**
``` yaml
{
"code": "1234",
"password": "password",
"nick": "nickname",
"firstName": "Adam",
"lastname": "Kovic",
"email": "adam@student.chalmers.se",
"userAgreement": true,
"acceptanceYear": 2016,
"whitelist": {
    "id": "45af82cc-a39a-45f7-93f7-d4ee626fdc72",
    "cid": "adam"
    }
}
```