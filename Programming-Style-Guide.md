This guide defines the formatting and style rules that must be followed during the development of the project. The goal is to maintain clean, consistent, and maintainable code across the entire team.

---

# 1. Formatting Tools

## Blade Templates Formatting

To maintain consistent formatting for Laravel Blade templates (`.blade.php`), install the following VS Code extension:

- shufo.vscode-blade-formatter – Automatically formats Blade files to improve readability and maintain consistency.

> After installing, VS Code will format Blade files on save if you have `Format On Save` enabled.

---

## Laravel Pint

The project will use Laravel Pint to automatically apply the recommended style conventions for Laravel and PHP projects.

Laravel Pint is based on PHP-CS-Fixer and mainly follows the PSR-12 standard.

### Running Pint

To format the code, run:

```bash
./vendor/bin/pint
```

This will automatically fix style issues in PHP files.

### Recommendation

Before making a commit, it is recommended to run Pint to ensure that the code follows the project style.

---
## Prettier – Code Formatter

All team members must install the Prettier – Code Formatter extension in Visual Studio Code.

Prettier will be used to maintain consistent formatting for:

- HTML  
- JavScript 
- CSS

But in our project we only will use prettier to format CSS.

---

# 2. Naming Conventions

To maintain consistency in the code, the following rules must be followed.

## Classes

Use PascalCase

Example:

```
ProductController
OrderService
UserController
```

## Methods and Functions

Use camelCase

Example:

```
getProducts()
calculateTotal()
generateInvoice()
```

## Variables

Use camelCase

Example:

```
$totalPrice
$userName
$productList
```

## Constants

Use UPPER_CASE

Example:

```
DB_CONNECTION
DB_HOST
```

---

# 3. Code Organization

Laravel conventions must be respected.

## Controllers

Location

```
app/Http/Controllers
```

## Models

Location

```
app/Models
```

## Views

Location

```
resources/views
```

Rules

- Use Blade
- Avoid complex logic inside views
- Use layouts to reuse structure

---

# 4. Comments and Documentation

Each file must include an initial comment with the author of the code.

Example:

```php
/**
 * Author: Student Name
 * Description: Controller responsible for managing products
 */
```

It is also recommended to document:

- important functions
- complex logic
- design decisions

---

# 5. Indentation Rules

The project follows these indentation rules:

- 4 spaces per indentation level
- Spaces instead of tabs
- Consistent alignment of blocks

Example:

```php
public function about()
{
    return view('home.about');
}
```

---

# 6. Import Rules (Use Statements)

All PHP imports should be declared at the top of the file using `use`.

Example:

```php
use App\Models\Product;
use App\Services\OrderService;
use Illuminate\Http\Request;
```

Rules:

- Avoid unnecessary imports
- Group imports logically
- Do not use fully qualified class names inside the code if imports are defined

--- 

# 7. Development Principles

During development the following principles should be applied.

## DRY (Don't Repeat Yourself)

Avoid duplicating code.  
If a functionality is repeated, it should be reused through functions or classes.

## ETC (Easier To Change)

Code should be written in a way that makes it easy to modify in the future.

## Dependency Inversion

High-level modules should not depend directly on low-level modules.  
Instead, both should depend on abstractions (e.g., interfaces).  

---

# 8. Commit Best Practices

Commits should clearly describe the changes made so that anyone reading the history can understand what was done and why.

## Recommended Commit Types

- feat: A new feature  
- fix: A bug fix  
- docs: Documentation changes  

## Examples

```
feat: add product search functionality to the catalog page
fix: prevent empty orders in OrderController validation logic
docs: update README with new installation instructions
feat: implement pagination in the product listing page
fix: correct calculation of total price in OrderService
docs: add code style guidelines for controllers and models
```


