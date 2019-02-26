# User routes
### create new users
**Type**: POST <br />
**URL**: http://Localhost:8000/api/users/:type <br />
**Prams**: type (type of users you want to create, values: ['student', 'admin', 'company', 'instructor'] )<br />
**Request Body**: <br />
{   "name": String (required) , <br />
    "username": String (required), <br />
    "bio": String (required), <br />
    "password": String (required), <br />
    "email": String (required), <br />
    "photo": String (required), <br />
    "linked_in": String (required), <br />
    "github": String (required)} <br />

**Example**: <br />
{   "name": "hhh", <br />
    "username": "alex", <br />
    "bio": "uoft cs", <br />
    "password": "HelloMoto123", <br />
    "email": "3370sohail@gmail.com", <br />
    "photo": "req.body.photo", <br />
    "linked_in": "req.body.linked_in", <br />
    "github": "req.body.github" }<br />
**Responses**
Response content type: *application/json*

| Response Code|       Description     |
|--------------|:---------------------:|
| 200          |    okay               |
| 405	       |    User already exists|


### create or find new users
**Type**: POST <br />
**URL**: http://Localhost:8000/api/user/createorfind/:type <br />
**Prams**: type (type of users you want to create, values: ['student', 'admin', 'company', 'instructor'] )<br />
**Request Body**: <br />
{   "name": String (required) , <br />
    "username": String (required), <br />
    "bio": String (required), <br />
    "password": String (required), <br />
    "email": String (required), <br />
    "photo": String (required), <br />
    "linked_in": String (required), <br />
    "github": String (required)} <br />

**Example**: <br />
{   "name": "hhh", <br />
    "username": "alex", <br />
    "bio": "uoft cs", <br />
    "password": "HelloMoto123", <br />
    "email": "3370sohail@gmail.com", <br />
    "photo": "req.body.photo", <br />
    "linked_in": "req.body.linked_in", <br />
    "github": "req.body.github" }<br />

**Responses**
Response content type: *application/json*

| Response Code|       Description     |
|--------------|:---------------------:|
| 200          |    okay               |
| 400	       |   Invalid Input|

### update a single usesr
**Type**: POST<br />
**URL**: http://Localhost:8000/api/user/update <br />
**Prams**: None <br />
**Request Body**: <br />
{   "id": Int(required) <br />
    "name": String (required) , <br />
    "bio": String (required), <br />
    "email": String (required), <br />
    "photo": String (required), <br />
    "linked_in": String (required), <br />
    "type": String (required) values: ['student', 'admin', 'company', 'instructor'], <br />
    "github": String (required) }<br />

**Example**: <br />
{   "id": 1 <br />
    "name": "dano", <br />
    "bio": "uoft cs", <br />
    "email": "3370sohail@gmail.com", <br />
    "photo": "req.body.photo", <br />
    "linked_in": "req.body.linked_in", <br />
    "type": "instructor", <br />
    "github": "req.body.github" }<br />
**Expected output**: <br />
{   "name": "dano", <br />
    "bio": "uoft cs", <br />
    "email": "3370sohail@gmail.com", <br />
    "photo": "req.body.photo", <br />
    "linked_in": "req.body.linked_in", <br />
    "type": "instructor", <br />
    "github": "req.body.github" }(200) <br />

**Responses**
Response content type: *application/json*

| Response Code|       Description     |
|--------------|:---------------------:|
| 200          |    okay               |
| 400	       |   Invalid Input|

### get a single user info
**Type**: GET <br />
**URL**: http://Localhost:8000/api/users/:id <br />
**Prams**: id <br />
**Request Body**: None<br />
**Example**: <br />
{   "name": "dano", <br />
    "bio": "uoft cs", <br />
    "email": "3370sohail@gmail.com", <br />
    "photo": "req.body.photo", <br />
    "linked_in": "req.body.linked_in", <br />
    "type": "instructor", <br />
    "github": "req.body.github" } <br />

**Responses**
Response content type: *application/json*

| Response Code|       Description     |
|--------------|:---------------------:|
| 200          |    okay               |
| 404	       |   User Not Found|

### remove a single user
**Type**: POST<br />
**URL**: http://Localhost:8000/api/user/remove<br />
**Prams**: None <br />
**Request Body**: <br />
{   "id": int (required) }<br />

**Example**: <br />
{   "id": 1 }<br />

**Responses**
Response content type: *application/json*

| Response Code|       Description     |
|--------------|:---------------------:|
| 200          |    okay               |
| 404	       |   User Not Found|

# login routes 
 TODO

# project routes
  ### creates a new project 
  Notes: also creates a user association for the user creating the new project
**Type**: POST <br />
**URL**: http://Localhost:8000/api/project<br />
**Prams**: None <br />
**Request Body**: <br />
{   "user_id": int(required) <br />
    "name": String (required) , <br />
    "description": String (required), <br />
    "email": String (required), <br />
    "url": String (required), <br />
    "github": String (required) }<br />

**Example**: <br />
{   "user_id": 1 <br />
    "name": "dano", <br />
    "description": "uoft cs", <br />
    "email": "3370sohail@gmail.com", <br />
    "url": "req.body.photo", <br />
    "github": "req.body.github" }<br />

**Expected output**: <br />
{   "user_id": 1 <br />
    "name": "dano", <br />
    "description": "uoft cs", <br />
    "email": "3370sohail@gmail.com", <br />
    "url": "req.body.photo", <br />
    "github": "req.body.github", <br />
    "project_id": 2, <br />
    "is_admin": true, <br />
    "status": approved, <br />
 }<br />
**Responses**
Response content type: *application/json*

| Response Code|       Description     |
|--------------|:---------------------:|
| default|    successful operation    |


  ### update a project 
**Type**: POST <br />
**URL**: http://Localhost:8000/api/project/:project/update <br />
**Prams**: project( project id ) <br />
**Request Body**: <br />
{   "name": String (required) , <br />
    "description": String (required), <br />
    "email": String (required), <br />
    "url": String (required), <br />
    "github": String (required) }<br />

**Example**: <br />
{   "name": "dano", <br />
    "description": "uoft cs", <br />
    "email": "3370sohail@gmail.com", <br />
    "url": "req.body.photo", <br />
    "github": "req.body.github" }<br />

**Expected output**: <br />
{   "name": "dano", <br />
    "description": "uoft cs", <br />
    "email": "3370sohail@gmail.com", <br />
    "url": "req.body.photo", <br />
    "github": "req.body.github" }<br />

**Responses**
Response content type: *application/json*

| Response Code|       Description     |
|--------------|:---------------------:|
| 200          |    okay               |
| 400	       |   Invalid Input|

  ### update a project status 
**Type**: POST <br />
**URL**: http://Localhost:8000/api/project/:project/:status <br />
**Prams**: project( project id ), status (values: ['approved', 'unapproved', 'rejected']) <br />
**Request Body**: None
**Expected output**: <br />
{   "name": "dano", <br />
    "description": "uoft cs", <br />
    "email": "3370sohail@gmail.com", <br />
    "url": "req.body.photo", <br />
    "status": "approved", <br />
    "github": "req.body.github" }<br />

  ### remove a project
**Type**: POST <br />
**URL**: http://Localhost:8000/api/project/remove<br />
**Prams**: None <br />
**Request Body**: <br />
{"id": int(required) }<br />
**Example**: <br />
{ "id": 3 } <br />

**Responses**
Response content type: *application/json*

| Response Code|       Description     |
|--------------|:---------------------:|
| 200          |    projected deleted|
| 400	       |   Invalid Input|

  ### gets all projects
**Type**: GET <br />
**URL**: http://Localhost:8000/api/projects <br />
**Prams**: None <br />
**Request Body**: <br />
**Example**: <br />
**Expected output**: <br />
[{   "user_id": 1 <br />
    "name": "dano", <br />
    "description": "uoft cs", <br />
    "email": "3370sohail@gmail.com", <br />
    "url": "req.body.photo", <br />
    "github": "req.body.github", <br />
    "project_id": 2, <br />
    "is_admin": true, <br />
    "status": approved, <br />
 }, ........]<br />

**Responses**
Response content type: *application/json*

| Response Code|       Description     |
|--------------|:---------------------:|
| default      |    successful operation |


  ### gets all approved or unapproved projects or rejected
**Type**: GET <br />
**URL**: http://Localhost:8000/api/projects/:approved<br />
**Prams**: approved: ( values ['approved', 'unapproved', 'rejected']) <br />
**Request Body**: <br />
**Example**: <br />
[{   "user_id": 1 <br />
    "name": "dano", <br />
    "description": "uoft cs", <br />
    "email": "3370sohail@gmail.com", <br />
    "url": "req.body.photo", <br />
    "github": "req.body.github", <br />
    "project_id": 2, <br />
    "is_admin": true, <br />
    "status": approved, <br />
 }, ........]<br />

  ### get a single project
**Type**: GET <br />
**URL**: http://Localhost:8000/api/project/:projectId <br />
**Prams**: id <br />
**Request Body** None: <br />
**Example**: <br />
{   "user_id": 1 <br />
    "name": "dano", <br />
    "description": "uoft cs", <br />
    "email": "3370sohail@gmail.com", <br />
    "url": "req.body.photo", <br />
    "github": "req.body.github", <br />
    "project_id": 2, <br />
    "is_admin": true, <br />
    "status": approved, <br />
 }


# user_associations routes 
### add a new user to a project
**Type**: POST<br />
**URL**: http://Localhost:8000/api/user_associations/add <br />
**Prams**: None <br />
**Request Body**: <br />
{   "user_id" : Int(required) <br />
    "project_id" : Int (required)
    "is_admin" : Boolean(required) <br />
    "status": values ['approved', 'unapproved', 'rejected'] }<br />
**Example**: <br />
{   "user_id" :  1 (required) <br />
    "project_id" : 3 (required)
    "is_admin" : True <br />
    "status": "unapproved"} <br />
**Expected output: ** <br />
{   "user_id" :  1 (required) <br />
    "project_id" : 3 (required)
    "is_admin" : True <br />
    "status": "unapproved"} <br />

### get all users associations for a project (equal to getting all users for a project)
**Type**: GET <br />
**URL**: http://Localhost:8000/api/user_associations/project/:project <br />
**Prams**: id <br />
**Request Body**: None <br />
**Example**: <br />
[{   "user_id" :  1 (required) <br />
    "project_id" : 3 (required)
    "is_admin" : True <br />
    "status": "unapproved"}, ...... ] <br />

### get all users for a project that have been approved, unapproved or rejected
**Type**: GET <br />
**URL**: http://Localhost:8000/api/user_associations/project/:project/:status <br />
**Prams**: id, status : values ['approved', 'unapproved', 'rejected'] <br />
**Request Body**: None <br />
**Example**: <br />
[{   "user_id" :  1 (required) <br />
    "project_id" : 3 (required)
    "is_admin" : True <br />
    "status": "unapproved"}, ...... ] <br />

### get all users associations for a User (equal to getting all projects a User is a part off)
**Type**: GET <br />
**URL**: http://Localhost:8000/api/user_associations/user/:user <br />
**Prams**: user id <br />
**Request Body**: None <br />
**Example**: <br />
[{   "user_id" :  1 (required) <br />
    "project_id" : 3 (required)
    "is_admin" : True <br />
    "status": "unapproved"}, ...... ] <br />

### get all users associations a user is not a part (equal to getting all projects a user is not apart of)
**Type**: GET <br />
**URL**: http://Localhost:8000/api/user_associations/user/:user/not <br />
**Prams**: user id <br />
**Request Body**: None <br />
**Example**: <br />
[{   "user_id" :  1 (required) <br />
    "project_id" : 3 (required)
    "is_admin" : True <br />
    "status": "unapproved"}, ...... ] <br />

### update user associations status
**Type**: POST <br />
**URL**: http://Localhost:8000/api/user_associations/update/:status <br />
**Prams**: status ['approved', 'unapproved', 'rejected'] <br />
**Request Body**:
{   "user_id" :  1 (required) <br />
    "project_id" : 3 (required) <br />
    "admin_id" : 3 (is admin of project the project) } <br />
**Expected output**: <br />
{   "user_id" :  1 (required) <br />
    "project_id" : 3 (required) <br />
    "is_admin" : true<br />
    "status": "approved"}<br />

### instructor update user associations status (user THiS)
**Type**: POST <br />
**URL**: http://Localhost:8000/api/user_associations/update/:status <br />
**Prams**: status ['approved', 'unapproved', 'rejected'] <br />
**Request Body**:
{   "user_id" :  1 (required) <br />
    "project_id" : 3 (required)
    "instructor_id" : 3 } <br />
**Expected output**: <br />
{   "user_id" :  2 (required) <br />
    "project_id" : 4 (required) <br />
    "is_admin" : true<br />
    "status": "approved"}<br />

***
