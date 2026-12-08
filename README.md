# FKPark — Campus Parking Management System

FKPark is a web-based parking management system for the Faculty of Computing (FK) at Universiti Malaysia Pahang Al-Sultan Abdullah (UMPSA). It lets students register vehicles and book parking spaces, lets security staff approve vehicles and issue traffic summons, and gives admins live control over parking areas and spaces.

Built with PHP and MySQL/MariaDB as a Web Engineering group project.

🔗 **Live demo:** https://fkpark.infinityfreeapp.com

---

## Features

### 👤 Student
- Register vehicles and upload the vehicle grant for approval
- View live parking availability by area
- Book a parking space and get a booking QR code
- Scan the QR code at the space to start parking, then stop parking when leaving
- View booking history
- View traffic summons, demerit points and enforcement status
- Manage own profile

### 🛡️ Security Staff
- Approve or reject student vehicle registrations (with grant file review)
- Issue, edit and delete traffic summons
- Each summon generates a QR code that links to a summon receipt page
- Look up any student's vehicle permission and demerit status
- Dashboard with summon statistics and charts

### 🛠️ Admin
- Create and manage parking areas and parking spaces
- Generate a QR code for each parking space
- Close an area for a date range (e.g. events, maintenance)
- Live dashboard with occupancy stats (auto-refresh via AJAX)
- Manage user accounts (Admin / Student / Security)

---

## Demerit Point System

Each violation adds demerit points:

| Violation | Points |
|---|---|
| Parking Violation | 10 |
| Not complying with campus traffic regulations | 15 |
| Accident caused | 20 |

Enforcement based on total points:

| Total points | Action |
|---|---|
| Below 20 | Warning given |
| 20 – 49 | Vehicle permission revoked for 1 semester |
| 50 – 79 | Vehicle permission revoked for 2 semesters |
| 80 and above | Vehicle permission revoked for the entire study duration |

---

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | PHP 8.2 (procedural, `mysqli` with prepared statements) |
| Database | MySQL / MariaDB 10.4 |
| Frontend | HTML, CSS, JavaScript, Bootstrap, Bootstrap Icons |
| Charts | Chart.js |
| QR codes | [goQR.me API](https://goqr.me/api/) (`api.qrserver.com`) |
| Local server | XAMPP (Apache + MariaDB) |

Security basics included: bcrypt password hashing (`password_hash`), role-based page access, CSRF tokens on forms, session regeneration on login, and no-cache headers so the Back button can't show protected pages after logout.

---

## Project Structure

```
fkpark/
├── fkpark.sql                 # Database schema + sample data
└── fkpark/                    # Web root (put this in htdocs)
    ├── index.php              # Redirects to login.php
    ├── db.php                 # Database connection settings
    ├── login.php / logout.php
    ├── dashboard_admin.php    # Admin
    ├── parking_area.php, parking_space.php, parking_space_list.php
    ├── area_closure.php, add_closure.php, view_space_qr.php
    ├── admin_manage.php, admin_profile.php
    ├── dashboard_stud.php     # Student
    ├── student_vehicles.php, book_parking.php, my_bookings.php
    ├── scan_qr.php, student_scan_space.php, stop_parking.php
    ├── student_summon.php, student_profile.php
    ├── dashboard_security.php # Security
    ├── vehicle_approval.php, create_summon.php, edit_summon.php
    ├── delete_summon.php, summon_list.php, summon_view.php
    ├── student_status_security.php, security_profile.php
    ├── get_*.php              # JSON endpoints for live updates
    ├── images/                # Logos
    └── uploads/grants/        # Uploaded vehicle grant files
```

---

## Database

12 tables:

| Table | Purpose |
|---|---|
| `login` | Usernames, hashed passwords and roles |
| `admin`, `student`, `security` | Profile data per role |
| `vehicle`, `vehicle_approval` | Vehicle registration and approval status |
| `parking_area`, `parking_space`, `area_closure` | Parking layout and closures |
| `booking`, `parking` | Space bookings and actual parking sessions |
| `traffic_summon`, `violation_type`, `demerit_point` | Summons and demerit tracking |

---

## Running Locally (XAMPP)

1. Install [XAMPP](https://www.apachefriends.org/) and start **Apache** and **MySQL**.
2. Clone the repo:
   ```bash
   git clone https://github.com/akmalmahazan/fkpark.git
   ```
3. Copy the inner `fkpark/` folder into `C:\xampp\htdocs\`.
4. Open **phpMyAdmin** (`http://localhost/phpmyadmin`), create a database named `fkpark`, then import `fkpark.sql`.
5. Check the database settings in `fkpark/db.php`:
   ```php
   $host   = "localhost";
   $user   = "root";
   $pass   = "";
   $dbname = "fkpark";
   ```
6. Open `http://localhost/fkpark/`.

### Sample accounts

| Role | Username |
|---|---|
| Admin | `a23015` |
| Student | `s23015` |
| Security | `ss23015` |

> Passwords are stored as bcrypt hashes in `fkpark.sql`. Ask the project team for the demo passwords, or create new accounts from the Admin panel.

### Testing QR scanning on a phone

`localhost` only works on the PC running XAMPP. To scan QR codes with your phone, connect it to the same Wi-Fi and set `$PUBLIC_BASE_URL` in `create_summon.php` to your PC's LAN IP, for example:

```php
$PUBLIC_BASE_URL = 'http://192.168.0.10/fkpark';
```

---

## Deployment Notes

Before hosting this online:

- Update `db.php` with the host's database credentials (don't use `root` with no password).
- Turn off `display_errors` in production (add `ini_set('display_errors', 0);` at the top of `db.php`).
- Remove `test_status.php` (debug script).
- Use HTTPS — QR links and logins should not go over plain HTTP.
- Never commit `db.php` with your real database password.

The live demo is hosted on [InfinityFree](https://infinityfree.com) (free PHP + MySQL hosting).

---

## Team

Web Engineering group project, Faculty of Computing, UMPSA.

- Akmal Arif bin Mahazan — [@akmalmahazan](https://github.com/akmalmahazan)
- Muhammad Adam Afiq bin Abd. Ghani — [@KepokLeko27](https://github.com/KepokLeko27)
- Muhammad Danial Hakimi bin Mohd Saad — [@denn-12](https://github.com/denn-12)

## Contributing

Fork the repository, create a new branch, and open a pull request against `main`.
---

## License

This project was made for academic purposes.
