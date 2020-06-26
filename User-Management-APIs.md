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
     * 401 Unauthorized