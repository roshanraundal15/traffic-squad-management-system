# Traffic Squad

A PHP and MySQL web app for traffic police. An officer signs up, logs in, and records a challan with a photo and a remark.

College mini project.

## What works

- Police sign-up and login
- Adding a challan with a photo as proof
- Challans saved in MySQL

The database file also has tables for drivers, offences and fines. The pages for those are not in this repository.

## Built with

PHP, MySQL, HTML, CSS

## Run it locally

You need [XAMPP](https://www.apachefriends.org/) or another PHP and MySQL setup.

1. Clone the repository into XAMPP's `htdocs` folder as `traffic_offense`:

   ```bash
   git clone https://github.com/roshanraundal15/traffic-squad-management-system.git traffic_offense
   ```

2. Start Apache and MySQL.
3. In phpMyAdmin, create a database named `traffic_offense_db` and import `traffic_offense_db.sql`.
4. Open `http://localhost/traffic_offense/signupnew.php`, create an account and log in.

## Main files

| File | Purpose |
| --- | --- |
| `signupnew.php`, `loginnew.php` | Officer sign-up and login |
| `index12.php` | Add a challan |
| `server.php` | Handles sign-up, login and challan uploads |
| `traffic_offense_db.sql` | Database tables and sample data |

## Known gaps

- `index.php`, `home.php` and `list.php` need shared files that are not in this repository, so start from `signupnew.php`.
- Passwords use MD5, which is not safe for real use.
