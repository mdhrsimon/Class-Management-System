# Class Management System

A full-stack **Class Management & Coursework Portal** built with **ASP.NET Core 10 Web API** (`ReactFormApi`) and **React 19 + TypeScript + Redux Toolkit Query** (`react-redux-form`). It supports role-based access control (**Admin**, **Teacher/Staff**, and **Student**), class channel enrollment, assignment distribution, multi-file submissions, grading workflows, and real-time SignalR notifications.

## Project structure

The repo has two parts:

- **Backend:** `ReactFormApi/`, the ASP.NET Core 10 Web API
- **Frontend:** `react-redux-form/`, the React + TypeScript web app

```text
Class-Management-System/
├── ReactFormApi/                  # BACKEND: ASP.NET Core 10 Web API
│   ├── Authorization/             # Class-level ABAC authorization service
│   ├── Constants/                 # Auth, Role, and File validation constants
│   ├── Controllers/               # Auth, Account, Classes, Assignments, Files, Notifications, Users
│   ├── Data/                      # AppDbContext & DbSeeder
│   ├── DTOs/                      # Request/Response contracts
│   ├── Helpers/                   # EnrollmentRules, FileValidationHelper, RoleHelper
│   ├── Hubs/                      # SignalR NotificationHub
│   ├── Middleware/                # GlobalExceptionMiddleware
│   ├── Migrations/                # EF Core database migrations
│   ├── Models/                    # Identity & domain entities
│   └── Services/                  # Business logic, JWT, Cookies, Cache, File Storage
└── react-redux-form/              # FRONTEND: React + TypeScript + Vite
    └── src/
        ├── api/                   # RTK Query API slices & reauth baseQuery
        ├── components/            # Role views (admin, teacher, student), forms, UI primitives
        ├── constants/             # API URL, file limits, roles
        ├── context/               # SignalR & Toast providers
        ├── hooks/                 # Auth session, SignalR, Toast hooks
        ├── pages/                 # Route pages & role dashboards
        ├── redux/                 # Store & auth slice
        ├── types/                 # TypeScript domain interfaces
        └── utils/                 # Date, file download, error formatting helpers
```

## How to run

**Requirements:** .NET 10 SDK, Node.js 20+, SQL Server Express

**Backend**

```bash
cd ReactFormApi
dotnet user-secrets set "Jwt:Key" "any-secret-key-at-least-32-characters-long"
dotnet user-secrets set "Seed:AdminEmail" "admin@school.edu"
dotnet user-secrets set "Seed:AdminPassword" "Admin1234"
dotnet run
```

The API runs at `http://localhost:5070`. The database and admin account are created automatically on first run.

**Frontend**

```bash
cd react-redux-form
npm install
npm run dev
```

The app runs at `http://localhost:5173`. Log in with the admin email and password you set above.
