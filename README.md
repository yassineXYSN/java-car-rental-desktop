# Car rental desktop app (Java Swing)

A desktop application for a small car rental agency, written in Java with Swing and MySQL. Two roles, twelve screens and a relational database.

## What it does

- Sign up and log in, as a client or an administrator
- Clients see the available cars, choose rental dates and confirm a booking
- Administrators add cars and look through cars and users
- Each profile shows the number of cars rented

## Database

```mermaid
erDiagram
    makes ||--o{ models : has
    makes ||--o{ cars : has
    models ||--o{ cars : has
    clients ||--o{ rents : makes
    cars ||--o{ rents : "is rented in"
```

## Run it

You need JDK 8 or later and MySQL Server.

1. Create a database named `chtouroulocation` and import `Dump20250105.sql` into it.
2. Set the `DB_USER` and `DB_PASSWORD` environment variables to your own MySQL login (`DB_USER` defaults to `root`).
3. Open the `Chtourou Location` folder in IntelliJ IDEA and run `Main.java`. The sample accounts are invented: try `admin1@example.com` / `admin1` or `salma@example.com` / `client1`.

## What I would do differently today

Hash passwords and separate the database code from the windows.

## Stack

Java, Swing, JDBC, MySQL
