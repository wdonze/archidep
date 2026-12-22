# Docker Compose

Learn the basics of [Docker Compose](https://docs.docker.com/compose/), a tool for defining and running **multi-container applications**.

**Recommended reading**

- [Docker](/2026/course/701-docker/)
- [Docker Isolation](/2026/course/703-docker-isolation/)

On this page Table of contents

- [Presentation](#presentation)
- [The Docker Compose command line](#the-docker-compose-command-line)
- [Other Compose concepts](#other-compose-concepts)
- [References](#references)
- [Appendix: wait for the database](#appendix-wait-for-the-database)
  - [Started is not ready](#started-is-not-ready)
  - [Add a healthcheck](#add-a-healthcheck)
  - [Wait until it is healthy](#wait-until-it-is-healthy)
  - [What it does not do](#what-it-does-not-do)
- [Appendix: going further](#appendix-going-further)

## Presentation

[](/2026/course/705-docker-compose/slides/?show-notes=true) [](/2026/course/705-docker-compose/slides/)

## The Docker Compose command line[](#the-docker-compose-command-line)

The `docker compose` command works with the `compose.yml` file in the current directory. It can:

- Create and start services, or update them to match the Compose file:
  - [`docker compose up [service]`](https://docs.docker.com/reference/cli/docker/compose/up/), with the `--detach` option to run them in the background, and the `--build` option to build their images again first, which you need when your code has changed
- Build the images of services without starting them:
  - [`docker compose build [service]`](https://docs.docker.com/reference/cli/docker/compose/build/)
- View the status of running services:
  - [`docker compose ps [service]`](https://docs.docker.com/reference/cli/docker/compose/ps/)
- Show the log output of services, and keep following it with `--follow`:
  - [`docker compose logs [--follow] [service]`](https://docs.docker.com/reference/cli/docker/compose/logs/)
- Stop services, but keep their containers:
  - [`docker compose stop [service]`](https://docs.docker.com/reference/cli/docker/compose/stop/)
- Stop services, and remove their containers and their network:
  - [`docker compose down`](https://docs.docker.com/reference/cli/docker/compose/down/)

Since `down` removes the containers, anything that was only in their file systems is lost. Named volumes are kept, unless you add the `--volumes` option.

📚More information

Read the [`docker compose` command reference](https://docs.docker.com/reference/cli/docker/compose/) or run `docker compose help` for a complete list of commands and options.

## Other Compose concepts[](#other-compose-concepts)

[**Networks**](https://docs.docker.com/engine/network/) allow services to communicate with each other. Compose creates one for your application, which all of its services join. Each service can [reach the others by name](/2026/course/703-docker-isolation/#reach-a-container-by-its-name): the name of a service is also its host name. You can also [define several networks](https://docs.docker.com/reference/compose-file/networks/), to choose which services can communicate with each other.

[**Volumes**](https://docs.docker.com/engine/storage/volumes/) keep [data outside of the containers](/2026/course/703-docker-isolation/#persistent-storage), so that it is still there when a container is replaced. A named volume is declared [at the top level of the Compose file](https://docs.docker.com/reference/compose-file/volumes/), and mounted by the services that need it.

You will use these concepts in the following exercise.

## References[](#references)

- [Docker Compose](https://docs.docker.com/compose/)
- [Containers philosophy](https://dev.to/iblancasa/containers-philosophy-2714)
- [The First Thing You Should Know When Learning About Docker Containers](https://medium.com/factualopinions/the-first-thing-you-should-know-when-learning-about-docker-containers-e0de29ddb6c3)

## Appendix: wait for the database[](#appendix-wait-for-the-database)

[`depends_on`](https://docs.docker.com/reference/compose-file/services/#depends_on) tells Compose in which order to start the services. In this example, `app` depends on `db`, so Compose starts the database first:

``` lumis
services:
  app:
    build: .
    depends_on:
      - db
    restart: always
    # ...
  db:
    image: postgres:18
    restart: always
    # ...
```

Yet the first time you start these services, the logs of the application may look like this:

``` lumis
$> docker compose logs app
app-1  | Error: connect ECONNREFUSED 172.18.0.2:5432
app-1  | Error: connect ECONNREFUSED 172.18.0.2:5432
app-1  | Error: connect ECONNREFUSED 172.18.0.2:5432
app-1  | Connected to the database
app-1  | Listening on port 3000
```

### Started is not ready[](#started-is-not-ready)

**A container is started as soon as its process is running.** That does not mean that the process can already do its job. PostgreSQL needs a few seconds to create its database the first time, and only then does it listen on its port. Compose does not know that: it started the container of `db`, so it starts the one of `app`, whose first connection is refused.

In this example, the application exits when it cannot connect, and `restart: always` starts it again until it succeeds. It works in the end, by crashing until the database is ready. An application that does not exit may instead keep running without its database.

### Add a healthcheck[](#add-a-healthcheck)

A **healthcheck** is a command that Docker runs regularly in a container, to find out whether it can do its job. Its [exit status](/2026/course/408-unix-processes/#exit-status) is the answer: 0 if the container is healthy, 1 if it is not.

Only the service knows what being ready means, so each kind of service has its own command. PostgreSQL comes with one made for this, [`pg_isready`](https://www.postgresql.org/docs/18/app-pg-isready.html), which checks that the server accepts connections:

``` lumis
services:
  db:
    image: postgres:18
    healthcheck:
      test: pg_isready --host localhost --username app
      interval: 5s
      timeout: 3s
      retries: 5
      start_period: 30s
    # ...
```

Docker runs this command every 5 seconds (`interval`), and considers that it failed if it takes more than 3 seconds (`timeout`). After 5 failures in a row (`retries`), the container is unhealthy. Failures do not count during the first 30 seconds (`start_period`), to leave the database the time to start.

The status of the container now also shows its health, which is `starting`, `healthy` or `unhealthy`:

``` lumis
$> docker compose ps db
NAME        IMAGE         COMMAND                  SERVICE   CREATED         STATUS                   PORTS
blog-db-1   postgres:18   "docker-entrypoint.s…"   db        6 seconds ago   Up 5 seconds (healthy)   5432/tcp
```

📚More information

Why `--host localhost`? The first time it starts, the `postgres` image runs a temporary server to create the database, then stops it and starts the real one. The temporary server does not listen on any port, only on a [Unix socket](/2026/course/402-unix-basics/#appendix-unix-file-types), which is what `pg_isready` uses by default. With `--host localhost`, it connects to the port, as your application does, and cannot mistake the temporary server for the real one.

### Wait until it is healthy[](#wait-until-it-is-healthy)

A healthcheck alone does not change when `app` starts. You must also tell Compose what to wait for, with the long form of `depends_on`:

``` lumis
services:
  app:
    build: .
    depends_on:
      db:
        condition: service_healthy
    restart: always
    # ...
```

With `service_healthy`, Compose waits for the healthcheck of `db` to succeed before it starts `app`. The short form you saw before means `service_started`.

``` lumis
$> docker compose up --detach
...
 Container blog-db-1 Starting
 Container blog-db-1 Started
 Container blog-db-1 Waiting
 Container blog-db-1 Healthy
 Container blog-app-1 Starting
 Container blog-app-1 Started

$> docker compose logs app
app-1  | Connected to the database
app-1  | Listening on port 3000
```

If the database becomes unhealthy instead, Compose does not start the application, and tells you which service is the problem:

``` lumis
$> docker compose up --detach
...
dependency failed to start: container blog-db-1 is unhealthy
```

### What it does not do[](#what-it-does-not-do)

These conditions are only checked **when Compose starts the services**. They do not replace two other things:

- **An application that handles errors.** The database can also stop or restart later, while the application is running. The application must then be able to connect again by itself.
- **A restart policy.** `restart: always` starts a container again when its process stops, not when it becomes unhealthy. An unhealthy container keeps running until you do something about it.

## Appendix: going further[](#appendix-going-further)

The following tools are (completely) out of scope for this course, but interesting to learn about if you want to go further with Docker:

- [Traefik](https://traefik.io) is a **reverse proxy made to work with containers**. With it, you can get rid of nginx and its site configuration files: it asks the Docker daemon which containers are running, and [configures itself automatically](https://doc.traefik.io/traefik/providers/docker/).
- [**Configs**](https://docs.docker.com/reference/compose-file/configs/) and [**secrets**](https://docs.docker.com/compose/how-tos/use-secrets/) are two other things a Compose file can describe. A service only has access to the ones it is explicitly given, which are mounted as files in its containers. Configs change how a service behaves without building its image again. Secrets are for sensitive data, such as passwords.
- [Docker Swarm](https://docs.docker.com/engine/swarm/) connects the Docker engines of several servers together, allowing you to **use separate machines as one pool of resources**. You can deploy a Compose file to a swarm, which distributes the containers among its machines.
- If you want to go even further into large-scale Docker deployments, look at [Kubernetes](https://kubernetes.io), an open-source system for **automating deployment, scaling, and management of containerized applications**. It groups containers that make up an application into logical units for easy management and discovery.

[Back to top](#top)
