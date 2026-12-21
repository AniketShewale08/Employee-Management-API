# Employee Management API

A Django REST Framework project for managing employee records, including CRUD operations, JWT authentication, validation, filtering, pagination and testing.

## Features

- Create, retrieve, update and delete employees
- JWT authentication for secure access
- Field validation: unique and valid email, non-empty name
- Filtering employees by department and role
- Pagination with a limit of 10 employees per page
- Unit tests for endpoints and edge cases
- Appropriate HTTP status codes:
  - `201 Created` for successful creation
  - `400 Bad Request` for validation errors
  - `404 Not Found` for invalid employee IDs
  - `204 No Content` for successful deletion

## Setup

### Prerequisites

- Python 3.6+
- Django 4.x
- Django REST Framework
- MySQL (or your preferred database)

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/AniketShewale08/Employee-Management-API.git
   cd Employee-Management-API
   ```

2. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Configure the database. Update the `DATABASES` section in `settings.py` for your MySQL database:

   ```python
   DATABASES = {
       'default': {
           'ENGINE': 'django.db.backends.mysql',
           'NAME': 'your_database_name',
           'USER': 'your_username',
           'PASSWORD': 'your_password',
           'HOST': 'localhost',
           'PORT': '3306',
       }
   }
   ```

4. Apply migrations:

   ```bash
   python manage.py makemigrations
   python manage.py migrate
   ```

5. Create a superuser:

   ```bash
   python manage.py createsuperuser
   ```

6. Run the development server:

   ```bash
   python manage.py runserver
   ```

## Authentication

Obtain a JWT token by sending a `POST` request to `/api/token/` with a valid username and password.

Use the token in the `Authorization` header for protected endpoints:

```
Authorization: Bearer <your_token>
```

## API Endpoints

| Method | Endpoint | Description |
| ------ | -------- | ----------- |
| `POST` | `/api/employees/` | Create a new employee |
| `GET` | `/api/employees/` | List employees |
| `GET` | `/api/employees/{id}/` | Retrieve an employee by ID |
| `PUT` | `/api/employees/{id}/` | Update an employee by ID |
| `DELETE` | `/api/employees/{id}/` | Delete an employee by ID |

### Filtering and pagination

- Filtering: `/api/employees/?department=HR&role=Developer`
- Pagination: `/api/employees/?page=2`

### Status codes

| Code | Meaning |
| ---- | ------- |
| `201 Created` | Employee successfully created |
| `400 Bad Request` | Validation errors |
| `404 Not Found` | Invalid employee ID |
| `204 No Content` | Successful deletion |

## Example requests (Postman)

**Create employee** (`POST /api/employees/`)

```json
{
  "name": "Jane Doe",
  "email": "jane.doe@example.com",
  "department": "Engineering",
  "role": "Developer"
}
```

**Update employee** (`PUT /api/employees/{id}/`)

```json
{
  "name": "Jane Doe",
  "email": "jane.doe@example.com",
  "department": "HR",
  "role": "Manager"
}
```

**Delete employee** (`DELETE /api/employees/{id}/`)

## Running tests

```bash
python manage.py test
```

The tests cover:

- Valid creation of employees
- Fetching employees by ID
- Updating an employee
- Deleting an employee
- Validation for unique email
