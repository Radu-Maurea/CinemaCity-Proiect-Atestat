# 🎬 Cinema World - Proiect Atestat Informatică

A cinema website built as a Romanian high school computer science graduation project (*atestat de informatică*).

## 📋 Description

**Cinema World** is a multi-page website for a fictional cinema chain with locations in Timișoara, Cluj-Napoca, and București. It allows users to browse movies by genre, view trailers, check the weekly schedule, and make seat reservations.

## 🗂️ Pages

| Page | Description |
|------|-------------|
| `pagina1.html` | Home page with image slider and weekly schedule |
| `trailer.html` | Upcoming movies with embedded YouTube trailers |
| `rezervare.html` | Interactive seat reservation system |
| `oferte.html` | Current cinema offers and promotions |
| `locatie.html` | Interactive map with cinema locations |
| `animatii.html` | Animation movie reviews |
| `actiune.html` | Action movie reviews |
| `horror.html` | Horror movie reviews |
| `dragoste.html` | Romance movie reviews |

## 🛠️ Technologies Used

- **HTML5** - Page structure
- **CSS3** - Styling and navigation bar
- **JavaScript** - Image slider and seat selection logic
- **PHP** - Form handling and database interaction
- **MySQL** - Storing seat reservations
- **Leaflet.js** - Interactive map on the location page

## 📁 Project Structure

```
radu/
├── pagina1.html
├── trailer.html
├── rezervare.html
├── oferte.html
├── locatie.html
├── animatii.html
├── actiune.html
├── horror.html
├── dragoste.html
├── css/
│   ├── bara_navigatie.css
│   ├── slider_imagini.css
│   └── in_program.css
├── js/
│   └── slider-imagini.js
├── php/
│   ├── rezervare.php
│   └── creere.php
└── site atestat/
    └── imagini/
```

## ⚙️ Setup

### Requirements
- A web server with PHP support (e.g. XAMPP, WAMP, or Apache)
- MySQL database

### Database
Run `php/creere.php` once to create the `REZERVARI` table, then update the credentials in both PHP files:

```php
$servername = "localhost";
$username   = "your_username";
$password   = "your_password";
$dbname     = "your_database";
```

## ✨ Features

- 🎠 Auto-advancing image slider on the home page
- 🗓️ Weekly movie schedule with smooth scroll navigation
- 🪑 Interactive seat picker for reservations
- 🗺️ Live map with cinema branch locations
- 🎥 Embedded YouTube trailers
- 📂 Movie category dropdown with reviews
- 🏷️ Offers and promotions page

## 👤 Author

**Radu Maurea**  
High School Informatics Graduation Project (*Atestat de Informatică*)
