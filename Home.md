### Runbook

This full-stack application contains 5 services:

- React frontend
- Java backend
- PostgreSQL
- Redis
- MongoDB

Pre pequirements:

- Docker >= 25
- docker compose >= 2.27

  For starting application, please, download repository:

HTTPS: `https://github.com/AndriiKhomik/java-fullstack.git`
SSH: `git@github.com:AndriiKhomik/java-fullstack.git`

 cd to root folder of project and run:

  $\color{blue}{\textsf{docker compose up -d --build}}$

### Manual setup
Create docker containers for:
* [Java backend](https://github.com/AndriiKhomik/java-fullstack/blob/dev/Dockerfile) with Tomcat version 9.0.50
* [React frontend](https://github.com/AndriiKhomik/java-fullstack/blob/dev/frontend/Dockerfile) with Node version 14
* [NGINX](https://github.com/AndriiKhomik/java-fullstack/blob/dev/nginx/Dockerfile)
* [Docker compose](https://github.com/AndriiKhomik/java-fullstack/blob/dev/docker-compose.yaml). In this file described another images which downloaded directly from the [Docker hub](https://hub.docker.com/)
Also be aware that docker compose uses secret variables which are under `.gitignore` file.
