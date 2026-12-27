### Laravel Go Routing Tutorial

This tutorial is based on the official [Laravel Go – Routing documentation](https://laravel.com/go/docs/routing?utm_source=chatgpt.com).

Important: This is the Go implementation of Laravel, not PHP Laravel. You will write Go code using Laravel Go's routing package.

We'll build a small REST API for a User Management System and learn routing concepts step by step.

### 1\. What is routing?

Routing determines which function handles an incoming HTTP request.

For example:

| HTTP method | URL       | Purpose       |
| ----------- | --------- | ------------- |
| GET         | /users    | Get all users |
| GET         | /users/10 | Get one user  |
| POST        | /users    | Create user   |
| PUT         | /users/10 | Replace user  |
| PATCH       | /users/10 | Update user   |
| DELETE      | /users/10 | Delete user   |

The basic flow:

Client request

GET /users/10

Router

Matches HTTP method and URL

Handler

Executes application logic

HTTP Response

JSON / HTML / Text

### 2\. Basic routing

The simplest route pairs a URL with a function.

routes/web.go

```go
package routes

import (
    "go.laravel.com/config"
    "go.laravel.com/routing"
    "go.laravel.com/web"
)

func Web(route *routing.Router, cfg *config.Config) {

    route.Get("/greeting", func(r *web.Request) *web.Response {
        return web.Text("Hello World")
    })

}
```

Understand the important parts:

* `route.Get()` registers a GET route.

* `/greeting` is the URL path.

* `func(r *web.Request)` is the handler function.

* `web.Text()` creates a text response.

* `*web.Response` is the response returned to the client.

When you visit:

```http
GET /greeting
```

Response:

```text
Hello World
```

### 2.1 Available HTTP methods

Laravel Go supports these router methods:

```go
route.Get("/users", users.Index)

route.Post("/users", users.Store)

route.Put("/users/{user}", users.Update)

route.Patch("/users/{user}", users.PartialUpdate)

route.Delete("/users/{user}", users.Destroy)

route.Options("/users", users.Options)
```

You can also register multiple HTTP methods:

```go
import "net/http"

route.Match(
    []string{
        http.MethodGet,
        http.MethodPost,
    },
    "/search",
    search.Show,
)
```

Or accept all methods:

```go
route.Any("/webhooks/stripe", webhooks.Stripe)
```

Use `Any` carefully because it accepts every HTTP method.

### 3\. Route files: Web and API

Laravel Go organizes routes using functions in the `routes` package.

| Route function | Purpose                                       |
| -------------- | --------------------------------------------- |
| Web            | Browser-based routes                          |
| API            | Stateless API routes                          |
| Bare           | Routes without the default web/API middleware |

Web routes

File: `routes/web.go`

```go
func Web(route *routing.Router, cfg *config.Config) {

    route.Get("/", home.Index)

    route.Get("/about", about.Index)

}
```

Web routes use the web middleware group, which provides session, encrypted cookies and CSRF protection.

API routes

File: `routes/api.go`

```go
func API(route *routing.Router, cfg *config.Config) {

    route.Get("/users", users.Index)

    route.Post("/users", users.Store)

}
```

API routes are stateless by default and receive the `/api` prefix.

For example:

```text
/users  → /api/users
```

You can change the API prefix in `bootstrap/app.go`:

```go
Routes: laravel.Routes{
    Web:       routes.Web,
    API:       routes.API,
    APIPrefix: "/api/v1",
},
```

Now your API endpoints start with `/api/v1`.

Bare routes

Useful for webhooks that shouldn't use the normal web session or CSRF middleware.

```go
Routes: laravel.Routes{
    Web:  routes.Web,
    API:  routes.API,
    Bare: routes.Webhooks,
},
```

Example:

```go
func Webhooks(route *routing.Router, cfg *config.Config) {

    route.Post("/webhooks/stripe", webhooks.Stripe)

}
```

You are responsible for applying the appropriate security middleware to these routes. Laravel Go

### 4\. Route parameters

Route parameters allow you to capture values from a URL.

For example:

```text
/users/10
/users/25
/users/100
```

Instead of creating three routes, create one dynamic route.

routes/web.go

```go
route.Get("/users/{user}", users.Show)
```

handlers/users/users.go

```go
package users

import (
    "fmt"
    "go.laravel.com/web"
)

func Show(r *web.Request) *web.Response {

    id := r.PathValue("user")

    return web.Text("User ID: " + id)
}
```

Now:

```http
GET /users/10
```

Response:

```text
User ID: 10
```

### 4.1 PathValue vs PathInt

Laravel Go provides two useful methods.

| Method      | Return type  | Purpose                |
| ----------- | ------------ | ---------------------- |
| PathValue() | string       | Read parameter         |
| PathInt()   | int64, error | Read integer parameter |

Example:

```go
func Show(r *web.Request) *web.Response {

    id, err := r.PathInt("user")

    if err != nil {
        return web.Fail(err)
    }

    return web.Text(fmt.Sprintf("User ID: %d", id))
}
```

If the URL contains a non-integer ID, `PathInt()` returns an error, which `web.Fail()` converts into a 404 response.

### 4.2 Multiple parameters

You can capture multiple URL segments.

```go
route.Get(
    "/posts/{post}/comments/{comment}",
    comments.Show,
)
```

Handler:

```go
func Show(r *web.Request) *web.Response {

    post := r.PathValue("post")
    comment := r.PathValue("comment")

    return web.Text(
        "Post: " + post +
        " Comment: " + comment,
    )
}
```

Example:

```text
/posts/10/comments/5
```

Output:

```text
Post: 10 Comment: 5
```

### 4.3 Optional parameters

Sometimes a parameter isn't required.

Use `?` after the parameter name.

```go
route.Get(
    "/archive/{year?}/{month?}",
    archive.Show,
)
```

This route supports:

```text
/archive
/archive/2026
/archive/2026/10
```

Handler:

```go
func Show(r *web.Request) *web.Response {

    year := r.PathValue("year")

    if year == "" {
        return web.Text("All archives")
    }

    month := r.PathValue("month")

    return web.Text(
        "Year: " + year +
        " Month: " + month,
    )
}
```

Remember:

* Optional parameters must come at the end.

* Missing parameters return an empty string.

### 4.4 Restricting parameter values

Suppose your application only accepts numeric user IDs.

You can restrict parameters using `Where()`.

```go
route.Get(
    "/users/{id}",
    users.Show,
).Where("id", routing.Number)
```

Laravel Go also provides predefined constraints and custom regular expressions.

Example:

```go
route.Get(
    "/posts/{slug}",
    posts.Show,
).Where("slug", `[a-z0-9-]+`)
```

This restricts the slug to lowercase letters, numbers and hyphens.

You can apply constraints to an entire route group:

```go
admin := route.Prefix("/admin").
    Where("id", routing.Number)

admin.Get("/users/{id}", adminusers.Show)
admin.Get("/teams/{id}", adminteams.Show)
```

### 4.5 Wildcard parameters

Use `{path...}` when you want to capture multiple URL segments.

```go
route.Get("/files/{path...}", files.Show)
```

Example:

```text
/files/images/profile.png
```

The handler can read the complete captured path:

```go
func Show(r *web.Request) *web.Response {

    path := r.PathValue("path")

    return web.Text(path)
}
```

Output:

```text
images/profile.png
```

Be careful when using wildcard paths to access files. Use Go's `os.OpenInRoot` for safe file access within a designated directory.

### 4.6 Route matching priority

Laravel Go selects the most specific matching route, rather than simply using the first registered route.

For example:

```go
route.Get("/users/{user}", users.Show)

route.Get("/users/create", users.Create)
```

`/users/create` matches the fixed route, not the dynamic user route.

General priority:

* Fixed URL segments.

* Regular parameters.

* Wildcard parameters.

If two routes have equal specificity and conflict, Laravel Go reports the conflict when the application starts. Laravel Go +2

### 5\. Models in route parameters

This is particularly useful when working with database models.

Suppose you have a `Post` model and want to retrieve a post using its ID.

Route:

```go
route.Get("/posts/{post}", posts.Show)
```

Handler:

```go
package posts

import (
    "go.laravel.com/model"
    "go.laravel.com/web"

    "app/models"
)

func Show(r *web.Request) *web.Response {

    post, err := model.FromRoute[models.Post](r)

    if err != nil {
        return web.Fail(err)
    }

    return web.JSON(post)
}
```

What happens here?

* Client requests `/posts/10`.

* Router extracts `post = 10`.

* `model.FromRoute[models.Post]` finds the corresponding model.

* If found, it returns the model.

* If not found, the error becomes a 404 response.

You can also retrieve a model using a slug:

```go
route.Get("/blog/{post:slug}", posts.Show)
```

And explicitly specify a parameter name:

```go
post, err := model.FromRoute[models.Post](r, "article")
```

This is useful when the route parameter is called `{article}` instead of `{post}`. Laravel Go +1

### 6\. Named routes

Named routes let you refer to a route by its name instead of hardcoding its URL everywhere.

Example:

```go
route.Get(
    "/users/{user}",
    users.Show,
).Name("users.show")
```

Now the route has the name:

```text
users.show
```

### Generate URL using route name

```go
import "go.laravel.com/urls"

link, err := urls.Route(r, "users.show", 7)

if err != nil {
    return web.Fail(err)
}
```

Generated URL:

```text
http://localhost/users/7
```

### Redirect using route name

```go
return web.RedirectRoute("users.show", 7)
```

Why use named routes?

Imagine changing:

```text
/users/{user}
```

to:

```text
/members/{user}
```

If you generate links using named routes, you don't need to manually update every URL reference.

### Named routes with multiple parameters

```go
route.Get(
    "/posts/{post}/comments/{comment}",
    comments.Show,
).Name("comments.show")
```

Generate its URL:

```go
link, err := urls.Route(
    r,
    "comments.show",
    "post", 42,
    "comment", 7,
)
```

You can also use `urls.Params` to provide a parameter map. Laravel Go +1

### 7\. Route groups

Route groups are useful when multiple routes share common configuration.

For example, an admin panel may have:

```text
/admin
/admin/users
/admin/products
/admin/orders
```

All these routes should require authentication.

Instead of repeating middleware on every route, create a group.

### 7.1 Prefix groups

```go
admin := route.Prefix("/admin")

admin.Get("/", dashboard.Show)

admin.Get("/users", adminusers.Index)

admin.Get("/products", adminproducts.Index)
```

The prefix is automatically added to every route.

### 7.2 Middleware groups

Let's protect the admin routes.

```go
import "go.laravel.com/auth"

admin := route.Prefix("/admin").
    Middleware(auth.Authenticate{})

admin.Get("/", dashboard.Show)

admin.Get("/users", adminusers.Index)

admin.Get("/products", adminproducts.Index)
```

Now all these routes require authentication.

### 7.3 Group function

You can also define groups using `Group()`.

```go
route.Prefix("/admin").
    Middleware(auth.Authenticate{}).
    Group(func(route *routing.Router) {

        route.Get("/", dashboard.Show)

        route.Get("/users", adminusers.Index)

        route.Get("/products", adminproducts.Index)

    })
```

### 7.4 Middleware on individual routes

Sometimes one route requires additional middleware.

```go
admin := route.Prefix("/admin").
    Middleware(auth.Authenticate{})

admin.Get("/", dashboard.Show)

admin.Get("/billing", billing.Show).
    Middleware(auth.RequireVerifiedEmail{})
```

Here:

* All admin routes require authentication.

* Billing additionally requires a verified email.

### 7.5 Remove middleware from a route

Use `Without()` when one route should skip middleware inherited from its group.

```go
admin := route.Prefix("/admin").
    Middleware(auth.Authenticate{})

admin.Get("/", dashboard.Show)

admin.Get("/status", status.Show).
    Without(auth.Authenticate{})
```

Use this carefully: the status route is now accessible without that authentication middleware.

### 7.6 Route name prefixes

```go
admin := route.Prefix("/admin").
    Name("admin.")

admin.Get("/users", adminusers.Index).
    Name("users.index")
```

Full route name:

```text
admin.users.index
```

### 7.7 Domain routing

You can also group routes based on the domain.

```go
route.Domain("admin.example.com").
    Group(func(route *routing.Router) {

        route.Get("/dashboard", admin.Dashboard)

    })
```

Useful for multi-tenant applications:

```go
route.Domain("{account}.example.com").
    Group(func(route *routing.Router) {

        route.Get("/users/{user}", users.Show)

    })
```

For example:

```text
acme.example.com/users/42
```

Read the domain parameter:

```go
func Show(r *web.Request) *web.Response {

    account := r.PathValue("account")
    user := r.PathValue("user")

    return web.Text(
        "Account: " + account +
        " User: " + user,
    )
}
```

Laravel Go +2

### 8\. Resource routes

Resource routes are one of the most useful features when building REST APIs.

Instead of defining seven routes manually, you can register them using `Resource()`.

Example:

```go
route.Resource("users", routing.Resource{
    Index:   users.Index,
    Create:  users.Create,
    Store:   users.Store,
    Show:    users.Show,
    Edit:    users.Edit,
    Update:  users.Update,
    Destroy: users.Destroy,
})
```

### 8.1 Automatically generated routes

| Action  | HTTP method | URL                | Route name    |
| ------- | ----------- | ------------------ | ------------- |
| Index   | GET         | /users             | users.index   |
| Create  | GET         | /users/create      | users.create  |
| Store   | POST        | /users             | users.store   |
| Show    | GET         | /users/{user}      | users.show    |
| Edit    | GET         | /users/{user}/edit | users.edit    |
| Update  | PUT/PATCH   | /users/{user}      | users.update  |
| Destroy | DELETE      | /users/{user}      | users.destroy |

You only need to provide the handlers you actually want.

For example, an API that only lists and shows users:

```go
route.Resource("users", routing.Resource{
    Index: users.Index,
    Show:  users.Show,
})
```

### 8.2 Nested resources

Suppose you have:

* Users

* Posts belonging to users

You can create nested resource routes.

```go
route.Prefix("/users/{user}").
    Name("users.").
    Resource("posts", routing.Resource{
        Index:   posts.Index,
        Create:  posts.Create,
        Store:   posts.Store,
        Show:    posts.Show,
        Update:  posts.Update,
        Destroy: posts.Destroy,
    })
```

Example URLs:

```text
GET    /users/10/posts
POST   /users/10/posts
GET    /users/10/posts/5
PUT    /users/10/posts/5
DELETE /users/10/posts/5
```

Route names include the parent prefix.

For example:

```text
users.posts.index
users.posts.show
```

### 8.3 Singleton resources

Sometimes a resource doesn't need an ID.

For example, each logged-in user has one profile.

```go
route.Singleton("profile", routing.Singleton{
    Show:   profile.Show,
    Edit:   profile.Edit,
    Update: profile.Update,
})
```

Generated routes:

```text
GET   /profile
GET   /profile/edit
PUT   /profile
PATCH /profile
```

Unlike normal resources, singleton resources don't have an `Index` action.

### 8.4 Middleware on selected resource actions

You might want authenticated users to view photos, but only verified users to modify them.

```go
signedIn := route.Middleware(auth.Authenticate{})

signedIn.Resource("photos", routing.Resource{
    Index: photos.Index,
    Show:  photos.Show,
})

signedIn.
    Middleware(auth.RequireVerifiedEmail{}).
    Resource("photos", routing.Resource{
        Store:   photos.Store,
        Update:  photos.Update,
        Destroy: photos.Destroy,
    })
```

This separates access requirements for reading and modifying resources.

Laravel Go +2

### 9\. Redirect routes

Sometimes you want to redirect users from an old URL to a new URL.

Laravel Go provides two methods.

Temporary redirect (302)

```go
route.Redirect("/old-page", "/new-page")
```

Permanent redirect (301)

```go
route.PermanentRedirect("/old-page", "/new-page")
```

Example:

```go
route.PermanentRedirect(
    "/posts/{post}",
    "/articles/{post}",
)
```

Now an old URL such as:

```text
/posts/10
```

redirects to:

```text
/articles/10
```

You can also use wildcard parameters:

```go
route.PermanentRedirect(
    "/blog/{slug...}",
    "https://blog.example.com/{slug...}",
)
```

### 10\. View and Inertia routes

If a page doesn't need application logic, you don't need to create a handler.

### View route

```go
route.View("/about", "about", nil)
```

This renders the `about` view.

You can also pass data:

```go
route.View("/about", "about", map[string]any{
    "title": "About Us",
})
```

### Inertia route

```go
route.Inertia("/pricing", "Pricing")
```

This renders the `Pricing` Inertia page component.

Use handlers when you need database data, request information or business logic. Laravel Go

### 11\. Fallback routes

What happens when a user visits a URL that doesn't exist?

Example:

```text
/unknown-page
```

Normally, Laravel Go returns a 404 response.

You can customize this using `Fallback()`.

```go
route.Fallback(pages.NotFound)
```

Example handler:

```go
package pages

import (
    "net/http"
    "go.laravel.com/web"
)

func NotFound(r *web.Request) *web.Response {

    return web.Abort(http.StatusNotFound)

}
```

Important:

* Fallback handles GET and HEAD requests.

* A web fallback only handles paths within its route group's prefix.

* Unknown API paths already receive JSON 404 responses.

* Existing files in the public directory are served before the fallback.

### 12\. Form method spoofing

HTML forms traditionally support GET and POST, but your backend may need PUT, PATCH or DELETE.

Laravel Go supports method spoofing.

For example, a form can submit POST while specifying its intended method through a hidden `_method` field.

```html
<form action="/users/10" method="POST">
    <input type="hidden" name="_method" value="DELETE">

    <button type="submit">Delete User</button>
</form>
```

The application processes the request as DELETE.

This is particularly useful when building browser-based applications.

### 13\. Accessing the current route

Sometimes middleware or handlers need information about the route that matched the request.

Use:

```go
current := r.Route()
```

You can inspect:

```go
current.Name
current.URI
current.Handler
```

Example:

```go
func Show(r *web.Request) *web.Response {

    current := r.Route()

    return web.JSON(map[string]any{
        "name":    current.Name,
        "uri":     current.URI,
        "handler": current.Handler,
    })
}
```

### Check route names

Use `RouteIs()`:

```go
if r.RouteIs("admin.*") {
    // Admin route
}
```

The `*` matches any text.

This is useful when building authorization or navigation logic.

### 14\. Request limits

Laravel Go protects your application against excessively large request bodies.

Default limits:

| Limit   | Default |
| ------- | ------- |
| Body    | 2 MiB   |
| Uploads | 16 MiB  |
| Fields  | 1000    |
| Files   | 20      |

If a request exceeds its configured limit, the server returns HTTP `413 Content Too Large`.

### Increase upload limit

Suppose your application accepts video uploads up to 512 MiB.

```go
import "go.laravel.com/web"

route.Post(
    "/videos",
    videos.Store,
).Limits(web.Limits{
    Uploads: 512 << 20,
})
```

`512 << 20` means 512 MiB.

### Remove a body limit for streaming

```go
route.Post(
    "/streams",
    streams.Ingest,
).Limits(web.Limits{
    Body: web.NoLimit,
})
```

Only remove limits when your handler safely manages streamed input.

You can also configure limits for an entire route group.

### 15\. Other routing features

The official documentation also covers these topics:

| Feature        | Purpose                               |
| -------------- | ------------------------------------- |
| Timeouts       | Limit how long a request can run      |
| CORS           | Control cross-origin requests         |
| Health route   | Provide an endpoint for health checks |
| Domain routing | Route requests using hostnames        |
| Route listing  | Inspect registered routes             |

### Inspect all routes

Use the Laravel console command:

```bash
laravel route:list
```

Show middleware:

```bash
laravel route:list --middleware
```

Filter routes:

```bash
laravel route:list --path=admin
```

```bash
laravel route:list --name=users
```

```bash
laravel route:list --method=POST
```

JSON output:

```bash
laravel route:list --json
```

This is particularly useful when debugging larger applications. Laravel Go +2

### 16\. Practical project: User Management REST API

Now let's combine what you've learned.

We will create these endpoints:

| Method | Endpoint          | Function    |
| ------ | ----------------- | ----------- |
| GET    | /api/users        | List users  |
| GET    | /api/users/{user} | Get user    |
| POST   | /api/users        | Create user |
| PUT    | /api/users/{user} | Update user |
| DELETE | /api/users/{user} | Delete user |
| GET    | /api/admin/users  | Admin users |

### Suggested project structure

```text
my-app/
│
├── bootstrap/
│   └── app.go
│
├── routes/
│   ├── web.go
│   └── api.go
│
├── handlers/
│   └── users/
│       └── users.go
│
└── models/
    └── user.go
```

### Step 1: Define API routes

`routes/api.go`

```go
package routes

import (
    "go.laravel.com/config"
    "go.laravel.com/routing"

    "app/handlers/users"
)

func API(route *routing.Router, cfg *config.Config) {

    route.Resource("users", routing.Resource{
        Index:   users.Index,
        Show:    users.Show,
        Store:   users.Store,
        Update:  users.Update,
        Destroy: users.Destroy,
    })

}
```

### Step 2: Create handlers

`handlers/users/users.go`

```go
package users

import (
    "fmt"
    "go.laravel.com/web"
)

func Index(r *web.Request) *web.Response {

    return web.JSON([]string{
        "John",
        "Alex",
        "David",
    })
}

func Show(r *web.Request) *web.Response {

    id := r.PathValue("user")

    return web.JSON(map[string]any{
        "id": id,
        "name": "John",
    })
}

func Store(r *web.Request) *web.Response {

    return web.Text("User created")
}

func Update(r *web.Request) *web.Response {

    id := r.PathValue("user")

    return web.Text(
        fmt.Sprintf("User %s updated", id),
    )
}

func Destroy(r *web.Request) *web.Response {

    id := r.PathValue("user")

    return web.Text(
        fmt.Sprintf("User %s deleted", id),
    )
}
```

This is a routing demonstration; the handlers use sample data rather than database persistence.

### Step 3: Register API routes

In `bootstrap/app.go`, register your route functions:

```go
Routes: laravel.Routes{
    Web: routes.Web,
    API: routes.API,
    Health: "/up",
},
```

### Step 4: Test with curl

```bash
# Get all users
curl http://localhost:8000/api/users

# Get user
curl http://localhost:8000/api/users/10

# Create user
curl -X POST http://localhost:8000/api/users

# Update user
curl -X PUT http://localhost:8000/api/users/10

# Delete user
curl -X DELETE http://localhost:8000/api/users/10
```

### 17\. Routing learning checklist

Use this checklist to track your progress.

Your learning progress

### 0/30

1. Fundamentals

Understand HTTP routing

Create GET and POST routes

Use PUT, PATCH and DELETE

Understand Web, API and Bare routes

Create handlers

2. Dynamic routing

PathValue and PathInt

Multiple route parameters

Optional parameters

Wildcard parameters

Parameter constraints

Model binding

3. Advanced routing

Named routes and URL generation

Route prefixes

Middleware groups

Route name prefixes

Domain routing

Nested resources

Singleton resources

Fallback routes

4. Production concepts

Redirect routes

Request limits

Timeouts

CORS

Health endpoints

Route listing and debugging

5. Practical project

Build User REST API

Test endpoints using curl

Add database integration

Add authentication middleware

Add validation and error handling

Reset checklist

### 18\. Official documentation

Keep these references handy:

* [Laravel Go – Routing](https://laravel.com/go/docs/routing?utm_source=chatgpt.com)

* [Laravel Go – Handlers](https://laravel.com/go/docs/handlers?utm_source=chatgpt.com)

* [Laravel Go – Middleware](https://laravel.com/go/docs/middleware?utm_source=chatgpt.com)

* [Laravel Go – Requests](https://laravel.com/go/docs/requests?utm_source=chatgpt.com)

* [Laravel Go – Responses](https://laravel.com/go/docs/responses?utm_source=chatgpt.com)

* [Laravel Go – URL Generation](https://laravel.com/go/docs/url-generation?utm_source=chatgpt.com)

My recommended learning order: Routing → Handlers → Requests → Responses → Middleware → Validation → Database → Models.

This order will help you understand how Laravel Go builds a backend application, especially if you're already familiar with Go and Spring Boot.
