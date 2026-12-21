# Cafe Management System

A small ASP.NET MVC web app for taking cafe orders, built as a university team project (March 2023).

**Stack:** C#, ASP.NET MVC 5 (.NET Framework 4.7.2), Entity Framework, SQL Server

## What it does
- An order entry page where items are added to an order, with the unit price looked up automatically when an item is chosen.
- Orders are saved with their line items and a payment type.
- Data is stored in a relational database with customers, items, orders, order details, payment types and transactions.

[Add 2-3 screenshots here: the order page, a saved order]

## Team
- Faiyaz Ahmed Rabbi ([@AR327](https://github.com/AR327))
- Intishar Rahman Nafi ([@Intishar-Rahman-Nafi](https://github.com/Intishar-Rahman-Nafi))
- Maruf Rusafi Arnob([@Rusafi](https://github.com/Rusafi))

## My contribution (Faiyaz)
- Designed the database for customers, items, orders and payments.
- Built the Entity Framework models.
- Built the order entry page.
- Wrote the SQL script that creates the database.

The commits in this repository were made from a teammate's account, so they don't show my contribution. This README lists what I built.

## Run it locally
1. Install Visual Studio with the ASP.NET workload and SQL Server (Express is fine).
2. Run `WebAppRestaurantDemoApp/script.sql` to create the database.
3. Open `WebAppRestaurantDemoApp.sln` and update the connection string in `Web.config` for your SQL Server.
4. Press F5.