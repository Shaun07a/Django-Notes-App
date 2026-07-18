# Django Notes App

A containerized Notes Management web application built with **Django**, **MySQL**, **Gunicorn**, **Nginx**, and **Docker Compose**. This project demonstrates how to deploy a Django application using a production-like Docker setup with a reverse proxy and database container.

## Features

- User-friendly Notes Management system
- Django backend
- MySQL database
- Gunicorn WSGI server
- Nginx reverse proxy
- Dockerized architecture
- Docker Compose for multi-container orchestration
- Persistent MySQL data using Docker volumes

## Tech Stack

- Python
- Django
- MySQL
- Gunicorn
- Nginx
- Docker
- Docker Compose

## Project Structure

```
django-notes-app/
│
├── nginx/
│   ├── Dockerfile
│   └── default.conf
│
├── notesapp/
├── app/
├── manage.py
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
├── .dockerignore
├── .env
└── README.md
```

## Prerequisites

- Docker Desktop
- Docker Compose

## Installation

Clone the repository

```bash
git clone https://github.com/<your-username>/django-notes-app.git
cd django-notes-app
```

Build and start the containers

```bash
docker compose up --build
```

Run in detached mode

```bash
docker compose up -d
```

Stop the containers

```bash
docker compose down
```

## Access the Application

Django

```
http://localhost:8000
```

Nginx

```
http://localhost
```

## Docker Services

| Service | Description |
|----------|-------------|
| Django | Backend application |
| MySQL | Database server |
| Gunicorn | WSGI application server |
| Nginx | Reverse proxy |

## Environment Variables

Create a `.env` file in the project root.

Example:

```env
SECRET_KEY=your_secret_key
DEBUG=False

DB_NAME=test_db
DB_USER=root
DB_PASSWORD=root
DB_HOST=db
DB_PORT=3306
```

## Useful Commands

Build containers

```bash
docker compose build
```

Start containers

```bash
docker compose up
```

Run in background

```bash
docker compose up -d
```

Stop containers

```bash
docker compose down
```

View logs

```bash
docker compose logs
```

View running containers

```bash
docker compose ps
```

Execute commands inside Django container

```bash
docker compose exec django bash
```

Run migrations

```bash
docker compose exec django python manage.py migrate
```

Create a superuser

```bash
docker compose exec django python manage.py createsuperuser
```

## Learning Outcomes

- Dockerizing Django applications
- Multi-container applications using Docker Compose
- Reverse proxy configuration with Nginx
- Connecting Django with MySQL
- Running Django using Gunicorn
- Managing persistent database storage with Docker volumes
- Container networking
- Health checks and service dependencies







---

If you found this project helpful, consider giving it a ⭐ on GitHub.
