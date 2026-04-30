# Task Manager

A simple RESTful API for managing tasks, built with Node.js, Express, and PostgreSQL.

## Features

- Create, read, update, and delete tasks
- PostgreSQL database integration
- Request logging middleware

## Tech Stack

- **Runtime:** Node.js
- **Framework:** Express
- **Database:** PostgreSQL (via `pg`)
- **Dev Tool:** nodemon

## Prerequisites

- Node.js (v14+)
- PostgreSQL

## Setup

1. **Clone the repository**

   ```bash
   git clone https://github.com/rakarahadyan/task-manager.git
   cd task-manager
   ```

2. **Install dependencies**

   ```bash
   yarn install
   ```

3. **Configure environment variables**

   Create a `.env` file in the root directory:

   ```env
   DB_HOST=localhost
   DB_PORT=5432
   DB_USER=your_db_user
   DB_PASSWORD=your_db_password
   DB_NAME=task_manager
   ```

4. **Set up the database**

   Create the `tasks` table in your PostgreSQL database:

   ```sql
   CREATE TABLE tasks (
     id SERIAL PRIMARY KEY,
     title VARCHAR(255) NOT NULL,
     description TEXT,
     is_completed BOOLEAN DEFAULT FALSE
   );
   ```

5. **Start the server**

   ```bash
   yarn start
   ```

   The server will run at `http://localhost:3000`.

## API Endpoints

### Get all tasks

```
GET /tasks
```

**Response:** `200 OK` — array of task objects

---

### Get a task by ID

```
GET /tasks/:id
```

**Response:** `200 OK` — task object  
**Error:** `404 Not Found` if task does not exist

---

### Create a task

```
POST /tasks
```

**Body:**

```json
{
  "title": "Task title",
  "description": "Optional description"
}
```

**Response:** `201 Created` — created task object  
**Error:** `400 Bad Request` if `title` is missing or empty

---

### Update a task

```
PUT /tasks/:id
```

**Body** (all fields optional):

```json
{
  "title": "Updated title",
  "description": "Updated description",
  "is_completed": true
}
```

**Response:** `200 OK` — updated task object  
**Error:** `404 Not Found` if task does not exist

---

### Delete a task

```
DELETE /tasks/:id
```

**Response:** `200 OK` — success message  
**Error:** `404 Not Found` if task does not exist
