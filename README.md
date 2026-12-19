<div align="center">

# 📝 Blog Platform API

**A RESTful backend for a multi-author blogging platform, built with ASP.NET Core 8, Entity Framework Core, ASP.NET Identity and JWT authentication.**

[![.NET](https://img.shields.io/badge/.NET-8.0-512BD4?logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/)
[![C#](https://img.shields.io/badge/C%23-100%25-239120?logo=csharp&logoColor=white)](https://learn.microsoft.com/dotnet/csharp/)
[![EF Core](https://img.shields.io/badge/EF%20Core-8.0.8-6DB33F)](https://learn.microsoft.com/ef/core/)
[![SQL Server](https://img.shields.io/badge/SQL%20Server-Database-CC2927?logo=microsoftsqlserver&logoColor=white)](https://www.microsoft.com/sql-server)
[![JWT](https://img.shields.io/badge/Auth-JWT%20Bearer-000000?logo=jsonwebtokens&logoColor=white)](https://jwt.io/)
[![Swagger](https://img.shields.io/badge/Docs-Swagger-85EA2D?logo=swagger&logoColor=black)](https://swagger.io/)

</div>

---

## 📚 Table of Contents

- [Overview](#-overview)
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Architecture](#-architecture)
- [Project Structure](#-project-structure)
- [Database Schema](#-database-schema)
- [Authentication & Authorization](#-authentication--authorization)
- [Getting Started](#-getting-started)
- [API Reference](#-api-reference)
- [Response Format](#-response-format)
- [Validation Rules](#-validation-rules)
- [Roadmap](#-roadmap)
- [Author](#-author)

---

## 🔎 Overview

Blog Platform API is the server side of a blogging application. Users can register, log in, write posts, tag them, and comment on other people's posts. Access is controlled by four roles (**Developer**, **Admin**, **Author**, **Reader**), and a custom middleware blocks JWTs that have been revoked after a role change or account deletion.

The API is documented with **Swagger UI** (with a built-in "Authorize" button for JWTs), so you can try every endpoint from your browser.

---

## ✨ Features

| Area | What it does |
|---|---|
| 🔐 **Authentication** | Registration and login with ASP.NET Identity. Login returns an HMAC-SHA256 signed JWT that is valid for **1 day**. |
| 🛡 **Role-Based Access Control** | `Developer`, `Admin`, `Author` and `Reader` roles, enforced with `[Authorize(Roles = ...)]`. |
| 🚫 **Token Revocation** | Every user's latest token is stored in a `Tokens` table. `RevokeMiddleWare` rejects requests from users whose token was revoked. |
| 📰 **Blog Posts** | Full CRUD. Only the author can edit a post; the author or an Admin can delete it (its comments are deleted too). |
| 🏷 **Tags** | Many-to-many tagging. Tags that don't exist yet are **created automatically** when a post is saved, and updating a post replaces its tag list. |
| 💬 **Comments** | Add, list, edit and delete comments on posts, with ownership checks (Admins can delete any comment). |
| 👥 **User Management** | Admins can list users, delete users, and add or remove roles. |
| 📦 **Unified Responses** | Every endpoint returns the same `GeneralResponse` wrapper (`success` + `content`). |
| 📖 **Swagger / OpenAPI** | Interactive docs with JWT Bearer support, enabled in the Development environment. |

---

## 🧰 Tech Stack

| Layer | Technology | Version |
|---|---|---|
| Framework | ASP.NET Core Web API | .NET 8.0 |
| ORM | Entity Framework Core (SQL Server provider) | 8.0.8 |
| Identity | Microsoft.AspNetCore.Identity.EntityFrameworkCore | 8.0.8 |
| Auth | Microsoft.AspNetCore.Authentication.JwtBearer | 8.0.8 |
| Migrations tooling | Microsoft.EntityFrameworkCore.Tools | 8.0.8 |
| API Docs | Swashbuckle.AspNetCore | 6.4.0 |
| Database | Microsoft SQL Server | — |

---

## 🏛 Architecture

The project uses a **layered Controller → Repository → DbContext** design. Repositories are registered through dependency injection behind interfaces, so controllers never touch the `DbContext` directly.

```mermaid
flowchart LR
    Client([Client / Swagger UI]) -->|HTTP + JWT| MW[RevokeMiddleWare]
    MW --> AUTH[Authentication &<br/>Authorization]
    AUTH --> C[Controllers]
    C -->|DTOs| R[Repositories<br/>IRepository → Repository]
    R --> DB[(AppDbContext<br/>SQL Server)]
    C --> ID[UserManager /<br/>RoleManager]
    ID --> DB
```

**Request pipeline (`Program.cs`):**

1. JWT bearer authentication validates the issuer, audience and signing key.
2. `RevokeMiddleWare` reads the user's ID from the token and stops the request if that user's token is marked `IsRevoked`.
3. `UseAuthorization()` applies the role rules.
4. The controller handles the request and returns a `GeneralResponse`.

**Dependency injection:**

| Interface | Implementation | Lifetime |
|---|---|---|
| `IBlogPostRepo` | `BlogPostRepo` | Scoped |
| `IBlogPostHasTagRepo` | `BlogPostHasTagRepo` | Scoped |
| `ITagRepo` | `TagRepo` | Scoped |
| `ICommentRepo` | `CommentRepo` | Scoped |
| `ITokenRepo` | `TokenRepo` | Transient |
| `RevokeMiddleWare` | — | Transient |

---

## 🗂 Project Structure

```
Blog_Platform_Solution.sln
└── Blog_Platform/
    ├── Controllers/
    │   ├── AccountController.cs      # Register, login, profile, user & role management
    │   ├── BlogPostController.cs     # Post CRUD
    │   ├── CommentController.cs      # Comment CRUD
    │   ├── TagController.cs          # Tag CRUD
    │   └── RoleController.cs         # Create roles (Developer only)
    ├── DTO/                          # Request/response models + custom validation
    │   └── CheckOnIdValidAttribute.cs  # Checks that an entity ID exists
    ├── Data/
    │   ├── AppDbContext.cs           # IdentityDbContext<AppUser>
    │   └── Configure/                # Fluent API configs (BlogPost, Comment, Tag, Token, ...)
    ├── IRepository/                  # Repository interfaces
    ├── Repository/                   # Repository implementations
    ├── Models/                       # AppUser, BlogPost, Comment, Tag, BlogPostHasTag, Token
    ├── Migrations/                   # EF Core migrations
    ├── Properties/launchSettings.json
    ├── GeneralResponse.cs            # Unified response wrapper
    ├── HelpAddAndUpdatePost.cs       # Syncs a post's tags (auto-creates new tags)
    ├── RevokeMiddleWare.cs           # Blocks revoked tokens
    ├── Program.cs                    # Services, auth, Swagger, pipeline
    ├── Blog_Platform.http            # Sample HTTP requests
    └── appsettings.json              # Connection string + JWT settings
```

---

## 🗄 Database Schema

```mermaid
erDiagram
    AppUser ||--o{ BlogPost : writes
    AppUser ||--o{ Comment : writes
    AppUser ||--o| Token : "has one"
    BlogPost ||--o{ Comment : contains
    BlogPost ||--o{ BlogPostHasTag : "tagged with"
    Tag ||--o{ BlogPostHasTag : labels

    AppUser {
        string Id PK
        string UserName
        string Email
    }
    BlogPost {
        int Id PK
        string Title
        string Content
        string AuthorId FK
        datetime CreatedDate
        datetime UpdatedDate
    }
    Comment {
        int Id PK
        string Content
        string AuthorId FK
        int PostId FK
        datetime CreatedDate
        datetime UpdatedDate
    }
    Tag {
        int Id PK
        string Name
    }
    BlogPostHasTag {
        int PostId FK
        int TagId FK
    }
    Token {
        string UserId PK
        string token
        bool IsRevoked
    }
```

| Entity | Description |
|---|---|
| `AppUser` | Extends `IdentityUser`. Owns posts, comments and one token record. |
| `BlogPost` | An article with a title, content, author and timestamps, plus its comments and tags. |
| `Comment` | A user's comment on a post, with created/updated timestamps. |
| `Tag` | A category label. |
| `BlogPostHasTag` | Join table for the many-to-many link between posts and tags. |
| `Token` | The user's latest JWT and whether it has been revoked (one row per user). |

ASP.NET Identity also creates its standard tables (`AspNetUsers`, `AspNetRoles`, `AspNetUserRoles`, `AspNetUserClaims`, ...).

---

## 🔐 Authentication & Authorization

### Flow

```mermaid
sequenceDiagram
    participant U as User
    participant API as Blog Platform API
    participant DB as SQL Server

    U->>API: POST /api/Account/Register
    API->>DB: Create user + assign "Reader" role
    U->>API: POST /api/Account/Login
    API->>DB: Verify password, save token (IsRevoked = false)
    API-->>U: JWT (valid for 1 day)
    U->>API: Request with "Authorization: Bearer <JWT>"
    API->>DB: RevokeMiddleWare checks IsRevoked
    alt Token revoked
        API-->>U: "Invalid Token Login again"
    else Token valid
        API-->>U: Requested data
    end
```

### JWT claims

| Claim | Value |
|---|---|
| `NameIdentifier` | User ID |
| `Name` | Username |
| `Email` | Email |
| `Role` | One claim per assigned role |
| `jti` | Unique token ID (GUID) |

### When is a token revoked?

A user's token is marked `IsRevoked = true` when:

- an Admin **adds** a role to the user (`AddUserForRole`)
- an Admin **removes** a role from the user (`RemoveUserFromRole`)
- the user deletes their own account, or an Admin deletes it

The user then has to log in again to get a token with up-to-date roles. Logging in resets `IsRevoked` to `false`.

### Roles

| Role | Permissions |
|---|---|
| **Reader** | Default role at registration. Read posts, manage tags, write and manage their own comments. |
| **Author** | Everything a Reader can do, plus create, view, edit and delete **their own** posts. |
| **Admin** | Author permissions, plus delete **any** post or comment, list and delete users, and assign or remove roles. |
| **Developer** | Create new roles through `/api/Role`. |

### Using the token in Swagger

1. Call `POST /api/Account/Login` and copy the token from `content`.
2. Click **Authorize** 🔓 at the top of Swagger UI.
3. Enter: `Bearer <your-token>`

---

## 🚀 Getting Started

### Prerequisites

- [.NET 8.0 SDK](https://dotnet.microsoft.com/download)
- [SQL Server](https://www.microsoft.com/sql-server) (Express or LocalDB works too)
- EF Core CLI tools:
  ```bash
  dotnet tool install --global dotnet-ef
  ```

### 1. Clone the repository

```bash
git clone https://github.com/omargomah/Blog_Platform.git
cd Blog_Platform
```

### 2. Configure `Blog_Platform/appsettings.json`

```json
{
  "ConnectionStrings": {
    "ConStr": "Data Source=.;Initial Catalog=Blog_Platform_App;Integrated Security=True;Encrypt=False;Trust Server Certificate=True"
  },
  "JWT": {
    "issuer": "http://localhost:5279/",
    "audience": "http://localhost:4200/",
    "Key": "YOUR_OWN_SECRET_KEY_AT_LEAST_32_CHARACTERS"
  }
}
```

> ⚠️ The connection string **must** be named `ConStr`, because that is the name `Program.cs` reads.
> 🔑 Use your own long, random `JWT:Key` (32+ characters). For local development, it's safer to keep secrets in [user-secrets](https://learn.microsoft.com/aspnet/core/security/app-secrets) instead of committing them.

### 3. Create the database

```bash
cd Blog_Platform
dotnet ef database update
```

### 4. Seed the roles (required)

Registration assigns the `Reader` role, and only a `Developer` can create roles through the API. That means the roles have to exist **before** the first user registers. Run this once in SQL Server:

```sql
USE Blog_Platform_App;

INSERT INTO AspNetRoles (Id, Name, NormalizedName, ConcurrencyStamp) VALUES
 (NEWID(), 'Developer', 'DEVELOPER', NEWID()),
 (NEWID(), 'Admin',     'ADMIN',     NEWID()),
 (NEWID(), 'Author',    'AUTHOR',    NEWID()),
 (NEWID(), 'Reader',    'READER',    NEWID());
```

Then register your first user through the API and give them the Admin (and/or Developer) role:

```sql
INSERT INTO AspNetUserRoles (UserId, RoleId)
SELECT u.Id, r.Id
FROM AspNetUsers u CROSS JOIN AspNetRoles r
WHERE u.UserName = 'your_username' AND r.Name IN ('Admin', 'Developer');
```

Log in again afterwards so the new roles are included in your token.

### 5. Run the API

```bash
dotnet run --project Blog_Platform
```

| URL | Purpose |
|---|---|
| `http://localhost:5038` | API base URL (`http` profile) |
| `http://localhost:5038/swagger` | Swagger UI (Development environment) |

---

## 📡 API Reference

> 🔓 Public · 🔑 Any logged-in user · 👑 Specific role(s)

### 👤 Account — `/api/Account`

| Method | Endpoint | Access | Description |
|---|---|---|---|
| `POST` | `/api/Account/Register` | 🔓 | Create an account (gets the `Reader` role) |
| `POST` | `/api/Account/Login` | 🔓 | Log in and receive a JWT |
| `GET` | `/api/Account` | 🔑 | Get the current user's details and roles |
| `PUT` | `/api/Account` | 🔑 | Update username/email and change password |
| `DELETE` | `/api/Account` | 🔑 | Delete your own account (revokes token) |
| `GET` | `/api/Account/GetAllUsers` | 👑 Admin | List all users |
| `DELETE` | `/api/Account/DeleteAnotherUser/{UserId}` | 👑 Admin | Delete a user by ID |
| `POST` | `/api/Account/AddUserForRole` | 👑 Admin | Add a role to a user (revokes their token) |
| `POST` | `/api/Account/RemoveUserFromRole` | 👑 Admin | Remove a role from a user (revokes their token) |

<details>
<summary><b>Request examples</b></summary>

**Register** — `POST /api/Account/Register`
```json
{
  "username": "omar",
  "email": "omar@example.com",
  "password": "password123",
  "confirmPassword": "password123"
}
```

**Login** — `POST /api/Account/Login`
```json
{
  "userName": "omar",
  "password": "password123"
}
```
Response:
```json
{ "success": true, "content": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..." }
```

**Update profile** — `PUT /api/Account`
```json
{
  "username": "omar_new",
  "email": "omar.new@example.com",
  "oldPassword": "password123",
  "password": "newpassword456",
  "confirmPassword": "newpassword456"
}
```

**Add / remove role** — `POST /api/Account/AddUserForRole` or `/RemoveUserFromRole`
```json
{
  "userId": "a1b2c3d4-....",
  "roleName": "Author"
}
```
</details>

### 📰 Blog Posts — `/api/BlogPost`

| Method | Endpoint | Access | Description |
|---|---|---|---|
| `POST` | `/api/BlogPost` | 👑 Admin, Author | Create a post with tags |
| `GET` | `/api/BlogPost/GetAll` | 🔑 | List all posts with their comments and tags |
| `GET` | `/api/BlogPost/{Id}` | 👑 Admin, Author | Full post details with comment authors and dates |
| `PUT` | `/api/BlogPost` | 👑 Admin, Author | Update a post (**owner only**) and replace its tags |
| `DELETE` | `/api/BlogPost?Id={id}` | 👑 Admin, Author | Delete a post and its comments (**owner or Admin**) |

<details>
<summary><b>Request examples</b></summary>

**Create post** — `POST /api/BlogPost`
```json
{
  "title": "Getting started with ASP.NET Core",
  "content": "In this post we build our first Web API...",
  "tags": ["dotnet", "csharp", "webapi"]
}
```

**Update post** — `PUT /api/BlogPost`
```json
{
  "id": 1,
  "title": "Getting started with ASP.NET Core 8",
  "content": "Updated content...",
  "tags": ["dotnet", "aspnetcore"]
}
```

**Get all posts** — response
```json
{
  "success": true,
  "content": [
    {
      "id": 1,
      "title": "Getting started with ASP.NET Core",
      "content": "In this post we build our first Web API...",
      "authorName": "omar",
      "comments": ["Great post!"],
      "blogPostHasTags": ["dotnet", "csharp"]
    }
  ]
}
```
</details>

### 💬 Comments — `/api/Comment`

| Method | Endpoint | Access | Description |
|---|---|---|---|
| `POST` | `/api/Comment` | 🔑 | Add a comment to a post |
| `GET` | `/api/Comment?PostId={id}` | 🔑 | List a post's comments (with author name and dates) |
| `PUT` | `/api/Comment` | 🔑 | Edit a comment (**owner only**) |
| `DELETE` | `/api/Comment?Id={id}` | 🔑 | Delete a comment (**owner or Admin**) |

<details>
<summary><b>Request examples</b></summary>

**Add comment**
```json
{ "postId": 1, "content": "Great post, thanks!" }
```

**Update comment**
```json
{ "id": 5, "content": "Great post, thanks a lot!" }
```
</details>

### 🏷 Tags — `/api/Tag`

| Method | Endpoint | Access | Description |
|---|---|---|---|
| `POST` | `/api/Tag` | 🔑 | Create a tag |
| `GET` | `/api/Tag/GetAll` | 🔑 | List all tags |
| `GET` | `/api/Tag/{Id}` | 🔑 | Get a tag by ID |
| `PUT` | `/api/Tag` | 🔑 | Rename a tag |
| `DELETE` | `/api/Tag?Id={id}` | 🔑 | Delete a tag |

<details>
<summary><b>Request examples</b></summary>

```json
// POST /api/Tag
{ "name": "dotnet" }

// PUT /api/Tag
{ "id": 3, "name": "aspnetcore" }
```
</details>

### 🛡 Roles — `/api/Role`

| Method | Endpoint | Access | Description |
|---|---|---|---|
| `POST` | `/api/Role` | 👑 Developer | Create a new role |

```json
{ "roleName": "Moderator" }
```

---

## 📦 Response Format

Every endpoint returns the same wrapper, defined in `GeneralResponse.cs`:

```json
{
  "success": true,
  "content": "string | object | array"
}
```

Automatic model-state validation is turned off (`SuppressModelStateInvalidFilter = true`). Instead, validation errors are returned inside the wrapper:

```json
{
  "success": false,
  "content": [
    "The email must be like this: name@domain.com",
    "The field Password must be a string or collection type with a minimum length of '8' and maximum length of '20'."
  ]
}
```

If a request is blocked because its token was revoked, the API replies with the plain-text message `Invalid Token Login again`.

---

## ✅ Validation Rules

| Field | Rule |
|---|---|
| Username | Required |
| Email | Required, must match `name@domain.com` |
| Password | Required, 8–20 characters (no uppercase, digit or symbol requirement) |
| ConfirmPassword | Must match `Password` |
| Post `title` | Required, max 100 characters |
| Post `content` | Required, max 300 characters |
| Post `tags` | Required list, max 50 tags; empty strings are skipped |
| Post `id` (update) | Must belong to an existing post (`CheckOnIdValid<BlogPost>`) |
| Comment `content` | Required, max 300 characters |

---

## 🗺 Roadmap

- [ ] Seed default roles and an initial admin on startup
- [ ] Return proper HTTP status codes (`400`, `401`, `403`, `404`) alongside `GeneralResponse`
- [ ] Pagination and search for posts, and filtering by tag
- [ ] Check the exact token string (not just the user) during revocation
- [ ] Move secrets to environment variables / user-secrets
- [ ] Unit and integration tests
- [ ] Docker support

---

## 👨‍💻 Author

**Omar Gomaa** — [@omargomah](https://github.com/omargomah)

If you find this project useful, please consider giving it a ⭐!
