# Book Management REST API

## Project Overview

This project is a simple REST API built using Node.js and Express.js.

The API performs CRUD (Create, Read, Update, Delete) operations on a list of books stored in memory.

No database is used in this project.

---

## Technologies Used

* Node.js
* Express.js
* Postman
* VS Code

---

## Installation

Clone the repository:

git clone YOUR_REPOSITORY_LINK

Move into the project folder:

cd book-api

Install dependencies:

npm install

Start the server:

node server.js

Server URL:

http://localhost:3000

---

## API Endpoints

### Home Route

GET /

Returns API status.

---

### Get All Books

GET /books

Returns all books.

---

### Get Single Book

GET /books/:id

Example:

GET /books/1

Returns a specific book.

---

### Add New Book

POST /books

Request Body:

{
"title":"Express Guide",
"author":"David"
}

Creates a new book.

---

### Update Book

PUT /books/:id

Request Body:

{
"title":"Advanced Express"
}

Updates an existing book.

---

### Delete Book

DELETE /books/:id

Deletes a book.

---

## Status Codes

200 OK

201 Created

400 Bad Request

404 Not Found

500 Internal Server Error

---

## Learning Outcomes

* REST API concepts
* Express routing
* Middleware
* CRUD operations
* HTTP methods
* JSON handling
* API testing using Postman

---

## Author

Sai Teja
