# redesign

Go backend for the Redesign Challenge held by GDSC UNSRI, built with a layered architecture — `controller` → `service` → `repository` → `model` — plus CORS middleware and MySQL persistence.

## Stack

- Go 1.22, [httprouter](https://github.com/julienschmidt/httprouter)
- MySQL via `go-sql-driver/mysql`

## Structure

| Path | Responsibility |
| --- | --- |
| `main.go` | Wires layers together and starts the server on `:8080` |
| `app/` | Router and database setup |
| `controller/` | HTTP handlers |
| `service/` | Business logic and transaction boundaries |
| `repository/` | SQL queries against the `events` table |
| `model/domain/` | Domain entities (`Event`: id, pamflet, title, date, eventType) |
| `model/web/` | Response DTOs |
| `middleware/` | CORS |
| `helper/` | JSON helpers |

## Endpoints

| Method | Path | Description |
| --- | --- | --- |
| GET | `/hello` | Smoke test |
| GET | `/events` | List all events |

## Run

The database DSN is hardcoded in `app/database.go` (`root@tcp(localhost:3306)/redesign`) — adjust it for your environment. The query in `repository/event_repo_impl.go` expects an `events` table:

```sql
CREATE TABLE events (
  id INT AUTO_INCREMENT PRIMARY KEY,
  pamflet TEXT,
  title VARCHAR(255),
  `date` DATE,
  eventType VARCHAR(100)
);
```

Then:

```bash
go run main.go
curl http://localhost:8080/events
```

Only `FindAll` is implemented; create, update, delete, and find-by-id are stubbed out in the controller interface.

## License

MIT
