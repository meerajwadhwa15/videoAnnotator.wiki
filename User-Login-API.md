**User Login**
----

* **URL**

  _{url}/user/signin_

* **Method:**

  `POST`

*  **URL Params**

   None

* **Data Params**

  **Required:**

  `email=[text]`

  `password=[text]`

  **Optional:**

  None

* **Success Response:**
    * **Code:** 200 <br />
      **Content:**
      
      {
      
      `id : 1`
      
      `full_name : John wirk`
    
      `email : johnwirk@gmail.com`
      
        `role : Normal`

      `token: adberadgweqh`

      }

* **Error Response:**

    * **Code:** 400 Bad Request <br />
      **Content:** `{ error : Wrong email or password" }`

* **Sample Call:**

  ```json
    {
      "email" : "john.wick@gmail.com",
      "password": "wqradgav124#asdf"
    }
  ```
