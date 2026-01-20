# PostgreSQL Docker: Build and Run

This guide shows how to build a custom PostgreSQL image and run a container from it.

## Prerequisites
- Docker Desktop installed and running
- Terminal located in this folder (`postgres-db`) where the `Dockerfile` resides

## 1) Build the image
```bash
docker build -t mydb .
```
- `-t mydb` names the image `mydb:latest`.
- `.` sets the build context to the current directory.

## 2) Run the container
```bash
docker run -d --name postgres -p 5432:5432 mydb
```
- `-d` runs in detached mode.
- `--name postgres` names the container.
- `-p 5432:5432` publishes container port 5432 to host port 5432.
- `mydb` is the image to run.

If your `Dockerfile` does not set credentials, pass them at run time:
```bash
docker run -d \
  --name postgres \
  -e POSTGRES_USER=myuser \
  -e POSTGRES_PASSWORD=mypassword \
  -e POSTGRES_DB=mydb \
  -p 5432:5432 \
  mydb
```

## Verify it’s running
- List containers:
```bash
docker ps
```
- Check logs:
```bash
docker logs -f postgres
```

## Connect to the database
- Using psql from another shell (requires psql client installed):
```bash
psql "host=localhost port=5432 dbname=mydb user=myuser password=mypassword"
```

## Stop and remove the container
```bash
docker stop postgres
docker rm postgres
```

## Notes
- To initialize the database automatically on first run, place `.sql` or executable `.sh` files in `/docker-entrypoint-initdb.d/` via your Dockerfile (e.g., `COPY initdb/ /docker-entrypoint-initdb.d/`).
- Avoid hardcoding secrets in the image. Prefer environment variables or Docker secrets at run time.
