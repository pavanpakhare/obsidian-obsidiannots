### Angular Cheatsheet

A practical Angular cheatsheet covering Angular 17+ / modern Angular, including components, signals, routing, forms, HTTP, directives, services and CLI commands.

### 1\. Angular CLI commands

| Command                         | Description            |
| ------------------------------- | ---------------------- |
| ng new my-app                   | Create project         |
| ng serve                        | Run development server |
| ng serve -o                     | Open browser           |
| ng build                        | Build project          |
| ng test                         | Run tests              |
| ng generate component home      | Create component       |
| ng generate service user        | Create service         |
| ng generate directive highlight | Create directive       |
| ng generate pipe currency       | Create pipe            |
| ng generate guard auth          | Create route guard     |
| ng generate interface user      | Create interface       |
| ng add package-name             | Add Angular package    |

Shortcuts:

```bash
ng g c components/home
ng g s services/user
ng g d directives/highlight
ng g p pipes/custom
ng g guard guards/auth
```

### 2\. Angular project structure

```text
src/
 ├── app/
 │    ├── components/
 │    ├── services/
 │    ├── models/
 │    ├── guards/
 │    ├── interceptors/
 │    ├── app.component.ts
 │    ├── app.routes.ts
 │    └── app.config.ts
 ├── assets/
 ├── index.html
 └── main.ts
```

### 3\. Component

Components control UI and application logic.

Create component:

```bash
ng g c components/user
```

user.component.ts

```typescript
import { Component } from '@angular/core';

@Component({
  selector: 'app-user',
  standalone: true,
  templateUrl: './user.component.html'
})
export class UserComponent {
  name = 'Pavan';

  sayHello() {
    console.log('Hello');
  }
}
```

user.component.html

```html
<h1>{{ name }}</h1>
<button (click)="sayHello()">Click</button>
```

### 4\. Data binding

| Binding       | Syntax             | Purpose        |
| ------------- | ------------------ | -------------- |
| Interpolation | {{ name }}         | Display data   |
| Property      | [value]="name"     | Set property   |
| Event         | (click)="save()"   | Handle event   |
| Two-way       | [(ngModel)]="name" | Bind both ways |

Example:

```html
<h2>{{ username }}</h2>

<input [value]="username">

<button (click)="updateUser()">
  Update
</button>

<input [(ngModel)]="username">
```

For `ngModel`, import `FormsModule`.

### 5\. Control flow

Modern Angular uses `@if`, `@for`, and `@switch`.

If / else

```html
@if (isLoggedIn) {
  <h2>Welcome</h2>
} @else {
  <h2>Please Login</h2>
}
```

For loop

```html
@for (user of users; track user.id) {
  <p>{{ user.name }}</p>
} @empty {
  <p>No users found</p>
}
```

Switch

```html
@switch (role) {
  @case ('admin') {
    <p>Admin</p>
  }
  @case ('user') {
    <p>User</p>
  }
  @default {
    <p>Guest</p>
  }
}
```

### 6\. Directives

Directives change the behavior or appearance of HTML.

| Directive | Purpose                        |
| --------- | ------------------------------ |
| ngIf      | Conditional rendering (legacy) |
| ngFor     | Loop (legacy)                  |
| ngClass   | Dynamic CSS classes            |
| ngStyle   | Dynamic inline styles          |
| ngModel   | Two-way binding                |

Examples:

```html
<p [ngClass]="{'active': isActive}">
  Hello
</p>

<p [ngStyle]="{'color': textColor}">
  Angular
</p>
```

### 7\. Signals (modern Angular)

Signals provide reactive state management.

```typescript
import { Component, signal, computed } from '@angular/core';

@Component({
  selector: 'app-counter',
  template: `
    <h2>{{ count() }}</h2>
    <h3>{{ doubleCount() }}</h3>

    <button (click)="increment()">+</button>
  `
})
export class CounterComponent {

  count = signal(0);

  doubleCount = computed(() => this.count() * 2);

  increment() {
    this.count.update(value => value + 1);
  }
}
```

| Method     | Purpose          |
| ---------- | ---------------- |
| signal()   | Create state     |
| set()      | Replace value    |
| update()   | Update value     |
| computed() | Derived state    |
| effect()   | Run side effects |

```typescript
count.set(10);

count.update(v => v + 1);

const total = computed(() => price() * quantity());
```

### 8\. Services and Dependency Injection

Services share business logic and data between components.

```bash
ng g s services/user
```

user.service.ts

```typescript
import { Injectable } from '@angular/core';

@Injectable({
  providedIn: 'root'
})
export class UserService {

  getUsers() {
    return [
      { id: 1, name: 'John' },
      { id: 2, name: 'David' }
    ];
  }
}
```

Component

```typescript
import { Component, inject } from '@angular/core';
import { UserService } from './user.service';

@Component({
  selector: 'app-users',
  template: `
    @for (user of users; track user.id) {
      <p>{{ user.name }}</p>
    }
  `
})
export class UsersComponent {

  private userService = inject(UserService);

  users = this.userService.getUsers();
}
```

### 9\. Routing

app.routes.ts

```typescript
import { Routes } from '@angular/router';

export const routes: Routes = [
  {
    path: '',
    loadComponent: () =>
      import('./home/home.component')
        .then(m => m.HomeComponent)
  },
  {
    path: 'users',
    loadComponent: () =>
      import('./users/users.component')
        .then(m => m.UsersComponent)
  },
  {
    path: '**',
    redirectTo: ''
  }
];
```

app.component.html

```html
<nav>
  <a routerLink="/">Home</a>
  <a routerLink="/users">Users</a>
</nav>

<router-outlet />
```

Remember to import `RouterLink` and `RouterOutlet` in standalone components.

Navigation from TypeScript:

```typescript
private router = inject(Router);

goToUsers() {
  this.router.navigate(['/users']);
}
```

### 10\. Forms

Template-driven forms

```typescript
import { FormsModule } from '@angular/forms';
```

```html
<form #userForm="ngForm" (ngSubmit)="submit()">

  <input
    name="username"
    [(ngModel)]="username"
    required
  >

  <button [disabled]="userForm.invalid">
    Submit
  </button>

</form>
```

Reactive forms

```typescript
import {
  FormGroup,
  FormControl,
  Validators,
  ReactiveFormsModule
} from '@angular/forms';

form = new FormGroup({
  username: new FormControl('', Validators.required),
  email: new FormControl('', [
    Validators.required,
    Validators.email
  ])
});

submit() {
  console.log(this.form.value);
}
```

```html
<form [formGroup]="form" (ngSubmit)="submit()">

  <input formControlName="username">
  <input formControlName="email">

  <button [disabled]="form.invalid">Submit</button>

</form>
```

### 11\. HTTP Client and REST API

Import `provideHttpClient()` in application providers.

```typescript
// app.config.ts
import { provideHttpClient } from '@angular/common/http';

export const appConfig = {
  providers: [
    provideHttpClient()
  ]
};
```

Service

```typescript
import { HttpClient } from '@angular/common/http';
import { inject, Injectable } from '@angular/core';

@Injectable({
  providedIn: 'root'
})
export class UserService {

  private http = inject(HttpClient);

  private api = 'http://localhost:8080/api/users';

  getUsers() {
    return this.http.get<any[]>(this.api);
  }

  getUser(id: number) {
    return this.http.get(`${this.api}/${id}`);
  }

  createUser(user: any) {
    return this.http.post(this.api, user);
  }

  updateUser(id: number, user: any) {
    return this.http.put(`${this.api}/${id}`, user);
  }

  deleteUser(id: number) {
    return this.http.delete(`${this.api}/${id}`);
  }
}
```

Component subscription

```typescript
users: any[] = [];

loadUsers() {
  this.userService.getUsers().subscribe({
    next: data => this.users = data,
    error: err => console.error(err)
  });
}
```

### 12\. RxJS operators

RxJS handles asynchronous data streams.

| Operator        | Purpose                          |
| --------------- | -------------------------------- |
| map()           | Transform data                   |
| filter()        | Filter data                      |
| tap()           | Side effects                     |
| switchMap()     | Switch to new observable         |
| mergeMap()      | Run concurrent inner observables |
| concatMap()     | Execute sequentially             |
| debounceTime()  | Delay emissions                  |
| catchError()    | Handle errors                    |
| retry()         | Retry failed requests            |
| take()          | Take limited values              |
| combineLatest() | Combine latest values            |

Example:

```typescript
this.http.get<any[]>('/api/users')
  .pipe(
    map(users => users.filter(u => u.active)),
    catchError(error => {
      console.error(error);
      return of([]);
    })
  )
  .subscribe(users => {
    console.log(users);
  });
```

### 13\. Parent-child communication

Parent component

```html
<app-user
  [username]="name"
  (userSelected)="handleUser($event)"
/>
```

Child component

```typescript
import { Component, input, output } from '@angular/core';

@Component({
  selector: 'app-user',
  template: `
    <h2>{{ username() }}</h2>
    <button (click)="selectUser()">Select</button>
  `
})
export class UserComponent {

  username = input('');

  userSelected = output<string>();

  selectUser() {
    this.userSelected.emit(this.username());
  }
}
```

| Decorator/API | Purpose                   |
| ------------- | ------------------------- |
| input()       | Receive parent data       |
| output()      | Send events to parent     |
| @Input()      | Traditional input         |
| @Output()     | Traditional output        |
| EventEmitter  | Traditional event emitter |

### 14\. Pipes

Pipes transform values in templates.

```html
{{ username | uppercase }}

{{ username | lowercase }}

{{ today | date:'dd/MM/yyyy' }}

{{ price | currency:'INR' }}

{{ percentage | percent }}

{{ users | json }}
```

Create custom pipe:

```bash
ng g p pipes/reverse
```

```typescript
import { Pipe, PipeTransform } from '@angular/core';

@Pipe({ name: 'reverse' })
export class ReversePipe implements PipeTransform {
  transform(value: string): string {
    return value.split('').reverse().join('');
  }
}
```

### 15\. Route Guards

Protect routes from unauthorized access.

```typescript
import { CanActivateFn, Router } from '@angular/router';
import { inject } from '@angular/core';

export const authGuard: CanActivateFn = () => {
  const router = inject(Router);

  const loggedIn = !!localStorage.getItem('token');

  return loggedIn ? true : router.createUrlTree(['/login']);
};
```

Use it:

```typescript
{
  path: 'dashboard',
  canActivate: [authGuard],
  loadComponent: () =>
    import('./dashboard/dashboard.component')
      .then(m => m.DashboardComponent)
}
```

Note: Real authorization must also be enforced by your backend.

### 16\. HTTP Interceptor

Useful for attaching JWT tokens to API requests.

```typescript
import { HttpInterceptorFn } from '@angular/common/http';

export const authInterceptor: HttpInterceptorFn = (req, next) => {

  const token = localStorage.getItem('token');

  if (token) {
    req = req.clone({
      setHeaders: {
        Authorization: `Bearer ${token}`
      }
    });
  }

  return next(req);
};
```

Register:

```typescript
provideHttpClient(
  withInterceptors([authInterceptor])
)
```

Import `withInterceptors` from `@angular/common/http`.

### 17\. Lifecycle hooks

| Hook                 | Purpose                  |
| -------------------- | ------------------------ |
| ngOnInit()           | Component initialization |
| ngOnChanges()        | Input changes            |
| ngDoCheck()          | Custom change detection  |
| ngAfterViewInit()    | View initialized         |
| ngAfterContentInit() | Content initialized      |
| ngOnDestroy()        | Cleanup                  |

Example:

```typescript
import { Component, OnInit, OnDestroy } from '@angular/core';

export class UserComponent implements OnInit, OnDestroy {

  ngOnInit() {
    console.log('Initialized');
  }

  ngOnDestroy() {
    console.log('Destroyed');
  }
}
```

### 18\. Angular interview quick revision

| Question              | Short answer                        |
| --------------------- | ----------------------------------- |
| What is Angular?      | TypeScript-based frontend framework |
| What is SPA?          | Single Page Application             |
| What is component?    | Reusable UI building block          |
| What is module?       | Traditional grouping mechanism      |
| What is service?      | Shared business logic               |
| What is DI?           | Dependency Injection                |
| What is Observable?   | Asynchronous data stream            |
| What is signal?       | Reactive state container            |
| What is lazy loading? | Load code when required             |
| What is interceptor?  | HTTP request/response middleware    |
| What is guard?        | Controls route access               |
| What is pipe?         | Transforms template data            |
| What is directive?    | Changes DOM behavior/appearance     |

### 19\. Angular + Spring Boot integration

### Full-stack request flow

Angular Frontend

Component → Service → HttpClient

HTTP / JSON

Spring Boot Backend

Controller → Service → Repository

PostgreSQL

Example API endpoints:

```text
GET     /api/users
GET     /api/users/{id}
POST    /api/users
PUT     /api/users/{id}
DELETE  /api/users/{id}
```

