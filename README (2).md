# Learning platform admin (Laravel + Vue)

An admin panel for a learning platform, started from Laravel Breeze. What is built so far is one CRUD for course categories, behind a role check, on top of Breeze's authentication.

This is a work in progress. It is not deployed; it runs locally.

## Stack

- Laravel 10 (PHP 8.1+), MySQL
- Inertia.js 0.6 with Vue 3, Tailwind CSS, Vite
- Laravel Breeze for auth scaffolding
- `spatie/laravel-permission` for roles

## What is in it

- Breeze auth: register, log in, password reset, email verification, profile editing
- A `categories` table (id, name, timestamps) and a `Category` model
- `CategoryController` with index, create, store, edit, update and destroy
- `/categories` routes behind the `auth` and `role:admin` middleware
- Vue pages in `resources/js/Pages/dashboard/categories/` (index, create, edit)
- `RoleSeeder` creates the `admin` and `student` roles

## Running it

```bash
composer install
npm install
cp .env.example .env
php artisan key:generate
# set DB_DATABASE, DB_USERNAME and DB_PASSWORD in .env
php artisan migrate
php artisan db:seed --class=RoleSeeder
npm run dev
php artisan serve
```

`DatabaseSeeder` does not call `RoleSeeder`, so the roles have to be seeded separately as above. Then give your user the role before opening `/categories`:

```bash
php artisan tinker
>>> \App\Models\User::first()->assignRole('admin');
```

## Known gaps

These are the things I know are unfinished or wrong:

- **The name promises more than the code has.** There is no course, lesson, enrollment or student model yet, only categories. Courses and lessons are the next step.
- **`update()` has no validation.** `store()` validates `name` as required but nothing else.
- **`index()` uses `Category::all()`** with no pagination.
- **`show()` is an empty stub** while the resource route still exposes it.
- **The Vue pages use plain `<a href>`** instead of Inertia's `<Link>`, so every click is a full page reload instead of an SPA navigation.
- **A fresh install 403s on `/categories`** until a user is given the `admin` role by hand; nothing assigns it automatically.
- **No link to Categories in the dashboard navigation.**
- **The category pages live in a lowercase `dashboard/` folder** next to Breeze's `Dashboard.vue`, which is inconsistent.
- **No tests for the categories code.** The tests in `tests/` are the Breeze defaults.

## What I would improve next

1. Course and Lesson models with a relation to Category, and their own CRUD.
2. Request classes for validation, with the errors shown in the Vue forms.
3. Pagination on the index pages.
4. Inertia `<Link>` everywhere, and a nav entry for Categories.
5. Feature tests for the categories routes, including the 403 for a non-admin.
