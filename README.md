# ElfertBlog v1.0

A personal **blog** application written in plain PHP with MySQL — an early version of the Elfert CMS/blog line of projects. Visitors read posts, registered users sign in, and an admin login controls creating new content.

## Features

- **Read posts** — blog home page (`index.php`) and single post view (`post.php`), with shared header/footer templates.
- **User accounts** — sign up, log in, and log out (`signup.php`, `login.php`, `logout.php`).
- **Admin area** — separate admin login (`adminlog.php`) with a control page (`control.php`) for creating posts (`create.php`).

## Tech stack

| Layer | Technology |
|---|---|
| Backend | Plain PHP (page-based) |
| Database | MySQL — schema in `elfertblog.sql`, connection in `connect.php` |
| Frontend | HTML, CSS, JavaScript |

## Project structure

```
index.php     Blog home page (post listing)
post.php      Single post page
signup.php    Registration page
login.php     User login
logout.php    Logout
adminlog.php  Admin login
control.php   Admin control page
create.php    Create a new post
header.php / footer.php   Shared layout templates
connect.php   Database connection
elfertblog.sql  Database schema/dump
css/ js/ fonts/   Front-end assets
```

## Getting started

### Requirements

- PHP with a web server (Apache/XAMPP/WAMP) or PHP's built-in server
- MySQL

### Installation

```bash
git clone https://github.com/mohamedelfert/ElfertBlog-V-1.0.git
cd ElfertBlog-V-1.0
```

1. Create a MySQL database and import `elfertblog.sql`.
2. Update the database credentials in `connect.php`.
3. Serve the project folder with your web server, or run:

```bash
php -S localhost:8000
```

Then open `http://localhost:8000` to read the blog, or log in as admin to create posts.
