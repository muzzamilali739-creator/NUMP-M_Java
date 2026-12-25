# NUMP-M Bank — Java Backend Migration

This project is a Java-backend migration of the supplied NUMP-M Bank source. The browser client remains HTML, CSS, and vanilla JavaScript; SQLite remains the persistence layer.

## Requirements

- Java 21 or newer
- Maven 3.9 or newer

## Run locally

From the project root:

```bash
mvn clean package
java -jar target/nump-m-bank-1.0.0.jar
```

Open http://127.0.0.1:3000. Keep the terminal open to see simulated SMS/email notifications. Press `Ctrl+C` to stop the server.

Override host and port with `HOST` and `PORT`, or use `--host` and `--port` arguments. The SQLite workspace is stored at `.data/bank.sqlite` and is retained between restarts.

## Demo profiles

| Profile | Email | PIN |
|---|---|---|
| Ayesha Khan, customer | `ayesha@aster.demo` | `123456` |
| Omar Malik, customer | `omar@aster.demo` | `234567` |
| Hamza Ali, bank teller | `teller@aster.demo` | `112233` |
| Sara Ahmed, bank admin | `admin@aster.demo` | `654321` |

Shared sample password: `AsterDemo1!`.

## Project layout

- `src/main/java/com/numpmbank/Main.java` — Java HTTP server, SQLite workspace persistence, authentication and banking operations.
- `src/main/resources/seed-bank.json` — synthetic initial workspace generated from the original project's seed routine.
- `dist/client/` — original browser application assets, copied without intentional edits.
- `drizzle/0000_initial.sql` — original SQLite schema.
- `docs/` — original project diagrams and guide.

## Important migration note

See `MIGRATION_STATUS.md` for the verification status and known differences from the original Python implementation. This ZIP is a first Java migration pass, not a claim that every original edge case and automated test has been fully verified.
