# Docker Support

Ribosoft has been published as a docker application that can be used locally to run the service for larger jobs. This can help have control over the resources allocated to your service, and succeed in larger queries.

To achieve the proper configuration, Docker Compose is used.

## Docker Compose

Below is an example docker-compose.yml file.

```yaml
version: '3.8'

volumes:
  pgdata:

services:
  db:
     image: postgres:latest
     container_name: db
     restart: always
     ports:
       - 5432:5432
     environment:
       POSTGRES_USER: postgres
       POSTGRES_PASSWORD: postgres
       POSTGRES_DB: ribosoft
     volumes:
       - pgdata:/var/lib/postgresql/data

  ribosoft:
    image: tvaudryread/ribosoft:latest
    container_name: ribosoft
    ports:
      - 5001:80
    environment:
      ConnectionStrings__NpgsqlConnection: "Host=db;Port=5432;Username=postgres;Password=postgres;Database=ribosoft;Pooling=true;"
      DB_CONTEXT: NpgsqlDbContext
      EntityFrameworkProvider: Npgsql
      NODE_ENV: production
    depends_on:
      - "db"
```

The docker compose command to start the service is;

`docker-compose up`


The service will run at http://localhost:5001/