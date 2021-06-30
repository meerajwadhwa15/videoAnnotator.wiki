**Register User**
----
_This API for register user and return the status register successful or not_

* **URL**

  _{url}/user/signup_

* **Method:**

  `POST`

*  **URL Params**
   
    None

* **Data Params**

  **Required:**

    `fullName=[text]`
  
    `email=[text]`

    `password=[text]`

    `matchingPassword=[text]`

  **Optional:**

    None

* **Success Response:**
    * **Code:** 200 <br />
      **Content:** `{ id : 12 }`

* **Error Response:**

    * **Code:** 400 Bad Request <br />
      **Content:** `{ error : "Email already existed" }`

  OR

    * **Code:** 422 UNPROCESSABLE ENTRY <br />
      **Content:** `{ error : "Email Invalid" }`

* **Sample Call:**

  ```json
    {
      "fullName" : "Jonh Wick",
      "email" : "john.wick@gmail.com",
      "password": "wqradgav124#asdf",
      "matchingPassword": "wqradgav124#asdf"
    }
  ```