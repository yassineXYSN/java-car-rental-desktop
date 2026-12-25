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
2. In `Chtourou Location/src/classes/JDBC.java`, set the connection to your own MySQL user and password.
3. Open the `Chtourou Location` folder in IntelliJ IDEA and run `Main.java`.

## What I would do differently today

Read the database credentials from the environment, hash passwords, and separate the database code from the windows.

## Stack

Java, Swing, JDBC, MySQL
