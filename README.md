# ITCS6190-HandsOn-Containers-With-Dockers
An introduction to using Docker and how containers work.

## Execution Steps

Docker Desktop was installed and verified using the following command:

```bash
docker -v
```

The PostgreSQL image was downloaded using the following command:

```bash
docker pull postgres
```

A PostgreSQL container was created and started using:

```bash
docker run -d -p 5432:5432 --name postgres1 -e POSTGRES_PASSWORD=pass12345 postgres
```

The PostgreSQL container terminal was opened using:

```bash
docker exec -it postgres1 bash
```

The PostgreSQL database was accessed using:

```bash
psql -d postgres -U postgres
```

The project files `app.py`, `requirements.txt`, `Dockerfile`, and `compose.yaml` were created in VS Code.

The Docker Compose application was started using:

```bash
docker compose up
```

The Flask application was tested in the browser using:

```text
http://localhost:8000
```

## What I Learned

From this hands-on assignment, I learned how to run PostgreSQL inside a Docker container, create and manage multiple containers using Docker Compose, connect Flask and Redis services together, and expose ports between containers to the local machine. I already used Docker once before but I feel more confident in using it after this assignment.
