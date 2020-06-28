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
* ## Submit Questionnaire
  * Description: This API is used to upload the responses of a user
  * Request : 
    * URL : BaseUrl + /question/answer
    * Method : POST
    * Role : ADMIN
    * Body : <br>
      `{'type': 'answers', 'username': 'username@gmail.com', 'list': [{'questionId': 1, 'answer': 'Answer1'}, {'questionId': 2, 'answer': 'Answer2'}, {'questionId': 3, 'answer': 'Answer1'},...]}`
  * Response
    * 200 OK
    * 400 Bad Request
    * 401 Unauthorized
* ## Get answers of other users for guessing
  * Description : This API is used to fetch all answers, except for the current user
  * Request : 
    * URL : BaseUrl + /question/answer
    * Method : POST
    * Query Parameter : 
      * username: username
  * Response : 
    * 200 OK : <br>
     `{
    "type": "answersList",
    "percentageCompletion": 33.333333333333336,
    "list":
    [
        {
            "type": "answers",
            "id": 1,
            "status": "CORRECT | INCORRECT | UNATTEMPTED",
            "answer": "",
            "retriesLeft": 2,
            "list": [
                {"type":"questionIdAnswer","questionId":1,"answer":"Answer 1","tag":"Fictional Character"},
                {"type":"questionIdAnswer","questionId":2,"answer":"Answer 2","tag":"Thief Scenario"},
                {"type":"questionIdAnswer","questionId":3,"answer":"Answer 3","tag":"Favourite Pastime"},...
            ]
         },...
    ]
    }`
    * 400 Bad Request
      * INVALID_DATA_ACCESS
* ## Validate answer attempt
  * Description : This API is used to validate an answer attempt
  * Request : 
    * URL : BaseUrl + /question/answer/submit
    * Method : POST
    * Request : <br>
      The guessId passed in this body is the same as the id in the previous API <br>
      `{"username":"abc@gmail.com","guessId":4,"answer":"cde@gmail.com"}` 
    * Response :
      * 200 OK <br>
        `{"type":"answerAttempt","username":"abc@gmail.com","guessId":4,"status":"INCORRECT","answer":"cde@gmail.com","retriesLeft":2}` <br>
        `{"type":"answerAttempt","username":"abc@gmail.com","guessId":4,"status":"CORRECT","answer":"cde@gmail.com","retriesLeft":1}`
      * 400 Bad Request <br>
        `{"errorId":4000,"errorCode":"MAX_ATTEMPTS_EXHAUSTED","message":"Max attempts exhausted!"}` <br>
        `{"errorId":2001,"errorCode":"INVALID_ARGUMENTS","message":"Invalid guess id"}` <br>
        `{"errorId":2002,"errorCode":"INVALID_DATA_ACCESS","message":"Invalid Data Access, this incident will be reported"}` <br>
        `{"errorId":2002,"errorCode":"INVALID_DATA_ACCESS","message":"Data Invalid"}` <br>
* ## Get Game Completion Status
  * Description : This API is used to get the game completion status of a user
  * Request : 
    * URL : BaseUrl + /game/status
    * Method : GET
  * Response : <br>
    `{"type":"gameStatusInfo","username":"abc@gmail.com","percentageCompletion":0.0,"status":"NOT_STARTED | IN_PROGRESS | COMPLETED"}` 