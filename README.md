
# Ansible + Docker + Nginx Deployment

An automated DevOps deployment project using Ansible, Docker, Docker Compose, and Nginx.

## Project Overview

This project automates the deployment of an Nginx web server and API service using Ansible and Docker Compose.

## Technologies Used

- Ubuntu WSL 2
- Ansible
- Docker
- Docker Compose
- Nginx
- Traefik Whoami API
- Git and GitHub

## Architecture

1. Ansible automates the deployment process.
2. Docker Compose manages the containers.
3. Nginx serves the static HTML website.
4. Nginx reverse-proxies API requests to the API container.
5. Health and status endpoints verify Nginx availability.

## Project Structure

```text
nginx-lab/
├── ansible/
│   ├── deploy.yml
│   └── inventory.ini
└── app/
    ├── docker-compose.yml
    ├── html/
    │   └── index.html
    └── nginx/
        └── conf.d/
            └── default.conf
```

## Deployment

Run from the project directory:

```bash
ansible-playbook -i ansible/inventory.ini ansible/deploy.yml -K
```

## Access the Application

Website: http://localhost:8081/

### Test Endpoints

```bash
curl http://localhost:8081/
curl http://localhost:8081/health
curl http://localhost:8081/status
curl http://localhost:8081/api/
```

## Learning Outcomes

- Infrastructure automation using Ansible
- Container management using Docker Compose
- Nginx web server configuration
- Reverse proxy implementation
- Application health checks
- Git version control and GitHub deployment

## Environment

Tested locally using Ubuntu WSL 2 and Docker Desktop on Windows.

## Author

Abhinandh S
