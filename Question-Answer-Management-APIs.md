# v1 APIs
  BaseUrl : 'http://localhost:8081'
* ## Add Question
  * Description: This API is used to add question
  * Request
    * URL : BaseUrl + /question
    * Method : POST
    * Role : ADMIN
    * Body:<br>
    `{"questionType":"DESCRIPTIVE","question":"Favourite pastime at office" ,"tag" :"Pastime"}`
       <br> OR <br>
    `{"questionType":"MCQ","question":"It's a rainy night, there's no electricity and you're home all by yourself, suddenly you remember the morning news telling you about a serial killer roaming around.You hear the door knock you see through the eye piece and you see a masked man, what would you do?😲","tag":"Thief Scenario","options":["Call the police","Try to escape from the back door","Try to find a weapon","Hide somewhere"],"hasOtherOption":0}`
  * Response : 
    * 200 OK
    * 401 Unauthorized
    * 400 Bad Request
* ## Get Questions
  * Description: This API is used to fetch questions from DB
  * Request : 
    * URL : BaseUrl + /question
    * Method : GET
  * Response : 
    * 200 OK
      * Body : <br>
      `{ 'type' : 'questionList', 'list' : [ {'type' : 'question', ... }, ... ] } ` <br>
       Refer to add question request body 
    * 401 Unauthorized