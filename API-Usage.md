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
curl --location --request GET 'http://localhost:8080/api/v1/tasks' --header 'Content-Type: application/json' --header 'Cookie: token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE3NDY1NTA5NzcsImxvZ2luIjoibmV3dXNlcm5hbWU1In0.aV01FDxkWS2R8ymzwHTRxpWb2J4yGegR3Tt55O7tzrs' --data '{"expression": "6/2"}'
```
Requred a cookies token.

**Response:**

```json
{
  "expression": "2+2",
  "id": "992753",
  "status": "pending"
}
```

---

### 2. Get Task Status

**Endpoint:**

```
GET /api/v1/tasks/complete?id=<task_id>
```

**Curl Example:**

```sh
curl --location --request GET 'http://localhost:8080/api/v1/tasks/complete?id=706763' --header 'Content-Type: application/json' --header 'Cookie: token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE3NDY1NTA5NzcsImxvZ2luIjoibmV3dXNlcm5hbWU1In0.aV01FDxkWS2R8ymzwHTRxpWb2J4yGegR3Tt55O7tzrs' --data '{"expression": "6/2"}'
```
Requred a cookies token.

**Response:**

```json
{
    "id": xxxxxx,
    "user_id": x,
    "expression": "6/2",
    "result": 3,
    "status": "done"
}
```


### 3. Get All Expressions

**Endpoint:**

```
GET /api/v1/expressions
```

**Curl Example:**

```cmd
curl --location 'http://localhost:8080/api/v1/expressions' --header 'Cookie: token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE3NDY1NTA5NzcsImxvZ2luIjoibmV3dXNlcm5hbWU1In0.aV01FDxkWS2R8ymzwHTRxpWb2J4yGegR3Tt55O7tzrs' | jq
```
Requred a cookies token.

**Response:**

```json
[
    {
        "id": xxxxxx,
        "user_id": x,
        "expression": "6/2",
        "result": 3,
        "status": "done"
    },
    {
        "id": xxxxxx,
        "user_id": x,
        "expression": "4/2",
        "result": 2,
        "status": "done"
    }
]
```

---

## Using jq for Better Formatting

To format JSON responses for better readability, use `jq`:

```sh
curl -X GET "http://localhost:8080/api/v1/expressions" | jq
```

**Replace xxxxxx on real numbers on task.** 

For more details, visit the [[Starting]] page.