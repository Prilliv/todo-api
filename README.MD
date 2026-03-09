# Todo API

Simple REST API for Todo List built with Node.js and Express.

## Installation

1. Clone repository

git clone https://github.com/username/todo-api.git

2. Install dependencies

npm install

3. Start server

node server.js

Server will run on:

http://localhost:3000


## API Endpoints

GET /tasks  
Returns list of tasks

POST /tasks  
Creates new task

Example body:
{
 "title": "Learn Node.js"
}

GET /tasks/:id  
Returns task by id

PATCH /tasks/:id  
Updates task title

DELETE /tasks/:id  
Deletes task


## Example Task Object

{
 "id": 1,
 "title": "task title"
}