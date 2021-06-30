**Reset password**
----

* **URL**

  _{url}/user/resetPassword_

* **Method:**

  `POST`

*  **URL Params**

   None

* **Data Params**

  **Required:**

  `email=[text]`

  **Optional:**

  None

* **Success Response:**
    * **Code:** 200 <br />
      **Content:** `{}`

* **Error Response:**

    * **Code:** 404 Not Found <br />
      **Content:** `{ error : Email not found" }`

* **Sample Call:**

  ```json
    {
      "email": "johnwick@gmail.com"
    }
  ```

**Update password**
----

* **URL**

  _{url}/user/updatePassword_

* **Method:**

  `POST`

*  **URL Params**

   None

* **Data Params**

  **Required:**
  
    `token=[text]`

    `password=[text]`

    `matchingPassword=[text]`

  **Optional:**

  None

* **Success Response:**
    * **Code:** 200 <br />
      **Content:** `{}`

* **Error Response:**

    * **Code:** 400 Bad Request <br />
      **Content:** `{ error : Token error" }`

* **Sample Call:**

  ```json
    {
      "email": "johnwick@gmail.com"
    }
  ```
