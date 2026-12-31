# Python Developer Skills, Edge Cases & Testing

Notes from interview prep discussion — for revision.

---

## What a Python Developer Should Know (Priority Order)

### 1. Core Python (Must)
- Data types, functions, OOP
- List/dict comprehensions
- Error handling (`try-except`)
- File handling
- Modules & packages

### 2. Backend Fundamentals (Very Important)
- REST API concepts (GET, POST, PUT, DELETE)
- FastAPI or Django/Flask
- Request/Response handling
- Pydantic (validation)
- Status codes & error responses

### 3. Databases
- SQL basics (SELECT, JOIN, WHERE, GROUP BY)
- ORM (SQLAlchemy / SQLModel)
- SQLite → PostgreSQL
- Basic database design

### 4. Authentication & Security
- JWT authentication
- Password hashing
- API keys / basic auth
- Environment variables (`.env`)

### 5. Essential Tools
- Git & GitHub
- Virtual environments (`venv`)
- Postman / Swagger testing
- Basic deployment (Render, Railway, etc.)

### 6. Good to Have
- Async programming (FastAPI ke saath)
- Docker basics
- Testing (pytest)
- Caching basics
- Background tasks

### 7. DSA (for interviews)
- Arrays, Strings
- Hashing
- Basic recursion
- Time complexity understanding

---

## Edge Cases

**Edge case** = situation that is different from the normal/expected flow (usually rare or unexpected input).

### Simple Example
```python
def divide(a, b):
    return a / b
```

- Normal: `10 / 2` → `5`
- Edge cases:
  - Division by zero (`b = 0`)
  - Negative numbers
  - Very large numbers
  - Wrong data type (`"abc"`)

### FastAPI Example (Age API)
- Normal: age = 25
- Edge cases:
  - age = 0
  - age = -5
  - age = 150
  - age = `"twenty"`
  - age field missing

---

## Testing Strategies for Edge Cases

### 1. Input Validation Testing
| Edge Case              | Example                  | What to Check              |
|------------------------|--------------------------|----------------------------|
| Empty values           | `""`, `None`, `[]`       | Proper error message       |
| Boundary values        | age = 0, 1, 17, 18, 100  | Correct acceptance/rejection |
| Wrong data type        | `"abc"` instead of number | 422 validation error     |
| Very large input       | 10,000 character string  | No crash                   |
| Special characters     | `<script>`, SQL injection| Sanitization / rejection   |

### 2. Authentication & Authorization Edge Cases
- No token
- Expired token
- Invalid/malformed token
- Valid token but accessing another user’s data
- Missing required permissions

### 3. Database / Resource Edge Cases
- Record does not exist (404)
- Duplicate entry (unique constraint)
- Concurrent updates
- Empty database / no results

### 4. API-Specific Edge Cases
- Missing required fields
- Extra unexpected fields
- Wrong HTTP method
- Very large file upload
- Rate limiting

### 5. Practical Testing Methods
| Method              | When to Use          | Tools                     |
|---------------------|----------------------|---------------------------|
| Manual Testing      | Quick checks         | Swagger UI, Postman       |
| Unit Tests          | Individual functions | pytest                    |
| Integration Tests   | Full API endpoints   | pytest + httpx / TestClient |
| Boundary Testing    | Min/max values       | Custom test cases         |
| Negative Testing    | Invalid inputs       | Deliberately bad requests |

### Example (pytest + FastAPI)
```python
def test_age_edge_cases(client):
    # Too young
    response = client.post("/users", json={"age": -1})
    assert response.status_code == 422

    # Boundary
    response = client.post("/users", json={"age": 0})
    assert response.status_code == 422

    # Valid
    response = client.post("/users", json={"age": 18})
    assert response.status_code == 201
```

### Quick Checklist
- [ ] Empty / null inputs
- [ ] Min & max boundary values
- [ ] Wrong data types
- [ ] Missing fields
- [ ] Unauthorized access
- [ ] Non-existent resources
- [ ] Very large payloads

---

## Notes on AI Coding Tools
- AI (Claude, Cursor, Copilot) is useful for boilerplate and speed.
- Still need to understand concepts so you can catch mistakes and explain code in interviews.
- AI can give wrong code on complex logic, security, or edge cases.
