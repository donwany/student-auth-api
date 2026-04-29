### Install
```bash
uv init student_auth_api
uv venv
source .venv/bin/activate

uv sync
```

### Run
```bash
uv run uvicorn main:app --reload
```


## Deploy to Render
```bash
# build command
pip install uv && uv sync

# start command
uvicorn main:app --host 0.0.0.0 --port $PORT

# Render environment variable
MONGO_URI=your_mongodb_atlas_url
PORT=8000

```

### EndPoints
```
| Method | Endpoint            | Description      |
| ------ | ------------------- | ---------------- |
| GET    | `/v1/students`      | Get all students |
| GET    | `/v1/students/{id}` | Get one student  |
| POST   | `/v1/students`      | Create student   |
| PUT    | `/v1/students/{id}` | Update student   |
| DELETE | `/v1/students/{id}` | Delete student   |

```

### Add user
```python
{
  "_id": {
    "$oid": "69f19071e1ff3a31e990a9d9"
  },
  "username": "alice123",
  "password": "mypassword123"
}
```

### Usage
    - Test Deployed API
```bash


# with authentication
curl -X POST http://localhost:8000/login \
-H "Content-Type: application/json" \
-d '{
    "username":"admin",
    "password":"password123"
}'

curl -X 'PUT' \
  'http://localhost:8000/v1/students/69f13d4b771919698c62aaa0' \
  -H 'accept: application/json' \
  -H 'Authorization: Bearer 4de87d8652311b36f371d0cd22b9fc6e' \
  -H 'Content-Type: application/json' \
  -d ' {
   "name": "Donald",
   "age": 57,
   "course": "WarLord"
 }'

curl -X 'GET' \
  'http://localhost:8000/v1/students' \
  -H 'accept: application/json' \
  -H 'Authorization: Bearer 5a8d8f51605717e16873333b1bf994a8'
  
curl -X 'DELETE' \
  'http://localhost:8000/v1/students/69f15038e95f539fee39170d' \
  -H 'accept: application/json' \
  -H 'Authorization: Bearer 5a8d8f51605717e16873333b1bf994a8'

curl -X 'GET' \
  'http://localhost:8000/v1/students/69f13d4b771919698c62aaa0' \
  -H 'accept: application/json' \
  -H 'Authorization: Bearer 4de87d8652311b36f371d0cd22b9fc6e'

# Production

# OPEN BROWSER
https://student-api.onrender.com

# DOCS
https://student-api.onrender.com/docs

# GET
curl -X GET https://student-api.onrender.com/v1/students

# POST
curl -X POST https://student-api.onrender.com/v1/students \
-H "Content-Type: application/json" \
-d '{
    "name":"Mary",
    "age":23,
    "course":"Python"
}'

curl -X POST https://student-api.onrender.com/login \
-H "Content-Type: application/json" \
-d '{
    "username":"admin",
    "password":"password123"
}'

# PUT
curl -X PUT https://student-api.onrender.com/v1/students/STUDENT_ID \
-H "Content-Type: application/json" \
-d '{
    "name":"Mary Jane",
    "age":24,
    "course":"AI"
}'

curl https://student-api.onrender.com/v1/students \
-H "Authorization: Bearer mysecrettoken123"

curl -X POST https://student-api.onrender.com/v1/students \
-H "Authorization: Bearer mysecrettoken123" \
-H "Content-Type: application/json" \
-d '{
    "name":"John",
    "age":20,
    "course":"FastAPI"
}'


# DELETE
curl -X DELETE https://student-api.onrender.com/v1/students/STUDENT_ID

```