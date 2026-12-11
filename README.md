# Hollywood Car Workshop

A car workshop appointment system built with PHP and MySQL. Clients book a service slot with one of five "Hollywood legend" mechanics, see live availability for the date they pick, and an admin manages every booking from a control room dashboard.

**Live demo:** https://hollywoodcarworkshop.free.nf

![Home page](docs/screenshots/home.jpg)

## Screenshots

| Booking form | Elite mechanics |
| --- | --- |
| ![Booking form](docs/screenshots/booking.jpg) | ![Mechanics page](docs/screenshots/mechanics.jpg) |

| Help and booking rules |
| --- |
| ![Help page](docs/screenshots/help.jpg) |

## Features

### Client booking
- Two-step booking form: name, phone, licence number and address first, then **Continue Booking** opens engine number, date and mechanic.
- Live mechanic availability over AJAX: picking a date shows the free slots left for each mechanic, and fully booked mechanics are disabled.
- Validation on both sides: JavaScript in the browser and PHP on the server.
- Clear success and error pages after submitting.

### Admin panel
- Session-based admin login (credentials kept in a git-ignored `config.php`).
- "Workshop Control Room" dashboard with total bookings, today's bookings and mechanic count.
- Full appointment list with the mechanic's name (SQL JOIN).
- Edit an appointment's date or mechanic, with the same capacity check (the appointment being edited is excluded).

### Extra pages
- **Mechanics**: photo cards for each mechanic with their speciality and a Book Now button.
- **Help**: FAQ accordion explaining how booking works and the rules.

## Business rules

1. A car (licence number) can have only one appointment per date.
2. Each mechanic takes at most **4 appointments per day**.
3. A fully booked mechanic cannot be selected.

All queries use prepared statements.

## Tech stack

- HTML, CSS, JavaScript (AJAX with `fetch`)
- PHP
- MySQL

## Run it locally

1. Install XAMPP (or any PHP + MySQL setup) and copy the project into `htdocs/`.
2. Import `setup.sql` in phpMyAdmin to create the database, tables and the five mechanics.
3. Check the database credentials in `db.php`.
4. Copy `admin/config.example.php` to `admin/config.php` and set your admin username and password.
5. Open `http://localhost/<folder-name>/` in the browser. The admin panel is at `/admin/`.

## Project structure

```txt
├── admin/
│   ├── auth.php                 # Session guard for admin pages
│   ├── config.example.php       # Admin credentials template
│   ├── login.php / logout.php   # Admin sign in and out
│   ├── index.php                # Control room (appointments list + stats)
│   ├── edit_appointment.php     # Edit appointment form
│   └── update_appointment.php   # Update handler with capacity check
├── css/styles.css               # Site styling
├── images/                      # Background, logo, mechanic photos
├── docs/screenshots/            # README screenshots
├── db.php                       # Database connection
├── index.php                    # Home page and booking form
├── submit_appointment.php       # Booking handler
├── get_mechanic_slots.php       # AJAX endpoint: free slots per mechanic
├── mechanics.php                # Mechanics showcase
├── help.php                     # FAQ and booking rules
└── setup.sql                    # Database schema and seed data
```
