# Employee Management API

A Django REST Framework project for managing employee records, including CRUD operations, JWT authentication, validation, filtering and pagination.

## Features

- Create, retrieve, update and delete employees
- JWT authentication for secure access
- Field validation: unique and valid email, non-empty name
- Filtering employees by department and role
- Pagination with a limit of 10 employees per page
- Appropriate HTTP status codes:
  - `201 Created` for successful creation
  - `400 Bad Request` for validation errors
  - `404 Not Found` for invalid employee IDs
  - `204 No Content` for successful deletion

## Setup

### Prerequisites

- Python 3.11+
- SQLite (the default, nothing to install) or MySQL

Django and the other packages are listed in `requirements.txt`.

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/AniketShewale08/Employee-Management-API.git
   cd Employee-Management-API
   ```

2. Create a virtual environment and install the dependencies:

   ```bash
   python -m venv venv
   source venv/bin/activate      # Windows: venv\Scripts\activate
   pip install -r requirements.txt
   ```

3. Create your settings file:

   ```bash
   cp .env.example .env          # Windows: copy .env.example .env
   ```

   Run this command twice, and put one result in `SECRET_KEY` and the other in `JWT_SIGNING_KEY` in `.env`:

   ```bash
   python -c "import secrets; print(secrets.token_urlsafe(64))"
   ```

   | Variable | Needed | Meaning |
   | -------- | ------ | ------- |
   | `SECRET_KEY` | Yes | Django's secret key |
   | `JWT_SIGNING_KEY` | Yes | The key that signs the JWT tokens |
   | `DEBUG` | No | Off by default. Set it to `True` only on your own computer; the admin and browsable API pages have no styles without it |
   | `ALLOWED_HOSTS` | No | Host names the API answers to, separated by commas. Default: `localhost,127.0.0.1` |

   The API does not start without the two keys. `.env` is ignored by Git; never commit it.

4. Configure the database. The project uses SQLite by default, so no setup is needed to try it. To use MySQL instead, run `pip install mysqlclient`, add `DB_PASSWORD` to `.env`, and update the `DATABASES` section in `settings.py`:

   ```python
   DATABASES = {
       'default': {
           'ENGINE': 'django.db.backends.mysql',
           'NAME': 'your_database_name',
           'USER': 'your_username',
           'PASSWORD': os.environ['DB_PASSWORD'],
           'HOST': 'localhost',
           'PORT': '3306',
       }
   }
   ```

5. Create the database tables:

   ```bash
   python manage.py migrate
   ```

6. Create a user to log in with:

   ```bash
   python manage.py createsuperuser
   ```

7. Run the development server:

   ```bash
   python manage.py runserver
   ```

   The API is now at `http://127.0.0.1:8000/api/employees/`. It answers `401 Unauthorized` until you send a token.

## Authentication

Every employee endpoint needs a valid access token.

| Method | Endpoint | Send | Get back |
| ------ | -------- | ---- | -------- |
| `POST` | `/api/auth/login/` | `username`, `password` | `access` and `refresh` tokens |
| `POST` | `/api/auth/refresh/` | `refresh` | A new `access` and a new `refresh` token |

Access tokens last 10 minutes and refresh tokens last 1 day. Refresh tokens rotate: each one works once.

Use the access token in the `Authorization` header for protected endpoints:

```
Authorization: Bearer <your_access_token>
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

## Testing

Endpoints and edge cases were tested manually in Postman (see the example requests above).
