## Database configuration

Set a connection string in appsettings.json. Change `EntityFrameworkProvider` to `SqlServer` or `Npgsql` depending on the type of database you're using. Npgsql is for PostgreSQL, SqlServer is for Microsoft SQL Server (including LocalDB which is automatically created for you in VS).

By default it uses MSSQL LocalDB, only supported on Windows. For other platforms, install PostgreSQL, create a new database in it using one of many online guides, set your connection string in `appsettings.json` to something like `Username=ribosoft;Password=;Server=localhost;Port=5432;Database=ribosoft;Integrated Security=true;Pooling=true;` (change username, password, database to your settings) and change `EntityFrameworkProvider` to `Npgsql`.

## Migrations

Migrations are like git commits for database schemas. You should run migrations when pulling in newer code, in case the schema has changed.

### SQL Server (Windows):

`dotnet ef database update -c ApplicationDbContext`

### PostgreSQL:

`dotnet ef database update -c NpgsqlDbContext`

## Admin user

There's no UI to mark a user as admin.

- create a regular account via the web UI
- if using MSSQL LocalDB:
  - open Server Explorer in vs
  - right click data connections and add a new connection
  - select “microsoft sql server”, uncheck “always use this selection”
  - server name is `(localdb)\mssqllocaldb`
  - select `aspnet-ribosoft-...` in the database name dropdown below
  - click ok
  - expand the connection > Tables
  - right click AspNetUsers > show table data, same for AspNetRoles and AspNetUserRoles 
- if using PostgreSQL:
  - open any PostgreSQL client or use the command line...
  - quick cheaty query: `insert into "AspNetUserRoles" values ((select "AspNetUsers"."Id" from "AspNetUsers" limit 1), (select "AspNetRoles"."Id" from "AspNetRoles" limit 1));`
- now add a new row in the `AspNetUserRoles` table containing the mapping for your `UserId` and `RoleId`: copy paste the uuids from your user’s Id in `AspNetUsers` and the admin role Id in `AspNetRoles`
- log out and log back in
  