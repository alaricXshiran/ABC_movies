<!-- README for ABC_movies: shown on the repo's GitHub page -->
# ABC Movies – Movie Ticket Booking System

A web application for a cinema. Customers browse movies and showtimes, pick their seats, book tickets and pay online through PayHere. Admins add and remove movies and set showtimes.

> Built in 2023 with Java Servlets, JSP and MySQL.

## Features

**Customers**
- Browse current movies and showtimes
- Choose seats, with a check so a seat can't be booked twice
- Book tickets and pay online with the **PayHere** payment gateway
- Look up an existing booking
- Get booking confirmation emails
- Leave reviews and contact the cinema

**Admins**
- Secure admin login
- Add and delete movies with details and posters
- Set movie dates and showtimes

## Tech stack

Java · Java Servlets · JSP · MySQL (JDBC) · JavaScript · CSS · JavaMail · PayHere API · GlassFish · NetBeans

## Project structure

```
ABCMOVIES/WebApplication1/
├── src/java/        # Servlets: booking, seat check, payments, emails, movie admin
├── web/             # JSP pages, CSS, JavaScript and images
│   ├── index.jsp        # Home page with movie list
│   ├── booking.jsp      # Seat selection and booking
│   ├── payments.jsp     # PayHere checkout
│   └── addmovies.jsp    # Admin: add movies
└── dist/            # Built WebApplication1.war
```

## Run locally

You need **NetBeans** with **GlassFish**, and **MySQL**.

1. Open `ABCMOVIES/WebApplication1` in NetBeans
2. Create a MySQL database named `adminx` and the tables the servlets use
3. Update the database username and password in the servlets in `src/java`
4. For emails, add your own SMTP (e.g. Mailtrap) login in `mailsend.java`
5. Run the project on GlassFish

You can also deploy the ready-built `dist/WebApplication1.war` to GlassFish.

## If I built it again today

This was an early project. Today I would move the database and email settings into a config file, use one shared database helper instead of repeating connection code in every servlet, and add input validation and automated tests.
