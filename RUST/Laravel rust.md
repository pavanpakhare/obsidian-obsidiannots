### Laravel Rust Routing Tutorial – Beginner to Practical

This tutorial follows the official Laravel Rust routing documentation, using Rust rather than PHP.

Documentation: [Laravel Rust – Routing](https://laravel.com/rust/docs/routing?utm_source=chatgpt.com).

We'll learn how to define routes, handle HTTP requests, organize route files, create API endpoints, and use handlers.

### 1\. What is routing?

Routing is the process of matching an incoming HTTP request to the appropriate function in your application.

For example:

| HTTP method | URL      | Purpose       |
| ----------- | -------- | ------------- |
| GET         | /users   | Get all users |
| GET         | /users/1 | Get one user  |
| POST        | /users   | Create a user |
| PUT         | /users/1 | Update a user |
| DELETE      | /users/1 | Delete a user |

The router checks two things:

* HTTP method.

* Request URI.

Then it executes the matching handler. Laravel Rust

### 2\. Your first route

Let's create a simple greeting endpoint.

```rust
use laravel::prelude::*;

pub fn routes(route: &mut Router) {
    route.get("/greeting", async || "Hello World");
}
```

### Understand the code

1\. Import the Laravel Rust prelude

```rust
use laravel::prelude::*;
```

This brings commonly used Laravel Rust types and functionality into scope, including `Router`.

2\. Define the routes function

```rust
pub fn routes(route: &mut Router)
```

* `pub`: makes the function public.

* `route`: receives the router.

* `&mut`: allows us to register routes by modifying the router.

3\. Register a GET route

```rust
route.get("/greeting", async || "Hello World");
```

* `get()` registers a GET endpoint.

* `/greeting` is the URL path.

* `async ||` defines an asynchronous closure.

* `"Hello World"` is the returned response.

When you request:

```bash
curl http://localhost:8000/greeting
```

Expected response:

```text
Hello World
```

### 3\. Available HTTP methods

Laravel Rust provides methods for the standard HTTP verbs.

```rust
pub fn routes(route: &mut Router) {

    route.get("/users", users::index);

    route.post("/users", users::store);

    route.put("/users/{user}", users::update);

    route.patch("/users/{user}", users::update);

    route.delete("/users/{user}", users::destroy);

    route.options("/users", users::options);

}
```

### When should you use each method?

| Method  | Use                                |
| ------- | ---------------------------------- |
| GET     | Read data                          |
| POST    | Create data                        |
| PUT     | Replace/update data                |
| PATCH   | Partially update data              |
| DELETE  | Delete data                        |
| OPTIONS | Discover supported request options |

You can also register multiple methods for the same route:

```rust
use laravel::http::Method;

route.on(
    &[Method::GET, Method::POST],
    "/search",
    search::show
);
```

Or accept every HTTP method:

```rust
route.any("/webhooks/stripe", webhooks::stripe);
```

Use `any()` carefully because it accepts all HTTP methods. Laravel Rust

### 4\. Organizing routes into files

In a real application, you shouldn't put every route inside one file.

Laravel Rust uses this structure:

```text
src/
├── app.rs
├── routes/
│   ├── mod.rs
│   ├── web.rs
│   └── api.rs
└── http/
    └── handlers/
        ├── mod.rs
        └── users.rs
```

### Step 1: Create web.rs

```rust
// src/routes/web.rs

use laravel::prelude::*;

pub fn routes(route: &mut Router) {

    route.get("/", async || "Welcome");

    route.get("/about", async || "About us");

}
```

### Step 2: Create api.rs

```rust
// src/routes/api.rs

use laravel::prelude::*;

use crate::http::handlers::users;

pub fn routes(route: &mut Router) {

    route.get("/users", users::index);

    route.get("/users/{user}", users::show);

    route.post("/users", users::store);

}
```

### Step 3: Register route files in app.rs

```rust
Application::configure()
    .with_routing(|routing, _| {
        routing
            .web(routes::web::routes)
            .api(routes::api::routes);
    });
```

What is happening?

* `.web()` registers browser-oriented routes.

* `.api()` registers API routes.

* Both functions receive a router and register their endpoints.

There is an important difference:

| Feature    | Web routes          | API routes              |
| ---------- | ------------------- | ----------------------- |
| Middleware | Web middleware      | API middleware          |
| Sessions   | Available           | Stateless               |
| CSRF       | Included            | Not included by default |
| URL prefix | No automatic prefix | /api                    |

For example, this API route:

```rust
route.get("/users", users::index);
```

Will be accessible at:

```text
GET /api/users
```

You can customize the API prefix:

```rust
routing
    .api(routes::api::routes)
    .api_prefix("/api/v1");
```

Now your endpoint becomes:

```text
GET /api/v1/users
```

Laravel Rust

### 5\. Use handlers instead of closures

In small applications, closures are convenient.

However, in larger applications, keeping all business logic inside route definitions makes the application difficult to maintain.

Instead, Laravel Rust supports handler functions.

Think of handlers as similar to controller methods in Spring Boot.

### Step 1: Create users.rs

```rust
// src/http/handlers/users.rs

use laravel::prelude::*;

pub async fn index() -> String {

    "All users".to_string()

}

pub async fn show() -> String {

    "Single user".to_string()

}

pub async fn store() -> String {

    "User created".to_string()

}
```

### Step 2: Register handlers

```rust
// src/routes/api.rs

use laravel::prelude::*;

use crate::http::handlers::users;

pub fn routes(route: &mut Router) {

    route.get("/users", users::index);

    route.get("/users/{user}", users::show);

    route.post("/users", users::store);

}
```

### How does this work?

HTTP Request

GET /api/users

Router

Matches GET /users

users::index

Executes handler function

HTTP Response

All users

This separation makes your route definitions clean and your application easier to extend. Laravel Rust

### 6\. Redirect routes

Sometimes you want to redirect users from an old URL to a new URL.

For example, your application previously used:

```text
/posts
```

But now you use:

```text
/articles
```

You can redirect the old URL.

```rust
pub fn routes(route: &mut Router) {

    // Temporary redirect (302)
    route.redirect("/here", "/there");

    // Permanent redirect (301)
    route.permanent_redirect("/posts", "/articles");

}
```

### Redirect with route parameters

```rust
route.permanent_redirect(
    "/posts/{post}",
    "/articles/{post}"
);
```

For example:

```text
/posts/10
```

Redirects to:

```text
/articles/10
```

You can also redirect wildcard paths:

```rust
route.permanent_redirect(
    "/blog/{*slug}",
    "https://blog.example.com/{*slug}"
);
```

Laravel Rust

### 7\. Route parameters

Route parameters allow you to capture dynamic values from URLs.

For example:

```text
/users/10
/users/20
/users/30
```

Instead of creating three separate routes, define one:

```rust
route.get("/users/{user}", users::show);
```

### Extract the parameter

Laravel Rust provides the `Params` extractor.

```rust
use laravel::prelude::*;

pub async fn show(Params(id): Params<u64>) -> String {

    format!("User ID: {id}")

}
```

Here:

* `Params` extracts route parameters.

* `u64` defines the expected parameter type.

* `id` stores the extracted value.

For example:

```text
GET /api/users/10
```

Response:

```text
User ID: 10
```

### Multiple parameters

Consider this endpoint:

```text
/posts/10/comments/25
```

Define the route:

```rust
route.get(
    "/posts/{post}/comments/{comment}",
    comments::show
);
```

Handler:

```rust
use laravel::prelude::*;

pub async fn show_comment(
    Params((post, comment)): Params<(u64, u64)>
) -> String {

    format!("Comment {comment} on post {post}")

}
```

If a parameter cannot be parsed into its declared type, the framework returns a 404 instead of executing the handler.

### Wildcard parameters

You can capture the remaining path using `{*path}`.

```rust
route.get("/files/{*path}", files::show);
```

This can match paths such as:

```text
/files/images/profile.png
/files/documents/report.pdf
```

### Optional parameters

You can make a route parameter optional using `?`.

```rust
route.get("/archive/{year?}/{month?}", archive::show);
```

This route can match:

```text
/archive
/archive/2026
/archive/2026/10
```

Use `Option` types in your handler to handle optional values.

Laravel Rust

### 8\. View and Inertia routes

If you only want to display a page without writing a separate handler, you can use `view()` or `inertia()`.

### View route

```rust
route.view("/about", "about");
```

This renders the `about` view.

### Inertia route

```rust
route.inertia("/pricing", "Pricing");
```

This renders the `Pricing` Inertia page component.

These are useful when you don't need additional backend logic to prepare the page.

Laravel Rust

### 9\. Listing all routes

Laravel Rust provides a console command to inspect registered routes.

```bash
laravel route:list
```

Useful options:

```bash
# Show middleware
laravel route:list -v

# Output JSON
laravel route:list --json

# Filter by URL path
laravel route:list --path=admin

# Filter by handler
laravel route:list --handler=users
```

This is particularly useful when debugging API endpoints. Laravel Rust

### 10\. Mini project: User Management API

Let's combine what we've learned into a small project.

Practice project

Project endpoints

| Method | Endpoint          | Handler |
| ------ | ----------------- | ------- |
| GET    | /api/users        | index   |
| GET    | /api/users/{user} | show    |
| POST   | /api/users        | store   |
| PUT    | /api/users/{user} | update  |
| DELETE | /api/users/{user} | destroy |

### users.rs

```rust
use laravel::prelude::*;

pub async fn index() -> String {
    "All users".to_string()
}

pub async fn show(Params(id): Params<u64>) -> String {
    format!("Showing user {id}")
}

pub async fn store() -> String {
    "User created".to_string()
}

pub async fn update(Params(id): Params<u64>) -> String {
    format!("User {id} updated")
}

pub async fn destroy(Params(id): Params<u64>) -> String {
    format!("User {id} deleted")
}
```

### api.rs

```rust
use laravel::prelude::*;

use crate::http::handlers::users;

pub fn routes(route: &mut Router) {

    route.get("/users", users::index);

    route.get("/users/{user}", users::show);

    route.post("/users", users::store);

    route.put("/users/{user}", users::update);

    route.delete("/users/{user}", users::destroy);

}
```

These handlers return simple strings for learning. A real CRUD application would use request extractors, database services and structured responses.

### Test using curl

```bash
# Get all users
curl http://localhost:8000/api/users

# Get one user
curl http://localhost:8000/api/users/10

# Create user
curl -X POST http://localhost:8000/api/users

# Update user
curl -X PUT http://localhost:8000/api/users/10

# Delete user
curl -X DELETE http://localhost:8000/api/users/10
```

### 11\. Practice checklist

Your learning progress

### 0/11

Understand HTTP methods (GET, POST, PUT, PATCH, DELETE)

Create a GET /hello route

Create web.rs and api.rs

Register routes in app.rs

Create a users handler module

Implement route parameters using Params<u64>

Implement multiple route parameters

Create an optional route parameter

Implement a redirect route

Inspect routes using route:list

Build the User Management API

Reset progress

### 12\. What should you learn next?

The natural learning order from the official documentation is:

* Routing

    Current tutorial

    Route definitions, methods and parameters.

* Handlers

    Separate request-handling logic into functions.

* Requests

    Extract query parameters, headers and request bodies.

* Responses

    Return JSON, redirects and HTTP status codes.

* Middleware

    Authentication, logging and request filtering.

* Validation

    Validate incoming API data.

My recommendation: Learn Handlers next, then Requests and Responses. This will give you the foundation to build REST APIs with Laravel Rust, similar to how you build REST APIs using Spring Boot.

Official reference: [Laravel Rust Routing Documentation](https://laravel.com/rust/docs/routing?utm_source=chatgpt.com).
