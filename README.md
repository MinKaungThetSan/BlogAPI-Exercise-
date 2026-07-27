# Blog API

A simple RESTful Blog API built with **Node.js** and **Express.js** as part of my backend learning journey.

This project demonstrates the implementation of basic CRUD (Create, Read, Update, Delete) operations using Express routes and in-memory data storage.

## Features

- Retrieve all blog posts
- Retrieve a single blog post
- Create a new blog post
- Update an existing blog post (PATCH)
- Delete a blog post
- JSON request and response handling
- Error handling for invalid or missing resources

## Technologies Used

- Node.js
- Express.js
- JavaScript (ES6)

## API Endpoints

| Method | Endpoint | Description |
|---------|----------|-------------|
| GET | `/posts` | Retrieve all blog posts |
| GET | `/posts/:id` | Retrieve a specific blog post |
| POST | `/posts` | Create a new blog post |
| PATCH | `/posts/:id` | Update an existing blog post |
| DELETE | `/posts/:id` | Delete a blog post |

## Installation

Clone the repository:

```bash
git clone https://github.com/yourusername/blog-api.git
```

Navigate to the project folder:

```bash
cd blog-api
```

Install dependencies:

```bash
npm install
```

Start the server:

```bash
node index.js
```

or, if using Nodemon:

```bash
nodemon index.js
```

The server will run on:

```
http://localhost:3000
```

## Learning Objectives

This project helped me practice:

- Building RESTful APIs with Express.js
- Route handling
- CRUD operations
- HTTP methods (GET, POST, PATCH, DELETE)
- Working with request parameters and request bodies
- Sending JSON responses
- Error handling
- Understanding Express middleware

## Future Improvements

- Connect to a real database (MongoDB or PostgreSQL)
- User authentication
- Input validation
- Search and filtering
- Pagination
- File/image upload
- API documentation using Swagger

## Author

**Min Kaung Thet San**

Currently rebuilding my full-stack development skills through project-based learning.
