# Configuration parameters

## Setting the environment name

Configurations are set per environment. An environment can be set using the `ASPNETCORE_ENVIRONMENT` server environment variable. For production setups, use `ASPNETCORE_ENVIRONMENT=Production`.

Configuration files are read from environment variables as key-value pairs, or from the `appsettings.<environment name>.json` file located at the root of the project. The defaults file is `appsettings.json`. Overrides are loaded using the defined environment name if such a file exists. This file is in JSON format. If configuring via environment variables, subkeys are delimited with `:`, eg. `ConnectionStrings:NpgsqlConnection=...`.

## Configuring options

- `ConnectionStrings`: section for database connection strings.
  - `SqlServerConnection`: connection string if using a Microsoft SQL Server database server.
  - `NpgsqlConnection`: connection string if using a PostgreSQL database server.
- `EntityFrameworkProvider`: set to `SqlServer` or `Npgsql` depending on the type of database server used. Its connection string must be defined under `ConnectionStrings`.
- `Blast`: section for BLAST-specific parameters.
  - `BLASTDB`: absolute path to root directory under which to scan for BLAST databases.
  - `NumThreads`: number of threads to use for BLAST searches (1-8).
- `Hangfire`: section for Hangfire job server-specific parameters.
  - `Queues`: comma-separated list of job queues this server can handle. Available queues are `default` for candidate generation requests, and `blast` for BLAST queries. Order is important; jobs are processed in the order in which the queues are listed here. Defaults to `blast,default`.
  - `WorkerCount`: number of workers to spawn. One worker can handle one job at once. Default is 1.