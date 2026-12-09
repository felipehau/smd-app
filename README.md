# smd-app

Personal finance ledger for the command line: balances, spending and monthly reports from a CSV file.

## Run it

    uv run ledger balance
    uv run ledger spending

## Run it with Docker

Copy `.env.example` to `.env` and choose a password for the database in it. Then start everything:

    cp .env.example .env
    docker compose up --build

The web page is at http://localhost:8080 and the API at http://localhost:8000/docs. The database is empty at the start. To load the CSV file into it, with the password from your `.env`:

    DATABASE_URL=postgresql://ledger:<password>@localhost:5432/ledger uv run ledger import

The data is kept in the volume `pgdata`, so it is still there after `docker compose down`. Use `docker compose down -v` to delete it too.

## Roadmap

- Monthly report of income and spending
- A database instead of a CSV file
- A web API and a dashboard

    ## Author 
    
    felipehau
