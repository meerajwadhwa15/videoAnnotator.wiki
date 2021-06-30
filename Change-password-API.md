**Change password**
----

* **URL**

  _{url}/user/changePassword_

* **Method:**

  `POST`

*  **URL Params**

   None

* **Data Params**

  **Required:**

  `id=[int]`

    `token=[text]`

  `currentPassword=[text]`
  
  `newPassword=[text]`
  
  `matchingPassword=[text]`

  **Optional:**

  None

* **Success Response:**
    * **Code:** 200 <br />
      **Content:** `{id : 1}`

* **Error Response:**

    * **Code:** 400 Bad Request <br />
      **Content:** `{ error : Current password is not correct" }`

* **Sample Call:**

  ```json
    {
      "id" : "1",
      "password": "wqradgav124#asdf",
      "newPassword": "wqradgav124",
      "matchingpassword": "wqradgav124"
    }
  ```
