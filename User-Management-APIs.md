# User APIs v1
   BaseUrl: http:localhost:8080
* ## Add User
  * Description: This API is used to add user
  * Request
    * URL : BaseUrl + /user/register
    * Method : POST 
    * Role : ADMIN
    * Body:<br>
          `{
            "type" : "user",<br>
            "username" : "user@user.com",
            "name" : "user1",
            "password" : "password",
            "role" : "ADMIN|USER"
            }
          `
   * Response
     * 200 OK
     * 401 Unauthorized
* ## Authenticate User
* Description: This API is used to authenticate a user using username and password, the authorization token obtained in this request is to be used for subsequent requests
  * Request
    * URL : BaseUrl + /authenticate
    * Method : POST
    * Body : <br>
            `{ "username" : "username", "password" : "password" }`
   * Response
     * 200 OK
       * Headers
         * Authorization: Bearer token
       * Body <br>
         `{"id":3,"username":"abc@gmail.com","name":"Abc ","password":null,"role":"USER","token":"eyJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJhYmNAZ21haWwuY29tIiwiYXV0aG9yaXRpZXMiOlsiUk9MRV9VU0VSIl0sImlhdCI6MTU5MzM0NzgzOSwiZXhwIjoxNTkzMzc2NjM5fQ.ienqU3sr2S0YZUqXwisqwhEWHirECbcXBKmEEGxNKigA3vnFXWJQzA4vr8yvbqjnCpkt32NHNcDXrdVCVTNdmA","tokenExpiryTime":1593376639373}`
     * 401 Unauthorized
* ## Get Users
  * Description : This API is used to fetch the usernames of all users, except for the current user
  * Request : 
    * URL : BaseUrl + /user/users
    * Method: GET
  * Response : <br>
    `{
    "type": "userList",
    "list":
    [
        {
            "type": "user",
            "username": "abc@gmail.com",
            "name": "Abc "
        },
        {
            "type": "user",
            "username": "bcd@gmail.com",
            "name": "Bcd"
        },
        {
            "type": "user",
            "username": "cde@gmail.com",
            "name": "Cde"
        },
        {
            "type": "user",
            "username": "def@gmail.com",
            "name": "Def"
        }
    ]
}`