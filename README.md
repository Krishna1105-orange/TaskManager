Project Title: TaskManager

Frontend-ASP.NET Core MVC, Razor Views, Bootstrap 5
Backend-ASP.NET Core (.NET 9)
Database-SQLite
ORM-Entity Framework Core (EF Core)

Description: Here, You add tasks as many as you want, it's description and due date. You can also edit, see details and delete. You can also tick as done once your task is complete. You  can also search specific task you had added previously. you can get list of only done task and only not completed task too.

Install Dependencies:

In the project directory, run:
dotnet restore

Then install EF Core and SQLite packages:
dotnet add package Microsoft.EntityFrameworkCore
dotnet add package Microsoft.EntityFrameworkCore.Sqlite
dotnet add package Microsoft.EntityFrameworkCore.Tools


Update Database:
Run migrations to create the SQLite database:
dotnet ef migrations add InitialCreate
dotnet ef database update

To run app:
dotnet rub
