# Employee Directory App

The `employee-app/` directory contains the target application used by all pipeline tests. It is a simple employee directory with a React frontend, Express/Node backend, and MongoDB.

## Stack

| Layer | Technology | Port |
|-------|-----------|------|
| Frontend | React + Vite (served via nginx in docker-compose) | 3000 |
| Backend | Express / Node | 4000 |
| Database | MongoDB | 27017 |

## Running the app

```bash
# Start all services (recommended — uses docker-compose)
docker compose up -d --build mongodb backend frontend

# Install dependencies for local development
npm run install-all
```

## Frontend routing

There is **only one route**: `/`. React Router redirects all other paths back to `/`. The employee list renders at `/`, not `/employees`. Tests must navigate to `http://localhost:3000/` (or `$BASE_URL/`), not a sub-path.

## API endpoints

All endpoints are prefixed `/api`.

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/api/employees` | List employees. Supports `?page=`, `?limit=`, `?search=`, `?department=`, `?employmentType=`, `?status=` |
| `POST` | `/api/employees` | Create employee |
| `GET` | `/api/employees/:id` | Get employee by ID |
| `PUT` | `/api/employees/:id` | Update employee |
| `DELETE` | `/api/employees/:id` | Delete employee |
| `GET` | `/api/health` | Health check |

### List response shape

```json
{
  "data": [EmployeeListItem, ...],
  "pagination": {
    "total": 42,
    "page": 1,
    "limit": 10,
    "pages": 5
  }
}
```

## Enums

| Enum | Values |
|------|--------|
| `DEPARTMENTS` | Engineering, Product, Design, QA, DevOps, Data, Marketing, Sales, HR, Finance, Legal, Operations, Other |
| `EMPLOYMENT_TYPES` | Full-Time, Part-Time, Contract, Intern |
| `EMPLOYMENT_STATUSES` | Active, On Leave, Terminated |

## Data test IDs

Key `[data-testid]` selectors used by generated tests:

| Selector | Element |
|----------|---------|
| `employee-list` | Main list container |
| `employee-row-{id}` | Individual employee row |
| `create-employee-btn` | Open create drawer button |
| `drawer-overlay` | Overlay behind open drawers (blocks pointer events when visible) |
| `close-drawer-btn` | Close any open drawer |
| `confirm-dialog` | Delete confirmation dialog |
| `confirm-delete-btn` | Confirm deletion |
| `cancel-delete-btn` | Cancel deletion |
| `search-input` | Employee search field |
| `department-filter` | Department dropdown filter |
| `employment-type-filter` | Employment type dropdown |
| `status-filter` | Status dropdown |

## Environment variables

| Variable | Purpose |
|----------|---------|
| `MONGODB_URI` | MongoDB connection string (backend) |
| `MONGO_ROOT_PASSWORD` | Root password (docker-compose) |
| `CORS_ORIGIN` | Allowed CORS origin for the frontend |
| `BASE_URL` | Frontend URL used by Playwright tests and app inspection |
