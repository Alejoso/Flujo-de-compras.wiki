The following programming rules define the development practices that must be followed during the implementation of the project. These rules are based on clean code principles and Laravel best practices to maintain a well-structured, maintainable, and scalable system.

If a team member pushes code that does not follow these rules, the code must be corrected according to the guidelines defined in this documentation.

---

# 1. Controllers

Controllers must act as intermediaries between the application's logic and the views.

Rules:

- Controllers must not contain presentation logic.
- Controllers must not generate HTML output.
- Never use `echo`, `print`, or similar output functions inside controllers.
- Controllers must receive the request, coordinate the necessary operations, and return a response.
- Controllers must pass data to views using associative arrays.

Example:

```php
return view('products.index')->with('viewData', $viewData);
```

---

# 2. Models

Models represent the domain entities and manage the interaction with the database.

Rules:

- Models must contain the data logic related to the entity.
- Access to model attributes should be handled through getter and setter methods whenever necessary.
- Database operations should be performed through Eloquent.
- Models should not contain presentation logic.
- Model attributes must be documented in comments at the beginning of the model to clearly describe the structure of the entity and the type of each attribute.

Example:

```php
/**
 * REVIEW ATTRIBUTES
 * $this->attributes['id'] - int - contains the review primary key (id)
 * $this->attributes['description'] - string - contains the description of the review
 * $this->attributes['rating'] - int - contains the rating of the review
 */
```

- Form and request validations must be implemented using Laravel Form Request classes located in:

```
app/Http/Requests
```

Example of validation rules inside a Form Request:

```php
public function rules(): array
{
    return [
        'description' => 'required|string',
        'rating' => 'required|integer|min:0|max:5',
    ];
}
```

---

# 3. Views

Views are responsible only for presenting information to the user.

Rules:

- All views must be written using Laravel Blade.
- All views must extend the main layout `app`.
- Views must not contain raw PHP code.
- Never open and close PHP tags (`<?php ?>`) inside views.
- Business logic must never be placed in views.
- Only simple display logic should be handled in Blade.

Example:

```blade
@extends('layouts.app')

@section('content')
<h1>Welcome to the application</h1>
@endsection
```

---

# 4. Routes

Routes define how requests are directed within the application.

Rules:

- Every route must be associated with a controller.
- Routes must not contain business logic.
- Routes should only define the endpoint and delegate the request to a controller method.

- Routes must always reference controllers using the full controller path in the following format:

Example:

```php
Route::get('/contact', 'App\Http\Controllers\HomeController@contact')->name('home.contact');
```

This format ensures that all routes explicitly define the controller responsible for handling the request.

---

## Resource Controllers

When implementing CRUD operations, resource controllers should be used whenever possible. Laravel provides a standardized structure for these controllers.

The following table describes the typical actions handled by a resource controller.

Verb | URL | Controller method | Route name | Description
--- | --- | --- | --- | ---
GET | /tasks | index() | tasks.index | Show all tasks
GET | /tasks/create | create() | tasks.create | Show the create task form
POST | /tasks | store() | tasks.store | Accept form submission from the create task form
GET | /tasks/{task} | show() | tasks.show | Show one task
GET | /tasks/{task}/edit | edit() | tasks.edit | Show the edit task form
PUT/PATCH | /tasks/{task} | update() | tasks.update | Accept form submission from the edit task form
DELETE | /tasks/{task} | destroy() | tasks.destroy | Delete one task

---

# 5. Database and Migrations

The database structure must be managed using Laravel tools.

Rules:

- The database must never be modified manually.
- All structural changes must be implemented using migrations.
- Migrations must be version controlled within the repository.
- Each change to the database schema must have a corresponding migration file.

## Creating a Migration

To create a migration, use the following Artisan command:

```bash
php artisan make:migration create_reviews_table
```

This command will generate a migration file inside:

```
database/migrations
```

Inside the migration file, the structure of the table is defined using Laravel's Schema Builder.

Example:

```php
Schema::create('reviews', function (Blueprint $table) {
    $table->id();
    $table->text('description');
    $table->integer('rating');
    $table->timestamps();
});
```

## Running Migrations

To apply the migrations and update the database structure, run:

```bash
php artisan migrate
```

This command executes all pending migrations and updates the database schema accordingly.

---

# 6. Code Formatting

To maintain consistency in the codebase, formatting tools must be used.

Rules:

- Code must follow the project's style guide.
- Laravel Pint must be used to enforce coding standards.
- Developers should format their code before committing changes.

---

# 7. Project Documentation

The project must maintain clear documentation describing the architecture and development rules.

Rules:

- The team must maintain updated documentation in the project Wiki.
- Programming rules and style guidelines must be followed by all team members.
- Any code that does not follow the documented rules must be corrected before being merged into the main branches.