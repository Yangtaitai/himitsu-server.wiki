POST /login
-----------------
>Description: login

Request Body

```
{
  "email":"secret@gmail.com",
  "password":"123"
}
```
Response

```
{
  "result":true/false,
  "data":12,      // if result is true, return userid; 
  "err":"ERR_USER_NOT_EXISTS"    //if result is false, return ERR_PASSWORD_WRONG or ERR_CREDENTIAL_NOT_VALID
}
```

GET /users
------------
>Description: return users name, avatar, gender

Response
```
{
  "result":list of users and their basic public information
  "data":[{"username": "Amy",
           "gender":"female",
           "avatar":"avatar_1"
           "description":"Eat,pray,love"
           "publishedSecret":45
           "followers":200,
           "following":230,
           "createdAt":"March-20-2015"},

          {"username":"Mang",
           "gender":"male",
           "avatar":"avatar_10"
           "description":"LOL"
           "publishedSecret":30,
           "followers":300,
           "following":320,
           "createdAt":"April-24-2014"}]
}
```

GET /users/:userId
--------------
>Description: If the userId is user himself, it will return all the relevant information, otherwise return basic info.

Request body
```
{
     "username":"Amy"          
}
```

Response
```
{
  "result": true/false
  "data":{"username":"Amy",        // if the userId is the user itself
          "gender":"female",
          "avatar":"avatar_1",
          "birthday":"03-10-1991",
          "publishedSecret":45,
          "description":"Eat,pray,love"
          "createdAt":"March-20-2015",
          "updatedAt":"April-24-2016",
          "loggedAt":"April-23-2016",
          "followers":200,
          "following":230} 
 
          {"username":"Amy",       // if the userId is not user itself
           "gender":"female",
           "avatar":"avatar_1"
           "description":"Eat,pray,love"
           "publishedSecret":45
           "followers":200,
           "following":230,
           "createdAt":"March-20-2015"}
  
  "err":            
}
```


POST /signup
--------------
>Description: create a user account and return all the setting (include the defaults).

request body
```
{
           "email":"example@abc.com",
           "firstname:"David",
           "lastname":"Toms",
           "username":"Cookie",
           "gender":"male",
           "birthdate":"05-26-2008",
           "password1":"123",
           "password2":"123"
}
```
Response
```
{
            "result": true,
            "data": {
            "password": "08d6c05a21512a79a1dfeb9d2a8f262f",
            "email": "example@abc.com",
            "username": "Cookie",
            "_id": "57210ab55c4395c778a3f284",
            "followers": [],
            "followings": [],
            "publishedSecret": 0,
            "loggedAt": "2016-04-27T18:53:41.152Z",
            "updatedAt": "2016-04-27T18:53:41.152Z",
            "createdAt": "2016-04-27T18:53:41.152Z",
            "gender": "male",           
            "firstname:"David",
            "lastname":"Toms"
}
```

PUT / user/:userId
---------------
>Descrption: update user's personal information except email and name.

request body
```
{
      "password":"123"    //enter password to re-edit personal information
}
```
Response
```
{
    result: false,    //if the user is not logged user itself
    err: "ERR_NOT_ALLOWED"
}
```

```
{

    result: true,   // if the user is itself
    data:
   {
    "_id": "572243a2649138088509a868",
    "password": "0cb988d042a7f28dd5fe2b55b3f5ac7a",
    "email": "indeed@in.com",
    "username": "haha",
    "__v": 0,
    "followers": [],
    "followings": [],
    "publishedSecret": 3,
    "loggedAt": "2016-04-28T17:56:18.681Z",
    "updatedAt": "2016-04-28T17:08:50.392Z",
    "createdAt": "2016-04-28T17:08:50.392Z",
    "gender": "female",
    "lastName": "fan",
    "firstName": "fanfanfan"
     },
    err: null
}

```

DELETE /user:userId 


GET /secrets
------------
>Description: return a list of secret which the isPublic attribute is set to true.

Response
```
{
  "result": true/false
  "data":{
          "content":"Find Jobs",       
          "createdAt":"2016-04-27T17:56:04.554Z",
          "likes": [],
          "images": []},
         {
          "content": "I love LOL",
          "createdAt": "2016-04-27T17:57:04.962Z",
          "likes": [],
          "images": []
         }
  
  "err":            
}
```

POST /secret
------------
>Description: user can create a secret with use._id information

Request body
```
{
   "content":"I love chick burger",
   "isPublic": "true",
   "isAnonymous": "false"
}
```

Response
```
{
    result: true,
    data: {
    "__v": 0,
    "content": "I love chick burger",
    "owner": "572243a2649138088509a868",
    "_id": "572281ebb8f5051c9291fd46",
    "comments": [],
    "updatedAt": "2016-04-28T21:34:35.569Z",
    "isDelete": false,
    "createdAt": "2016-04-28T21:34:35.569Z",
    "forwards": [],
    "likes": [],
    "isPublic": true
  },
  err: null
}
```

DELETE /secrets /:secretId
-------------------
>Description: delete a secret

```
{
   result: true    //if the secret._id is correct, delete successfully
}
```
```
{
   result: false,    // if the secret._id is incorrect
   err: "ERR_DB_ERR
}
```


GET /comments
------------
>Description: return a list of comment and corresponding secretId.

```
{
  result: true,
  data: [
    {
      "_id": "572103251cda9fab76655627",
      "content": "I love it too",
      "secret": "5720fd70b78e669e75070243"
    },
    {
      "_id": "5721066dad02afa477fe142c",
      "content": "I don't love it ",
      "secret": "5720fd70b78e669e75070243"
    }
  ],
  err: null
}

```