1. Create Class
2. Create DbContext
3. Create DbInitializer
4. Configure DbContext in start up
5. Initialize migration
      -dotnet ef migrations add InitialCreate -c PlayerDbContext
6. Update Database 
      -dotnet ef Update-Database (This doesn't work if you have more thane one database)
      -dotnet ef database update -c PlayerDbContext

Whenever you make new update in the model
Create new migration and update database(Step 5 and 6)

7. To drop a database
     -dotnet ef database drop -c PlayerDbContext