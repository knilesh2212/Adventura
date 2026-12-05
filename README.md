# Adventura

Adventura is a responsive travel and tour booking website. Visitors can browse destination packages and submit a booking request. The admin page lets staff review submitted bookings and add packages with images.

## Features

- Browse tour packages and featured destinations.
- Submit trip details through the booking form.
- Review current bookings and add new packages from the admin page.
- Explore featured destinations in the homepage carousel.

## Tech Stack

- HTML, CSS, and JavaScript for the interface
- Swiper for the homepage carousel
- PHP and MySQLi for server-side logic
- MySQL or MariaDB for package and booking data
- phpMyAdmin for importing the database

## Screenshots
<p>
<img src="Screenshots/1.png" height="270px" style="border-radius:20px;">
<img src="Screenshots/2.png" height="270px" style="border-radius:20px;">
<img src="Screenshots/3.png" height="270px" style="border-radius:20px;">
   <br>
<img src="Screenshots/9.png" height="270px" style="border-radius:20px;">
</p>
<p>
<img src="Screenshots/11.jpg" height="300px" style="border-radius:20px;">
<img src="Screenshots/12.jpg" height="300px" style="border-radius:20px;">
<img src="Screenshots/13.jpg" height="300px" style="border-radius:20px;">
<img src="Screenshots/16.jpg" height="300px" style="border-radius:20px;">
</p>

## Run Locally with XAMPP

1. Open a terminal in your XAMPP `htdocs` folder and clone the repository.

   ```bash
   git clone https://github.com/knilesh2212/Adventura.git
   ```

2. Start **Apache** and **MySQL** in the XAMPP Control Panel.
3. Open [phpMyAdmin](http://localhost/phpmyadmin/), create a database named `book_db`, and import `Adventura/book_db.sql`.
4. If your local database credentials differ from the defaults in the project, update the connection settings in `Code/package.php`, `Code/book_form.php`, `Code/admin.php`, and `Code/add_package.php`.
5. Open the [Adventura homepage](http://localhost/Adventura/Code/) or the [admin page](http://localhost/Adventura/Code/admin.php).

## Project Files

| Path | Contents |
| --- | --- |
| `Code/` | Website pages, booking form, admin tools, and assets |
| `book_db.sql` | Database schema and sample data |
| `Screenshots/` | Project screenshots |
