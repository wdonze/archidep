# Deploy a web application with Docker Compose

The goal of this exercise is to deploy Guess It and its database with [Docker Compose](/2026/course/705-docker-compose/). You will describe both in a single file, run them on your computer, then run the same file on your cloud server.

On this page Table of contents

- [📜 Legend](#legend)
- [❗ Requirements](#requirements)
- [❓ What you are going to build](#what-you-are-going-to-build)
- [❗ Containerize the application](#containerize-the-application)
  - [❗ Create a `.dockerignore` file](#create-a-dockerignore-file)
  - [❗ Create a Dockerfile](#create-a-dockerfile)
- [❗ Describe the database](#describe-the-database)
  - [❗ Choose a password](#choose-a-password)
  - [❗ Prepare the table](#prepare-the-table)
  - [❗ Write the database service](#write-the-database-service)
  - [❗ Run the database](#run-the-database)
- [❗ Describe the application](#describe-the-application)
  - [❗ Run everything](#run-everything)
- [❗ Run the services in the background](#run-the-services-in-the-background)
- [❗ Keep the data](#keep-the-data)
- [❗ Commit and push your changes](#commit-and-push-your-changes)
- [❗ Deploy to your server](#deploy-to-your-server)
  - [❗ Clone your repository](#clone-your-repository)
  - [❗ Configure the deployment](#configure-the-deployment)
  - [❗ Run the services](#run-the-services)
  - [❗ Put nginx in front](#put-nginx-in-front)
  - [❓ Optional: serve it over HTTPS](#optional-serve-it-over-https)
  - [❗ Compare with your other deployment](#compare-with-your-other-deployment)
- [🏁 What have I done?](#what-have-i-done)
  - [🏛️ Architecture](#architecture)
- [📁 Where is everything?](#where-is-everything)
- [👾 Going further](#going-further)
  - [👾 Make the port configurable](#make-the-port-configurable)
  - [👾 Run several instances](#run-several-instances)
  - [👾 Separate the networks](#separate-the-networks)
  - [👾 Deploy the new version](#deploy-the-new-version)
- [💥 Troubleshooting](#troubleshooting)
  - [💥 `npm error code EACCES` when building the image](#npm-error-code-eacces-when-building-the-image)
  - [💥 `no configuration file provided: not found`](#no-configuration-file-provided-not-found)
  - [💥 `The "DB_PASSWORD" variable is not set. Defaulting to a blank string.`](#the-db_password-variable-is-not-set-defaulting-to-a-blank-string)
  - [💥 `service "db" refers to undefined volume db-data`](#service-db-refers-to-undefined-volume-db-data)
  - [💥 The leaderboard could not be loaded](#the-leaderboard-could-not-be-loaded)
  - [💥 `role "guessit" already exists`](#role-guessit-already-exists)
  - [💥 `relation "game" does not exist`](#relation-game-does-not-exist)
  - [💥 `password authentication failed for user "guessit"`](#password-authentication-failed-for-user-guessit)
  - [💥 `in 18+, these Docker images are configured to store database data in a format…`](#in-18-these-docker-images-are-configured-to-store-database-data-in-a-format)
  - [💥 `terminating connection due to administrator command`](#terminating-connection-due-to-administrator-command)
  - [💥 The browser cannot connect to port 12000](#the-browser-cannot-connect-to-port-12000)
  - [💥 My changes do not show](#my-changes-do-not-show)
  - [💥 `port is already allocated` or `address already in use`](#port-is-already-allocated-or-address-already-in-use)
  - [💥 502 Bad Gateway](#502-bad-gateway)
  - [💥 I see my other Guess It, or another of my sites](#i-see-my-other-guess-it-or-another-of-my-sites)

## 📜 Legend

Parts of this exercise are annotated with the following icons:

- ❗ A task you MUST perform to complete the exercise
- ❓ Optional step that you may perform to make sure that everything is working correctly, or to set up additional tools that are not required but can help you, or optional extra exercises to explore the topic further
- 👾 Advanced tips on how to go further (or challenges!)
- 🏁 The end of the exercise
- 🏛️ The architecture of the software you ran or deployed during this exercise
- 💥 Troubleshooting tips: how to fix common problems you might encounter

## ❗ Requirements[](#requirements)

🛠️

This exercise begins on your local machine (in the WSL on Windows).

You need [Docker Desktop](https://www.docker.com/products/docker-desktop/), which you installed in the [previous Docker exercise](/2026/course/702-docker-brewscale/). Make sure it is running.

You also need your fork of Guess It, which must take its configuration from the environment, as in the [configuration exercise](/2026/course/504-config-through-environment/). Move into it on your computer, and make sure it is up to date:

``` lumis
$> cd /path/to/projects/guessit-ex
$> git pull
```

Check that both lines of the configuration use `process.env`:

``` lumis
$> grep process.env server.js
const PORT = process.env.PORT || 3000;
const DATABASE_URL = process.env.DATABASE_URL || 'postgresql://guessit@localhost:5432/guessit';
```

Open the project in your favorite text editor.

## ❓ What you are going to build[](#what-you-are-going-to-build)

Take a look at the [architecture of Guess It behind nginx](/2026/course/511-nginx-reverse-proxy-deployment/#architecture), which you deployed earlier in the course:

In this diagram, a browser connects to nginx on port 80 of your server. nginx forwards the request to Guess It on port 3000, which connects to PostgreSQL on port 5432. systemd, the init process, started all three when the server booted.

Aside from systemd, your server runs three processes for this deployment:

- nginx, the **reverse proxy**.
- Guess It, the **application** itself, run by Node.js.
- PostgreSQL, its **database**.

You will keep the nginx of your server, and run the other two with Docker. [Each container has only one job](/2026/course/705-docker-compose/slides/#one-container-one-job), so your Compose file will describe two services:

- `app`, the application. There is no image of Guess It, so you will build one.
- `db`, the database. You will use the official PostgreSQL image.

These names are arbitrary, and you could choose any other names. You will type them in commands such as `docker compose logs app`, and the services will use them to reach each other.

You will need these documents:

- The [Dockerfile reference](https://docs.docker.com/reference/dockerfile/), for the instructions of a Dockerfile.
- The [Compose file reference](https://docs.docker.com/reference/compose-file/services/), for what can describe a service.

## ❗ Containerize the application[](#containerize-the-application)

You will write the recipe for the image of Guess It, as you did for [Brewscale](/2026/course/702-docker-brewscale/).

### ❗ Create a `.dockerignore` file[](#create-a-dockerignore-file)

Create a `.dockerignore` file at the root of the project, to keep these out of the image:

``` lumis
.env
.git
node_modules
```

You do not have a `.env` file yet. It will hold your database password, which must never be in an image: anyone who has the image can read all the files in it.

### ❗ Create a Dockerfile[](#create-a-dockerfile)

🛠️

This step is not written down for you: you must work out yourself what to put in the Dockerfile.

Create a `Dockerfile` at the root of the project. It must:

- Start from the official [Node.js image](https://hub.docker.com/_/node), in version 26. Choose the `slim` variant, `26-slim`: it has what Node.js needs to run and little else, so it is much smaller.
- Set a working directory, such as `/guessit`.
- Copy the files of the project into it.
- Install the dependencies, with the same command as on your server.
- Switch to a user without administrative privileges. You do not have to create one: the Node.js image comes with a user named `node`.
- Run the application in [production mode](https://github.com/ArchiDep/guessit-ex#run-in-production-mode).

Check that the image can be built:

``` lumis
$> docker build -t guessit .
```

You will not run this image yourself. Compose will build its own from the same Dockerfile.

📚

With this Dockerfile, Docker installs the dependencies again every time you change any file of the project. That is because of the [build cache](/2026/course/701-docker/#build-cache): once the `COPY` instruction copies something new, every instruction after it must run again.

You can avoid this by copying the two files that list the dependencies first, and the rest of the project after they are installed:

``` lumis
COPY package.json package-lock.json ./
RUN npm ci
COPY ./ ./
```

If you only change `server.js`, the first two instructions have nothing new, so Docker takes their layers from the cache.

Would you like to know more?

😎 Wonderful!

📚 Always tell me more!

😵‍💫 Stop telling me more...

## ❗ Describe the database[](#describe-the-database)

Create a `compose.yml` file at the root of the project:

``` lumis
name: guessit-docker

services:
  db:
    # You will describe the database here.
```

The `name` is the one of the **project**. Compose puts it in front of the names of the containers, networks and volumes it creates.

### ❗ Choose a password[](#choose-a-password)

The database needs a password, and the application needs the same one to connect. It must not be in `compose.yml`, which you will commit. You will put it in a file named `.env`, which Compose reads, and Git must ignore.

Tell Git to ignore that file **before** you create it. Open `.gitignore` in your editor, and add a section for it:

``` lumis
# https://git-scm.com/docs/gitignore

# Dependencies
node_modules

# Configuration
.env
```

Generate a password with the same command as in the [SFTP exercise](/2026/course/410-sftp-deployment/#generate-a-password), and write it directly into a new `.env` file at the root of the project:

``` lumis
$> echo "DB_PASSWORD=$(openssl rand -hex 16)" > .env
```

The shell runs the command between `$(` and `)` first, and puts its output in its place. Check the result, which must be a single line with a password of your own:

``` lumis
$> cat .env
DB_PASSWORD=********************************
```

Check that Git does not list `.env`:

``` lumis
$> git status --short
 M .gitignore
?? .dockerignore
?? Dockerfile
?? compose.yml
```

Compose replaces `${DB_PASSWORD}` with this password wherever you write it in `compose.yml`.

📚More information

Compose also has [secrets](https://docs.docker.com/compose/how-tos/use-secrets/), which give a password to a service as a file in its container rather than as an environment variable. The PostgreSQL image can read its password from such a file. Guess It cannot: it only reads the `DATABASE_URL` variable, so its code would have to change.

### ❗ Prepare the table[](#prepare-the-table)

On your server, you ran `schema.sql` to create the database user, the database and its table. The [PostgreSQL image](https://hub.docker.com/_/postgres) does part of that work. The first time it starts, it:

1.  Creates the user named by the `POSTGRES_USER` variable, with the password in `POSTGRES_PASSWORD`.
2.  Creates a database with the same name as the user.
3.  Runs the SQL files it finds in its `/docker-entrypoint-initdb.d` directory, in that database.

Only the table is left for you to create. You cannot give `schema.sql` to the image, since it would try to create a user that already exists, and stop there. Create a file named `init.sql` at the root of the project, with only the `CREATE TABLE` statement of `schema.sql`:

``` lumis
CREATE TABLE game (
  id         TEXT PRIMARY KEY,
  name       TEXT NOT NULL,
  secret     INTEGER NOT NULL,
  attempts   INTEGER NOT NULL DEFAULT 0,
  found_at   TIMESTAMPTZ,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

Leave `schema.sql` as it is. Your other deployments were made with it.

### ❗ Write the database service[](#write-the-database-service)

Describe the `db` service in `compose.yml`. It must:

| What                                                                      | Documentation                                                                         |
|:--------------------------------------------------------------------------|:--------------------------------------------------------------------------------------|
| Use version 18 of the official `postgres` image                           | [`image`](https://docs.docker.com/reference/compose-file/services/#image)             |
| Create a user named `guessit`, with the password of your `.env` file      | [`environment`](https://docs.docker.com/reference/compose-file/services/#environment) |
| Always be restarted when it stops                                         | [`restart`](https://docs.docker.com/reference/compose-file/services/#restart)         |
| Find your `init.sql` file in its `/docker-entrypoint-initdb.d/` directory | [`volumes`](https://docs.docker.com/reference/compose-file/services/#volumes)         |

``` lumis
name: guessit-docker

services:
  db:
    image: # ...
    environment: # ...
    restart: # ...
    volumes: # ...
```

The last one is a [bind mount](/2026/course/703-docker-isolation/#using-bind-mounts), written `<host-path>:<container-path>` as with the `-v` option of `docker run`. The path on your machine can be relative to the Compose file: `./init.sql`.

💎Tip

A container can modify what you mount in it, unless you add `:ro` (**r**ead **o**nly) after the path in the container. PostgreSQL only has to read `init.sql`, so mount it read-only.

### ❗ Run the database[](#run-the-database)

Start the `db` service:

``` lumis
$> docker compose up db
...
db-1  | /usr/local/bin/docker-entrypoint.sh: running /docker-entrypoint-initdb.d/init.sql
db-1  | CREATE TABLE
...
db-1  | PostgreSQL init process complete; ready for start up.
...
db-1  | 2026-12-17 09:26:16.013 UTC [1] LOG:  database system is ready to accept connections
```

Among the many lines of its log, check that it ran `init.sql` and created the table, and that it ends with `ready to accept connections`.

💥Troubleshooting

If something is wrong, stop the database with `Ctrl-C`, and delete it with `docker compose down --volumes`. Then fix your Compose file and try again. PostgreSQL only runs `init.sql` when it starts with no data, which is why you must delete what the failed attempt left.

Nothing can use the database yet. Stop it with `Ctrl-C`.

## ❗ Describe the application[](#describe-the-application)

Add an `app` service to `compose.yml`, next to `db`. It must:

| What                                                              | Documentation                                                                         |
|:------------------------------------------------------------------|:--------------------------------------------------------------------------------------|
| Build its image from the Dockerfile in the current directory      | [`build`](https://docs.docker.com/reference/compose-file/services/#build)             |
| Start after the database                                          | [`depends_on`](https://docs.docker.com/reference/compose-file/services/#depends_on)   |
| Have a `DATABASE_URL` variable with the URL of the database       | [`environment`](https://docs.docker.com/reference/compose-file/services/#environment) |
| Publish the port Guess It listens on as port 12000 of the machine | [`ports`](https://docs.docker.com/reference/compose-file/services/#ports)             |
| Always be restarted when it stops                                 | [`restart`](https://docs.docker.com/reference/compose-file/services/#restart)         |

``` lumis
name: guessit-docker

services:
  app:
    build: # ...
    depends_on: # ...
    environment: # ...
    ports: # ...
    restart: # ...

  db:
    # What you have already written.
```

The URL of the database has the shape `postgresql://USER:PASSWORD@HOST:PORT/DATABASE`. You know the user, the port and the database, and Compose can put the password in for you. What about the host? On your server, it is `localhost`. Can it be `localhost` here?

🤔Check your answer

No. Each container has [its own network](/2026/course/703-docker-isolation/), with its own loopback address. In the `app` container, `localhost` is that container itself, and PostgreSQL is not in it.

Compose creates a network that both services join, where each can [reach the other by its name](/2026/course/703-docker-isolation/#reach-a-container-by-its-name). The host is the name of the service: `db`.

### ❗ Run everything[](#run-everything)

Start both services:

``` lumis
$> docker compose up --build
```

The `--build` option makes Compose build the image of `app` again, which you need each time you have changed the code. You should see the logs of both services, including:

``` lumis
app-1  | Guess It is listening on http://localhost:3000
```

This is the address in the container. From your machine, use the port you have published: visit [http://localhost:12000](http://localhost:12000).

**It works!** 🎉 Play a game and win it, so that your name is in the leaderboard.

💎Tip

If the page says that the leaderboard could not be loaded, wait a few seconds and reload it. `depends_on` starts the database first, but does not wait for it to be ready. You can make Compose [wait for the database](/2026/course/705-docker-compose/#appendix-wait-for-the-database).

## ❗ Run the services in the background[](#run-the-services-in-the-background)

Stop the services with `Ctrl-C`, then start them again with the `--detach` option:

``` lumis
$> docker compose up --build --detach
```

You get your prompt back. The Docker daemon runs the containers in the background. List them:

``` lumis
$> docker compose ps
NAME                   IMAGE                COMMAND                  SERVICE   CREATED         STATUS         PORTS
guessit-docker-app-1   guessit-docker-app   "docker-entrypoint.s…"   app       2 minutes ago   Up 4 seconds   0.0.0.0:12000->3000/tcp, [::]:12000->3000/tcp
guessit-docker-db-1    postgres:18          "docker-entrypoint.s…"   db        2 minutes ago   Up 4 seconds   5432/tcp
```

Only `app` has a port published on your machine. Port 5432 of the database can only be reached from the network of the two services.

You no longer see the logs, but you can ask for those of a service:

``` lumis
$> docker compose logs app
```

The [Docker Compose command line](/2026/course/705-docker-compose/#the-docker-compose-command-line) has other useful commands.

## ❗ Keep the data[](#keep-the-data)

Your name should still be in the leaderboard at [http://localhost:12000](http://localhost:12000). Now remove the containers, and start the services again:

``` lumis
$> docker compose down
$> docker compose up --detach
```

Wait a few seconds, and reload the page. Your victory is gone! It survived when you stopped the services with `Ctrl-C`. Why not this time?

🤔Check your answer

`Ctrl-C` only **stopped** the containers, and you then started the same ones again. `docker compose down` **removed** them. `up` had to create new ones, with an empty database.

A container can be replaced at any time, so its data must be stored outside of it. Give the database a [named volume](/2026/course/703-docker-isolation/#using-volumes), mounted [where the `postgres` image stores its data](https://hub.docker.com/_/postgres#pgdata). Modify the `db` service, and declare the volume at the end of the file:

``` lumis
name: guessit-docker

services:
  # What you have written for the "app" service.

  db:
    # What you have already written for the "db" service.
    volumes:
      - './init.sql:/docker-entrypoint-initdb.d/init.sql:ro'
      - 'db-data:/var/lib/postgresql'

volumes:
  db-data:
```

`db-data` is a name, not a path, so Docker manages where it is stored. `init.sql` stays a bind mount: it is a file that you edit yourself.

Apply the change:

``` lumis
$> docker compose up --detach
...
 Volume guessit-docker_db-data Created
 Container guessit-docker-db-1 Recreated
...
```

You did not have to stop anything. Compose compared the file with what is running, created the volume, and replaced the container of the database.

Win another game, then remove the containers and start the services again:

``` lumis
$> docker compose down
$> docker compose up --detach
```

This time, your victory is still there. The volume is in Docker’s list, with the name of the project in front of it:

``` lumis
$> docker volume ls
DRIVER    VOLUME NAME
local     guessit-docker_db-data
...
```

Warning

`docker compose down --volumes` also removes the volumes, and all the data in them. Docker does not ask for confirmation.

## ❗ Commit and push your changes[](#commit-and-push-your-changes)

Add the files you have created, and check what you are about to commit. The `.env` file **must not** be in the list:

``` lumis
$> git add .dockerignore .gitignore Dockerfile compose.yml init.sql

$> git status --short
A  .dockerignore
M  .gitignore
A  Dockerfile
A  compose.yml
A  init.sql
```

Commit, and push to GitHub:

``` lumis
$> git commit -m "Run Guess It with Docker Compose"
$> git push origin main
```

You no longer need the containers on your computer. Remove them:

``` lumis
$> docker compose down
```

## ❗ Deploy to your server[](#deploy-to-your-server)

🛠️

Connect to your cloud server with SSH for this part of the exercise.

You will now run the same Compose file on your server, next to the Guess It that systemd runs, which stays as it is.

Check that Docker works on your server. You [installed it in the previous Docker exercise](/2026/course/702-docker-brewscale/#install-docker-on-the-server):

``` lumis
$> sudo docker run --rm hello-world

Hello from Docker!
This message shows that your installation appears to be working correctly.
...
```

### ❗ Clone your repository[](#clone-your-repository)

Create a directory for this deployment, and clone your fork into it, as in the [Git exercise](/2026/course/501-git-clone-deployment/#clone-the-repository) (replacing `jde` with your username, and `YOUR_GITHUB_USERNAME` with your GitHub username):

``` lumis
$> sudo mkdir /srv/guessit-docker
$> sudo chown jde:jde /srv/guessit-docker
$> git clone https://github.com/YOUR_GITHUB_USERNAME/guessit-ex.git /srv/guessit-docker
$> cd /srv/guessit-docker
```

Warning

Do not use `/srv/guessit` for this. It is the deployment that systemd runs, and that your pushes update.

### ❗ Configure the deployment[](#configure-the-deployment)

Your clone has everything but the `.env` file, which you did not commit. Your server gets one of its own, with another password: this is a new database, which has nothing to do with the one on your computer.

Create the file, and make it readable by you only before there is a password in it:

``` lumis
$> touch .env
$> chmod 600 .env
```

Then generate a password directly into it, as on your computer:

``` lumis
$> echo "DB_PASSWORD=$(openssl rand -hex 16)" > .env
```

Check that the file contains a password, and that only you can read it:

``` lumis
$> cat .env
DB_PASSWORD=********************************

$> ls -l .env
-rw------- 1 jde jde 45 Dec 17 10:12 .env
```

### ❗ Run the services[](#run-the-services)

Run the same command as on your computer, with `sudo`:

``` lumis
$> sudo docker compose up --build --detach
```

Check that both services are running:

``` lumis
$> sudo docker compose ps
NAME                   IMAGE                COMMAND                  SERVICE   CREATED          STATUS          PORTS
guessit-docker-app-1   guessit-docker-app   "docker-entrypoint.s…"   app       12 seconds ago   Up 10 seconds   0.0.0.0:12000->3000/tcp, [::]:12000->3000/tcp
guessit-docker-db-1    postgres:18          "docker-entrypoint.s…"   db        12 seconds ago   Up 11 seconds   5432/tcp
```

Your server already had a Guess It on port 3000 and a PostgreSQL on port 5432. Why are these two new ones not in conflict with them?

🤔Check your answer

Each container has its own network, so its ports are not those of the server. The only port these services take on your server is the one you have published: 12000.

### ❗ Put nginx in front[](#put-nginx-in-front)

Port 12000 is not open in your server’s firewall. As for your other applications, nginx will forward the requests to it. Choose a name for this site, such as `guessit-docker.jde.archidepN.ch`, with your own hostname after `guessit-docker.`.

Create a new nginx configuration file:

``` lumis
$> sudo nano /etc/nginx/sites-available/guessit-docker
```

Put this in it, with the name of your site:

``` lumis
server {
  listen 80;
  server_name guessit-docker.jde.archidepN.ch;

  # Forward every request to the port published by Docker.
  location / {
    proxy_pass http://127.0.0.1:12000;
  }
}
```

Enable it, check it, and reload nginx:

``` lumis
$> sudo ln -s /etc/nginx/sites-available/guessit-docker /etc/nginx/sites-enabled/guessit-docker
$> sudo nginx -t
$> sudo systemctl reload nginx
```

Visit your site with `http://`, e.g. `http://guessit-docker.jde.archidepN.ch`. Guess It is running in containers on your server!

Its leaderboard is empty. This deployment has a database of its own, separate from the one at `https://guessit.jde.archidepN.ch`, which keeps running.

### ❓ Optional: serve it over HTTPS[](#optional-serve-it-over-https)

Your new site does not have a certificate yet. Once it works over HTTP, run Certbot as in the [Certbot exercise](/2026/course/514-certbot-deployment/):

``` lumis
$> sudo certbot --nginx
```

Press Enter to select all the names it lists. If Certbot asks whether to expand your existing certificate, answer `E`: you will still have a single certificate, valid for this site too.

Warning

Run Certbot only once. Let’s Encrypt limits how many certificates your whole class can get each week.

### ❗ Compare with your other deployment[](#compare-with-your-other-deployment)

You now have two deployments of the same application on the same server. You did the first one yourself with systemd, and wrote the second one as a Docker Compose file. Here is how they compare:

| With systemd                                                 | With Docker Compose                         |
|:-------------------------------------------------------------|:--------------------------------------------|
| Install Node.js with `apt`                                   | `FROM node:26-slim`                         |
| Install PostgreSQL with `apt`                                | `image: postgres:18`                        |
| Create the database user, the database and the table         | `POSTGRES_USER` and `init.sql`              |
| Install the dependencies with `npm ci`                       | `RUN npm ci`                                |
| Create a user with `useradd`, and set `User=` in the unit    | `USER node`                                 |
| Set `ExecStart=` in the unit                                 | `CMD`                                       |
| Put the configuration in `/etc/guessit/guessit.env`          | `.env` and `environment`                    |
| Set `After=postgresql.service` in the unit                   | `depends_on`                                |
| Set `Restart=on-failure` in the unit, and enable the service | `restart: always`                           |
| Configure nginx to forward requests to port 3000             | `ports`, and nginx forwarding to port 12000 |

Apart from the `.env` file and nginx, everything in the right column is in your repository, so you only had to write it once for both machines.

## 🏁 What have I done?[](#what-have-i-done)

You have deployed an application and its database with a single file. It ran on your computer, then on your server, without any change. The only things your server needed were Docker, a password, and nginx in front.

**A Compose file describes the result you want**, not the steps to get there. Compose compares it with what is running, and does what is missing. This is why you always used the same command: to start everything the first time, and to give the running database its volume.

**Each container has one job.** The application and its database are separate services. You built an image for one, and used an official image as it is for the other. Each can be replaced without touching the other.

**Services reach each other by name.** Compose creates a network for them, in which the name of a service is its host name. `localhost` would not work: in a container, it is the container itself.

**Only what you publish can be reached from outside.** Your browser needs the application, so its port is published. Only the application needs the database, so the database’s port is not. This is also why two PostgreSQL servers can run on your server, both on port 5432.

**Containers are temporary, and data must not be.** Stopping a container keeps its data, but removing it does not. A volume exists independently of the containers that use it, so a new container finds the data of the previous one.

**The configuration stays out of the image and out of the repository.** The same code and the same Compose file work on both machines because what differs, the password, is given to the containers when they start.

**The Docker daemon does for containers what systemd does for services.** It runs them in the background, starts them again when they crash, and when the server boots. systemd is still there: it runs the Docker daemon.

### 🏛️ Architecture[](#architecture)

This is a simplified architecture of the main running processes and communication flow on your server at the end of this exercise. Step through the diagram to follow the deployment: the Docker daemon running the services of your Compose file, then your browser loading the page through nginx.

In this diagram, systemd, the init process, started nginx and the Docker daemon when your server booted. The daemon runs the two services of your Compose file, each in its own container, on the network Compose created for them. Only the port of Guess It is published, as port 12000 of your server. The Guess It and the PostgreSQL that systemd runs are not shown.

Your terminal is connected to your server over SSH. systemd, the init process, started nginx and the Docker daemon when the server booted. You have cloned your repository and created the `.env` file.

You run `docker compose up` with `sudo`: the Docker CLI reads `compose.yml` and `.env`, and connects to the Docker daemon’s local socket.

Nothing of what the file describes exists yet. The Docker CLI asks the daemon to build the image of `app`, then to create the rest, and waits.

The Docker daemon creates the network of the project, named after it: `guessit-docker_default`. It also creates the `db-data` volume.

The daemon starts the `db` service first, since `app` depends on it. PostgreSQL finds an empty volume: it creates the user and the database, and runs `init.sql`.

The daemon starts the `app` service, and publishes port 12000 of your server, forwarding it to port 3000 of the container.

The Docker daemon answers that everything is started. The Docker CLI exits because of `--detach`: the containers keep running.

You configure nginx for the new site and reload it. Then you open a browser on your computer.

You type the address of the new site into the browser, which connects to port 80 of your server, where nginx listens.

The browser sends an HTTP request for the home page, and waits for the answer.

nginx works: the name in the `Host` header is that of your new site, whose configuration proxies the request to `http://127.0.0.1:12000`.

nginx connects to port 12000 of your server. Docker forwards the connection to port 3000 of the container of Guess It.

nginx sends the request on to Guess It, and waits for the answer.

Guess It needs the leaderboard. It connects to the host `db` of its `DATABASE_URL`: on this network, that name is the address of the PostgreSQL container.

Guess It sends its query to PostgreSQL, and waits for the answer.

The rows of the leaderboard travel back to Guess It.

Guess It builds the page from the rows, and sends it back to nginx.

nginx sends the page on to the browser, which displays it.

nginx receives the browser’s requests and forwards them to the port that Docker publishes. Docker passes them on to the application in its container, which connects to the database in the other container, through the network that Compose created.

## 📁 Where is everything?[](#where-is-everything)

These are the files and directories of your server that matter for this deployment.

| Path                                                                                                                      | What it is                                                                       | What you did                                                                                      | Who uses it                                                                     |
|:--------------------------------------------------------------------------------------------------------------------------|:---------------------------------------------------------------------------------|:--------------------------------------------------------------------------------------------------|:--------------------------------------------------------------------------------|
| 📁 `/srv/guessit-docker` new                            | Your deployment: another clone of your repository                                | Created it with `sudo mkdir`, gave it to yourself with `sudo chown`, and cloned your fork into it | You, to deploy. Docker copies its files into the image                          |
| 📄 `/srv/guessit-docker/compose.yml` new                | The description of the services, their network and their volume                  | Wrote it on your computer, then cloned it                                                         | `docker compose`, every time you run it                                         |
| 📄 `/srv/guessit-docker/Dockerfile` new                 | The recipe for the image of Guess It                                             | Wrote it on your computer, then cloned it                                                         | Docker, to build the image                                                      |
| 📄 `/srv/guessit-docker/init.sql` new                   | The SQL that creates the table                                                   | Wrote it on your computer, then cloned it                                                         | PostgreSQL, only the first time it starts                                       |
| 📄 `/srv/guessit-docker/.env` new                       | The database password of this deployment                                         | Created it on the server, and protected it with `chmod 600`                                       | `docker compose`, which puts the password in the configuration of both services |
| 📁 `/var/lib/docker/volumes/guessit-docker_db-data` new | The volume: the data of the database                                             | Nothing directly: Compose created it                                                              | PostgreSQL, in its container                                                    |
| 📄 `/etc/nginx/sites-available/guessit-docker` new      | The configuration of the site: its name, and the port to forward its requests to | Wrote it with `sudo nano`, and enabled it with a link in `sites-enabled`                          | nginx                                                                           |
| 📁 `/srv/guessit`                                       | Your other deployment of Guess It                                                | Nothing: it has not changed                                                                       | systemd, to run it as before                                                    |

Node.js, the dependencies and PostgreSQL are not in this table: they are in the images, which Docker manages itself.

You can explore all of this yourself. For example:

``` lumis
# The volume, and the directory where Docker stores it.
$> sudo docker volume inspect guessit-docker_db-data

# The files of the application, as its container sees them.
$> cd /srv/guessit-docker
$> sudo docker compose exec app ls -la
```

## 👾 Going further[](#going-further)

These optional steps improve your Compose file. Each builds on the previous one.

🛠️

Do this part of the exercise on your computer, not on your server.

### 👾 Make the port configurable[](#make-the-port-configurable)

Port 12000 is written in the Compose file, but it might already be in use on another machine. Compose can take it from a variable, with a default value:

``` lumis
app:
  # ...
  ports:
    - '${GUESSIT_PORT:-12000}:3000'
```

It is still 12000, unless you set `GUESSIT_PORT` in the `.env` file. See how Compose [replaces variables](https://docs.docker.com/reference/compose-file/interpolation/).

### 👾 Run several instances[](#run-several-instances)

In the [horizontal scaling exercise](/2026/course/512-brewscale-deployment/), you ran three baristas behind nginx. Compose can run several containers of one service. Try it with three instances of Guess It:

``` lumis
$> docker compose up --detach --scale app=3
...
Bind for 0.0.0.0:12000 failed: port is already allocated
```

Why does it fail?

🤔Check your answer

The three containers are created from the same description, so each of them wants to publish its port as port 12000 of your machine. Only one can have it.

As with the baristas, you need a load balancer in front of them, which will be the only one to publish a port. Create a file named `site.conf` at the root of the project, with the configuration of nginx:

``` lumis
upstream guessit {
  # Share the turn among the worker processes of nginx.
  zone guessit 64k;
  server app:3000;
}

server {
  listen 80;

  location / {
    proxy_pass http://guessit;

    # Show which instance has answered.
    add_header X-Instance $upstream_addr;
  }
}
```

There is only one `server` in the upstream. The name `app` is the one of the service, so Docker’s DNS server answers with the addresses of all its containers, and nginx balances the load among them.

Add an `lb` service to your Compose file. The official [`nginx` image](https://hub.docker.com/_/nginx) has [a single site configuration](/2026/course/703-docker-isolation/#container-file-system-isolation), which you can replace with yours. Remove the `ports` of the `app` service, and set how many instances you want with `scale`:

``` lumis
name: guessit-docker

services:
  lb:
    image: nginx:1.30-alpine
    depends_on:
      - app
    ports:
      - '${GUESSIT_PORT:-12000}:80'
    restart: always
    volumes:
      - './site.conf:/etc/nginx/conf.d/default.conf:ro'

  app:
    # What you have already written, without "ports".
    scale: 3

  # What you have already written for the "db" service and the volume.
```

Apply the changes:

``` lumis
$> docker compose up --detach
```

Guess It is still at [http://localhost:12000](http://localhost:12000). Make a few requests, showing only the headers of the response (`-I`), and look at which instance answers:

``` lumis
$> curl -sI http://localhost:12000 | grep X-Instance
X-Instance: 172.21.0.4:3000
$> curl -sI http://localhost:12000 | grep X-Instance
X-Instance: 172.21.0.2:3000
$> curl -sI http://localhost:12000 | grep X-Instance
X-Instance: 172.21.0.3:3000
```

With systemd, you had to write a template and a target, and give each instance a port of its own. Here, every container has its own network, so they can all listen on port 3000.

📚More information

nginx asks for the addresses behind the name `app` only once, when it starts. If you change the number of instances while it is running, it does not know about the new ones. Restart it with `docker compose restart lb`.

The architecture of the main running processes and communication flow on your computer now looks like this. Step through the diagram to follow three requests, each answered by another instance:

In this diagram, the Docker daemon runs five containers on your computer. nginx, the load balancer, is the only one with a published port. It shares the requests among three instances of Guess It, which all listen on port 3000, each in its own container, and all use the same database.

Docker Desktop runs the Docker daemon, and the `db` service is already running. You have added the `lb` service to `compose.yml`, and changed the `app` service.

You run `docker compose up`: the Docker CLI reads `compose.yml`, and connects to the Docker daemon’s local socket.

The Docker CLI compares the file with what is running, and asks the daemon only for what must change. The `db` service has not changed, so it keeps running.

The daemon starts three containers of the `app` service, from the same image. None of them publishes a port.

The daemon starts nginx for the `lb` service, and publishes port 12000 of your computer, forwarding it to nginx’s port 80.

The Docker daemon answers that everything is started. The Docker CLI exits, and the containers keep running.

You open a browser.

You type `http://localhost:12000` into the browser, which connects to port 12000 of your computer. Docker forwards the connection to the load balancer.

The browser sends an HTTP request for the home page, and waits for the answer.

When it started, nginx asked Docker’s DNS server for the name `app`, and got the addresses of the three instances. It takes them in turn.

It is the turn of instance 1: nginx connects to it on port 3000, forwards the request, and waits for the answer.

Instance 1 connects to the database by its name, `db`, and queries the leaderboard.

The rows of the leaderboard travel back to instance 1.

Instance 1 builds the page, and sends it back to nginx.

nginx sends the page on to the browser, with the address of instance 1 in the `X-Instance` header.

You reload the page: the browser sends the same request again.

It is the turn of instance 2: nginx connects to it, also on port 3000, and forwards the request. Each container has its own network, so the ports are not in conflict.

Instance 2 gets the leaderboard from the same database as the others, and builds the same page.

The page travels back to nginx.

nginx sends the page on to the browser, with the address of instance 2 in the `X-Instance` header.

You reload the page once more.

It is the turn of instance 3: nginx connects to it, and forwards the request.

Instance 3 gets the leaderboard from the same database as the others, and builds the same page.

The page travels back to nginx.

nginx sends the page on to the browser, with the address of instance 3 in the `X-Instance` header.

### 👾 Separate the networks[](#separate-the-networks)

The load balancer has no reason to talk to the database. Yet it can, since all the services are in the same network. Check with netcat, from its container:

``` lumis
$> docker compose exec lb nc -zv db 5432
db (172.21.0.2:5432) open
```

If an attacker took control of nginx, they could try to connect to your database. You can prevent it with [two isolated networks](/2026/course/703-docker-isolation/#create-isolated-networks): one for the load balancer and the application, the other for the application and the database.

Declare them [at the top level of the Compose file](https://docs.docker.com/reference/compose-file/networks/), and say which services join each one:

``` lumis
services:
  lb:
    # ...
    networks:
      - front

  app:
    # ...
    networks:
      - front
      - back

  db:
    # ...
    networks:
      - back

networks:
  front:
  back:
```

Apply the change, then try again:

``` lumis
$> docker compose up --detach

$> docker compose exec lb nc -zv db 5432
nc: bad address 'db'
```

The load balancer no longer even knows the name of the database. Only the application is in both networks, and Guess It still works.

The architecture now looks like this, with the two networks. Step through the diagram to see which one each request goes through:

In this diagram, the load balancer is only in the `guessit-docker_front` network, and the database only in `guessit-docker_back`. The three instances of Guess It are in both, so they are the only containers that can reach the database.

Docker Desktop runs the Docker daemon. You have declared two networks in `compose.yml`, and said which services join each one. The containers that were running are not shown: all of them will be replaced.

You run `docker compose up`: the Docker CLI reads `compose.yml`, and connects to the Docker daemon’s local socket.

The networks of every service have changed, so the Docker CLI asks the daemon to create the two networks and to replace all the containers.

The daemon creates the two networks. Docker blocks the traffic between them.

The daemon starts PostgreSQL in the `back` network only. Its data is still there, in the `db-data` volume.

The daemon starts the three instances of Guess It, and connects each one to both networks.

The daemon starts nginx, the load balancer, in the `front` network only, and publishes its port 80 as port 12000 of your computer.

The Docker daemon answers that everything is started. The Docker CLI exits, and the containers keep running.

You open a browser.

You type `http://localhost:12000` into the browser, which connects to the load balancer through the published port.

The browser sends an HTTP request for the home page, and waits for the answer.

nginx forwards the request to instance 1 of Guess It, which it reaches through the `front` network.

Instance 1 queries the leaderboard from PostgreSQL, which it reaches through the other network, `back`.

The rows of the leaderboard travel back to instance 1.

Instance 1 builds the page, and sends it back to nginx.

nginx sends the page on to the browser.

The next requests go to the other instances, in turn. They use the same two networks and the same database.

If an attacker took control of nginx and looked for `db`, they would not even find its address: Docker’s DNS server only knows the names of the containers in the same networks.

### 👾 Deploy the new version[](#deploy-the-new-version)

To deploy these improvements, commit and push them with the new `site.conf` file, then update your server:

``` lumis
$> cd /srv/guessit-docker
$> git pull
$> sudo docker compose up --build --detach
```

The nginx of your server does not change: it still forwards the requests to port 12000, where the load balancer now answers.

Do you want to learn more? Read about the tools that [go further than Docker Compose](/2026/course/705-docker-compose/#appendix-going-further), or containerize an application of yours.

## 💥 Troubleshooting[](#troubleshooting)

Here’s a few tips about some problems you may encounter during this exercise. On your server, add `sudo` in front of the `docker` commands.

### 💥 `npm error code EACCES` when building the image[](#npm-error-code-eacces-when-building-the-image)

The build also says `permission denied, mkdir '/guessit/node_modules'`. The instructions of a Dockerfile run in order, and every `RUN` after the `USER` instruction runs as that user. The `node` user is not allowed to write in the working directory, which belongs to `root`.

Install the dependencies before you switch to the `node` user.

### 💥 `no configuration file provided: not found`[](#no-configuration-file-provided-not-found)

Compose did not find your `compose.yml` file. Run `docker compose` in the directory of your project: your clone of `guessit-ex` on your computer, or `/srv/guessit-docker` on your server.

If you are in the right directory on your server, but `ls` does not list `compose.yml`, the file is not in your repository on GitHub. [Commit and push it](#commit-and-push-your-changes) from your computer, then run `git pull` on the server.

### 💥 `The "DB_PASSWORD" variable is not set. Defaulting to a blank string.`[](#the-db_password-variable-is-not-set-defaulting-to-a-blank-string)

Compose did not find your password. The `.env` file must be in the same directory as `compose.yml`, and have a line that starts with `DB_PASSWORD=`. On your server, you must [create it](#configure-the-deployment), since it is not in your repository.

### 💥 `service "db" refers to undefined volume db-data`[](#service-db-refers-to-undefined-volume-db-data)

The `db` service uses a volume that the Compose file does not declare. Add the `volumes` section [at the end of the file](#keep-the-data), with `db-data:` in it.

This section must not be indented: like `services`, it starts at the beginning of the line. If it is indented like `app` and `db`, Compose takes it for a service named `volumes`, and reports an error about `services.volumes` instead.

### 💥 The leaderboard could not be loaded[](#the-leaderboard-could-not-be-loaded)

The application is running, but cannot use its database. Look at the end of its logs to find out why:

``` lumis
$> docker compose logs app
```

- `connect ECONNREFUSED 127.0.0.1:5432`: the application looks for the database in its own container. Check that the `app` service has a variable named exactly `DATABASE_URL`, and that the host in it is `db`, not `localhost`. Without this variable, Guess It uses the default URL in `server.js`, which has `localhost`.
- `connect ECONNREFUSED` with another address: the database is not ready yet. Wait a few seconds and reload the page. If the error remains, look at the logs of the database with `docker compose logs db`.
- `getaddrinfo ENOTFOUND` or `getaddrinfo EAI_AGAIN`: there is no running service with the name in your `DATABASE_URL`. The host must be `db`. If it is, the database itself is not running: find out why with `docker compose logs db`.
- Another error: see the entries below.

### 💥 `role "guessit" already exists`[](#role-guessit-already-exists)

The database stops when it starts for the first time, with this error in its logs. You have mounted `schema.sql` instead of `init.sql`. The PostgreSQL image has already created the user that `schema.sql` creates.

[Prepare the `init.sql` file](#prepare-the-table), mount it instead, and start again without the data of the failed attempt:

``` lumis
$> docker compose down --volumes
$> docker compose up --detach
```

### 💥 `relation "game" does not exist`[](#relation-game-does-not-exist)

The database has no table. PostgreSQL only runs `init.sql` the first time it starts, when it has no data. Either the file was not mounted correctly that time, or it failed.

Check the path of the file in `compose.yml`, and that `init.sql` is a file. If it did not exist when you started the service, Docker has created a directory with that name: delete it, and create the file.

Then delete the data and start again. **This also deletes the games played**:

``` lumis
$> docker compose down --volumes
$> docker compose up --detach
```

### 💥 `password authentication failed for user "guessit"`[](#password-authentication-failed-for-user-guessit)

You have changed the password in `.env` after the database was created. The PostgreSQL image only uses `POSTGRES_PASSWORD` the first time it starts. After that, the password is stored in the volume, with the rest of the data.

Put the previous password back in `.env`, and run `docker compose up --detach` again. If you no longer have it, and do not need the data, delete the volume with `docker compose down --volumes` before you start the services again.

### 💥 `in 18+, these Docker images are configured to store database data in a format…`[](#in-18-these-docker-images-are-configured-to-store-database-data-in-a-format)

The database keeps restarting, with this error in its logs, since you gave it a volume. The volume is mounted on `/var/lib/postgresql/data`. Many guides and AI assistants give this path, which was the right one before version 18 of the `postgres` image.

Mount the volume on `/var/lib/postgresql` instead, and run `docker compose up --detach` again.

### 💥 `terminating connection due to administrator command`[](#terminating-connection-due-to-administrator-command)

The logs of the application show this error and a long stack trace, followed by `Guess It is listening on http://localhost:3000`. You have nothing to do.

The database was stopped or replaced while the application was connected to it, for example when you gave it a volume. Guess It does not handle the loss of its connection, so it crashed, and Docker started it again because of `restart: always`.

### 💥 The browser cannot connect to port 12000[](#the-browser-cannot-connect-to-port-12000)

Check that the `app` service is running, and look at the `PORTS` column:

``` lumis
$> docker compose ps
```

It must show `12000->3000/tcp` for `app`: port 12000 of the machine is forwarded to port 3000 of the container, where Guess It listens. In `compose.yml`, the port of the machine comes first, as in the `-p` option of `docker run`. Fix the `ports` of the service, and run `docker compose up --detach` again.

### 💥 My changes do not show[](#my-changes-do-not-show)

If you have changed the code or the Dockerfile, Compose must build the image again. Without the `--build` option, it starts your services with the image it has already built:

``` lumis
$> docker compose up --build --detach
```

On your server, get your changes first with `git pull`, after pushing them from your computer.

### 💥 `port is already allocated` or `address already in use`[](#port-is-already-allocated-or-address-already-in-use)

Another program or container already uses port 12000 of the machine. Find the container with `docker ps`, or choose another port in `compose.yml`. If you change it on your server, change the `proxy_pass` directive of your nginx configuration as well.

### 💥 502 Bad Gateway[](#502-bad-gateway)

nginx received the request, but nothing answered at the address of its `proxy_pass` directive. Check with `sudo docker compose ps`, in `/srv/guessit-docker`, that the `app` service is running and publishes port 12000, and that your nginx configuration has the same port.

### 💥 I see my other Guess It, or another of my sites[](#i-see-my-other-guess-it-or-another-of-my-sites)

nginx found no configuration for the name in your browser’s address bar, so another one answered. Check that the `server_name` directive in `/etc/nginx/sites-available/guessit-docker` is exactly that name, that the link in `sites-enabled` exists, and that you have reloaded nginx.

If you used `https://` without running Certbot for this site, your browser also warns you that the certificate is not valid. Use `http://`, or [obtain a certificate](#optional-serve-it-over-https).

[Back to top](#top)
