# API Usage

This page explains how to interact with the Calculator Web Service API using HTTP requests.

## Base URL

```
http://localhost:8080
```

## Endpoints

### 1. Create a Task

**Endpoint:**

```
POST /api/v1/tasks
```

**Request Body (JSON):**

```json
{
  "expression": "2+2"
}
```

**Curl Example:**

```sh
curl -X POST http://localhost:8080/api/v1/tasks -H "Content-Type: application/json" -d "{\"expression\": \"2+2\"}"
```

**Response:**

```json
{
  "expression": "2+2",
  "id": "task-992753",
  "message": "Task has been created and is being processed",
  "status": "201 - Accepted for Processing"
}
```

---

### 2. Get Task Status

**Endpoint:**

```
GET /api/v1/tasks/status?id=<task_id>
```

**Curl Example:**

```sh
curl -X GET "http://localhost:8080/api/v1/tasks/status?id=task-xxxxxx" | jq
```

**Response:**

```json
{
  "id": "task-xxxxxx",
  "expression": "2+2",
  "result": 4,
  "status": "done"
}
```

---

### 3. Get Next Task

**Endpoint:**

```
GET /api/v1/tasks/next
```

**Curl Example:**

```sh
curl -X GET "http://localhost:8080/api/v1/tasks/status?id=task-xxxxxx"
```

**Response:**

```json
{
  "id": "task-xxxxxx",
  "expression": "5*3"
}
```

---

### 4. Complete a Task

**Endpoint:**

```
POST /api/v1/tasks/completetask
```

**Request Body (JSON):**

```json
{
  "result": 15
}
```

**Curl Example:**

```sh
curl -X POST -H "Content-Type: application/json" -d "{\"result\": 42.5}" http://localhost:8080/api/v1/tasks/completetask?id=task-xxxxxx
```

**Response:**

```json
{
  "expression": "2+2",
  "id": "task-xxxxxx",
  "result": 4,
  "status": "200 - Task Already Completed"
}
```

---

### 5. Get All Expressions

**Endpoint:**

```
GET /api/v1/expressions
```

**Curl Example:**

```sh
curl -X GET "http://localhost:8080/api/v1/expressions" | jq
```

**Response:**

```json
{
  "expressions": [
    {
      "id": "task-xxxxxx",
      "expression": "2+3",
      "result": 5,
      "status": "done"
    },
    {
      "id": "task-xxxxxx",
      "expression": "2+2",
      "result": 4,
      "status": "done"
    }
  ]
}
```

---

## Using jq for Better Formatting

To format JSON responses for better readability, use `jq`:

```sh
curl -X GET "http://localhost:8080/api/v1/expressions" | jq
```

**Replace xxxxxx on real numbers on task.** 

For more details, visit the [[Starting]] page.