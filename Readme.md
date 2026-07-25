# Docker Containers

A collection of Docker Compose services for local development, providing a ready-to-use infrastructure stack with PostgreSQL, MySQL, MongoDB, RabbitMQ, and Redis. The repository includes a helper script (`dev`) that simplifies common Docker Compose operations.

---

# Overview

This repository provides a reusable Docker development environment for projects that require common backend infrastructure. Instead of installing databases and message brokers directly on your machine, each service runs in its own Docker container.

The included `dev` script wraps Docker Compose commands to make managing the stack quick and consistent.

## Included Services

* PostgreSQL
* MySQL
* MongoDB
* RabbitMQ (with Management UI)
* Redis

---

# Architecture

```text
                    +----------------------+
                    |   Docker Compose     |
                    +----------+-----------+
                               |
        -----------------------------------------------------
        |         |          |          |                   |
        |         |          |          |                   |
 PostgreSQL     MySQL     MongoDB    RabbitMQ           Redis
    :5432       :3306      :27017      :5672             :6379
                                 |
                           Management UI
                              :15672
                                 |
                   Docker Bridge Network
                    docker_containers
```

## Project Structure

```text
.
├── docker-compose.yml
├── dev
├── secrets/
│   ├── db/
│   │   ├── .env.pg
│   │   ├── .env.mysql
│   │   └── .env.mongo
│   └── rabbit/
│       └── .env
└── README.md
```

---

# Tech Stack

* Docker
* Docker Compose
* Bash
* PostgreSQL 18 (Alpine)
* MySQL
* MongoDB
* RabbitMQ Management
* Redis 7 (Alpine)

---

# Installation

## Prerequisites

Install:

* Docker Desktop (Windows/macOS) or Docker Engine (Linux)
* Docker Compose

Clone the repository:

```bash
git clone https://github.com/armenhovasapyan/docker_containers.git

cd docker_containers
```

Make the helper script executable (Linux/macOS):

```bash
chmod +x dev
```

---

## Start the Development Stack

```bash
./dev up
```

or directly:

```bash
docker compose up -d --build
```

---

## Stop the Stack

```bash
./dev down
```

---

## Restart the Stack

```bash
./dev restart
```

---

## Rebuild Images

```bash
./dev build
```

---

## View Running Containers

```bash
./dev ps
```

or

```bash
./dev status
```

---

## View Logs

```bash
./dev logs <service-name>
```

Example:

```bash
./dev logs postgres
```

---

## Open a Shell

```bash
./dev shell <service-name>
```

Example:

```bash
./dev shell postgres
```

---

# Services

| Service             | Image                              | Port      | Purpose                        |
| ------------------- | ---------------------------------- | --------- | ------------------------------ |
| PostgreSQL          | `postgres:18-alpine`               | **5432**  | Relational database            |
| MySQL               | `mysql:latest`                     | **3306**  | Relational database            |
| MongoDB             | `mongo`                            | **27017** | NoSQL database                 |
| RabbitMQ            | `rabbitmq:3.8.9-management-alpine` | **5672**  | Message broker                 |
| RabbitMQ Management | Built into RabbitMQ                | **15672** | Web management interface       |
| Redis               | `redis:7-alpine`                   | **6379**  | In-memory cache and data store |

All services are connected through the `docker_containers` bridge network.

Persistent data is stored using Docker volumes:

* `postgres_data`
* `mysql_data`
* `mongodb_data`
* `redis_data`

---

# API

This repository does not expose an application API.

Instead, it provides infrastructure services that can be used by any application running locally or in Docker.

Available service endpoints include:

| Service                | Default Port |
| ---------------------- | -----------: |
| PostgreSQL             |         5432 |
| MySQL                  |         3306 |
| MongoDB                |        27017 |
| RabbitMQ               |         5672 |
| RabbitMQ Management UI |        15672 |
| Redis                  |         6379 |

---

# Roadmap

* [ ] Add pgAdmin support
* [ ] Add Mongo Express
* [ ] Add Redis Insight
* [ ] Add Adminer for MySQL and PostgreSQL
* [ ] Support Docker Compose profiles
* [ ] Add backup and restore scripts
* [ ] Add health checks for all services
* [ ] Add example `.env` files
* [ ] Add development and production Compose configurations
* [ ] Add GitHub Actions workflow

---

# License

This project is licensed under the **MIT License**.

You are free to use, modify, and distribute this project under the terms of the MIT License.
