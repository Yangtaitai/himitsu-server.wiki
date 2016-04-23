#### MongoDB Design

[MongoDB]

### User

|   field  |  type  | 
|----------|--------|
|   _id    |ObjectId|
|firstName| String |
|lastName | String |
|name|String|
|email|String|
|password|String|
|avatar|String|
|gender|String|
|birthday|Date|
|createdAt|Date|
|updatedAt|Date|
|loggedAt|Date|
|publishedSecret|Number|
|followings|[ObjectId]|
|followers|[ObjectId]|


### Secret

|   field  |  type  | 
|----------|--------|
|   _id    |ObjectId|
|owner|ObjectId|
|content|String|
|images|[String]|
|referUsers|[ObjectId]|
|isAnonymous|Boolean|
|isPublic|Boolean|
|likes|[ObjectId]|
|forwards|[ObjectId]|
|createdAt|Date|
|isDelete|Boolean|
|updatedAt|Date|
|comments|[ObjectId]|

### Comment

|   field  |  type  | 
|----------|--------|
|   _id    |ObjectId|
|secret|ObjectId|
|content|String|
|replyTo|ObjectId|
|createdAt|Date|
|isAnonymous|Boolean|
|isDelete|Boolean|
|referUsers|[ObjectId]|