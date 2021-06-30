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
