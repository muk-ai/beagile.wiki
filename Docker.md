```docker-compose.yml
version: "3"
services:
  postgres11:
    image: postgres:11.2
    ports:
      - '5432:5432'
    volumes:
      - "./data/postgres_data:/var/lib/postgresql/data"
      - "./docker-entrypoint-initdb.d:/docker-entrypoint-initdb.d"
    environment:
      POSTGRES_USER: postgres
      POSTGRES_DB: beagile_development
      POSTGRES_INITDB_ARGS: "--encoding=UTF-8 --no-locale"
```