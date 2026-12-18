# Deploy Minesweeper, a Phoenix (Elixir) web application with a PostgreSQL database

The goal of this exercise is to put in practice the knowledge acquired during previous exercises to deploy a new application from scratch on your server. The application you must deploy is a small web game, a [minesweeper](https://en.wikipedia.org/wiki/Minesweeper_(video_game)). Its code is [available on GitHub](https://github.com/ArchiDep/minesweeper), and you can play it at [https://minesweeper.archidep.ch](https://minesweeper.archidep.ch) to see what you will deploy.

It has two parts:

- The backend is an [Elixir](https://elixir-lang.org) web application, built with the [Phoenix](https://www.phoenixframework.org) web framework. It renders the home page in HTML, and provides a [JSON](https://en.wikipedia.org/wiki/JSON) [API](https://en.wikipedia.org/wiki/API) to start games and play moves. It stores the games in a [PostgreSQL](https://www.postgresql.org) database.
- The frontend is the code of the page, written in [Elm](https://elm-lang.org) and compiled to JavaScript. It runs in the browser, and makes [AJAX requests](https://en.wikipedia.org/wiki/Ajax_(programming)) to the backend’s API as you play.

You do not need to know the specifics of these technologies. Your goal is only to deploy the application as indicated by the instructions. You will not need to modify it except for a very small change at the end to test your automated deployment.

You must deploy the provided application in the same way as Guess It in previous exercises:

- Install the language necessary to build the application, which is different from Guess It’s.
- Clone your fork of the application into a deployment directory in `/srv`.
- Run the application as a systemd service, as a dedicated user, with its configuration in a file in `/etc`.
- Serve the application through nginx acting as a reverse proxy.
- Provision a TLS certificate for the application and configure nginx to use it.
- Set up an automated deployment via a Git hook for this application.

Your deployment **MUST** meet the following requirements:

- The application **MUST** be reachable at `https://minesweeper.jde.archidepN.ch` (replacing `jde` with your username and `archidepN.ch` with your class’s domain).
- The application **MUST** run in production mode, as a Mix release (see its documentation).
- The application **MUST** be run by systemd, which **MUST** start it automatically when your server boots, and restart it if it crashes.
- The application **MUST** run as a dedicated system user named `minesweeper`, not as your own user (e.g. `jde`). This user **MUST NOT** be able to log in, and **MUST NOT** be allowed to use `sudo`.
- The deployment **MUST** be a clone of your fork of the repository in `/srv/minesweeper`, owned by your own user. The `minesweeper` user **MUST** be able to read it, but **MUST NOT** be able to modify it.
- The configuration of the application **MUST** be in a configuration file that only `root` can read, somewhere under the `/etc` directory. It **MUST NOT** be in the code: `git status` in `/srv/minesweeper` **MUST** show no changes, and you **MUST NOT** use the application’s `config/local.exs` configuration file.
- The application **MUST** be accessible **only through nginx**. It **MUST NOT** be exposed directly on a publicly accessible port. In the cloud servers used in this course, ports 3000 and 3001 are open for testing. **DO NOT** use these ports in the final setup.
- Clients accessing the application over HTTP **MUST** be redirected to HTTPS.
- Pushing a new commit to your server **MUST** deploy it: a Git hook **MUST** update the dependencies, build the new version of the application, and restart it.

On this page Table of contents

- [🏆 Graded exercise](#graded-exercise)
- [📜 Legend](#legend)
- [❗ Getting started](#getting-started)
- [❗ Fork the repository](#fork-the-repository)
- [❗ Install the requirements](#install-the-requirements)
  - [❓ Optional: check that everything has been correctly installed](#optional-check-that-everything-has-been-correctly-installed)
- [❗ Create the deployment directory](#create-the-deployment-directory)
- [❗ Perform the initial setup](#perform-the-initial-setup)
  - [❓ Optional: run the automated tests](#optional-run-the-automated-tests)
  - [❓ Optional: run the application in development mode](#optional-run-the-application-in-development-mode)
- [❗ Run the application in production mode](#run-the-application-in-production-mode)
- [❗ Create a dedicated user](#create-a-dedicated-user)
- [❗ Put the configuration in a file](#put-the-configuration-in-a-file)
- [❗ Create a systemd service](#create-a-systemd-service)
- [❗ Serve the application through nginx](#serve-the-application-through-nginx)
- [❗ Provision a TLS certificate](#provision-a-tls-certificate)
- [❗ Set up an automated deployment with a Git hook](#set-up-an-automated-deployment-with-a-git-hook)
  - [❗ Test the automated deployment](#test-the-automated-deployment)
- [❗ Delivery instructions](#delivery-instructions)
- [🏁 What have I done?](#what-have-i-done)
  - [🏛️ Architecture](#architecture)
- [💥 Troubleshooting](#troubleshooting)
  - [💥 `elixir: command not found` or `mix: command not found`](#elixir-command-not-found-or-mix-command-not-found)
  - [💥 `Shall I install Hex?`](#shall-i-install-hex)
  - [💥 Warnings when compiling (xref, unused require)](#warnings-when-compiling-xref-unused-require)
  - [💥 `inotify-tools` is needed to run `file_system`](#inotify-tools-is-needed-to-run-file_system)
  - [💥 Daemons using outdated libraries](#daemons-using-outdated-libraries)
  - [💥 `password authentication failed for user "minesweeper"`](#password-authentication-failed-for-user-minesweeper)
  - [💥 `Secret key base is not set`](#secret-key-base-is-not-set)
  - [💥 `eaddrinuse`: port 3000 is already in use](#eaddrinuse-port-3000-is-already-in-use)
  - [💥 `eaddrinuse`: port 3001 is already in use](#eaddrinuse-port-3001-is-already-in-use)
  - [💥 My systemd service does not start](#my-systemd-service-does-not-start)
  - [💥 My push is rejected, or my hook does not run](#my-push-is-rejected-or-my-hook-does-not-run)
  - [💥 `[emerg] could not build server_names_hash, you should increase server_names_hash_bucket_size`](#emerg-could-not-build-server_names_hash-you-should-increase-server_names_hash_bucket_size)
  - [💥 502 Bad Gateway](#502-bad-gateway)
  - [💥 I forgot to fork the Minesweeper repository and I have already cloned it](#i-forgot-to-fork-the-minesweeper-repository-and-i-have-already-cloned-it)
  - [💥 I don’t remember the password I used for the `minesweeper` PostgreSQL user](#i-dont-remember-the-password-i-used-for-the-minesweeper-postgresql-user)
  - [💥 I made the `minesweeper` PostgreSQL user a superuser](#i-made-the-minesweeper-postgresql-user-a-superuser)
  - [💥 PostgreSQL debugging](#postgresql-debugging)
  - [💥 Updating your fork of the repository](#updating-your-fork-of-the-repository)
  - [💥 `too many certificates already issued`](#too-many-certificates-already-issued)

## 🏆 Graded exercise

This exercise will be **graded**. Your submission will be evaluated and will contribute to your final grade in this course.

## 📜 Legend

Parts of this exercise are annotated with the following icons:

- ❗ A task you MUST perform to complete the exercise
- ❓ Optional step that you may perform to make sure that everything is working correctly, or to set up additional tools that are not required but can help you, or optional extra exercises to explore the topic further
- 👾 Advanced tips on how to go further (or challenges!)
- 🏁 The end of the exercise
- 🏛️ The architecture of the software you ran or deployed during this exercise
- 💥 Troubleshooting tips: how to fix common problems you might encounter

## ❗ Getting started[](#getting-started)

🛠️

The [project’s README](https://github.com/ArchiDep/minesweeper#readme) explains how to set up and run the application. That README is generic: it is not written specifically for this course or this exercise.

The instructions on **this page** explain what you must do, and remind you how you did it for Guess It.

The instructions in the project’s README will be useful to you at various points, but be careful not to blindly copy-paste and execute commands from it without understanding what you are doing in the context of the exercise. Some of the provided commands are usable as they are, others must be adapted to your deployment, and some are not needed at all.

📚

What are Elixir, Erlang, Phoenix and Elm? Minesweeper uses the following technologies:

- The backend is written in [Elixir](https://elixir-lang.org), a programming language designed for building scalable and maintainable applications.
  - Elixir runs on the [Erlang](https://www.erlang.org) virtual machine, known as the BEAM, which was created to run telephone switches that must never stop. Elixir code is compiled to bytecode that this virtual machine runs, much like Java code is compiled to bytecode for the Java Virtual Machine.
  - [Phoenix](https://www.phoenixframework.org) is a web framework written in Elixir, much like [Express](https://expressjs.com) is a web framework for Node.js, or [Laravel](https://laravel.com) for PHP.
- The frontend is written in [Elm](https://elm-lang.org), a functional language for web frontends whose compiler catches most mistakes before the code ever runs, and explains them in famously helpful error messages. Browsers do not run Elm: its compiler translates it to JavaScript, which they do run. npm installs that compiler with the frontend’s other dependencies.
- [PostgreSQL](https://www.postgresql.org) is a powerful, open source object-relational database system, the same one Guess It uses.

Would you like to know more?

✨ Fabulous!

📚 Always tell me more!

😵‍💫 Stop telling me more...

## ❗ Fork the repository[](#fork-the-repository)

You must [fork](https://docs.github.com/en/get-started/quickstart/fork-a-repo) the [application’s repository](https://github.com/ArchiDep/minesweeper) to your own GitHub account, because this exercise requires that you make changes to the application later, after setting up the automated deployment with a Git hook.

Warning

On your computer, use your **own** repository’s **SSH** clone URL. This way you will have push access to your repository.

On your server, use your **own** repository’s **HTTPS** clone URL, as in the [Git clone exercise](/2026/course/501-git-clone-deployment/). Since the repository is public, you will be able to clone it without authentication. You will not need push access on your server.

## ❗ Install the requirements[](#install-the-requirements)

🛠️

Connect to your cloud server with SSH for this part.

The [project’s README](https://github.com/ArchiDep/minesweeper#readme) lists the requirements of the application. You already have two of them on your server:

- **PostgreSQL**, which you installed in the [SFTP exercise](/2026/course/410-sftp-deployment/#install-postgresql) for Guess It. Minesweeper will have a database of its own on the same PostgreSQL server.
- **Node.js**, which you also installed in the [SFTP exercise](/2026/course/410-sftp-deployment/#install-nodejs). It is only used to build Minesweeper’s frontend: unlike Guess It, Minesweeper does not run with Node.js.

Check that their versions are compatible with the README’s requirements:

``` lumis
$> psql --version
$> node --version
```

You must install **Erlang and Elixir** yourself. The version of Elixir that Ubuntu provides is not the same on every version of Ubuntu, and may be too old, so use the [installation script](https://elixir-lang.org/install/#install-scripts) provided by the Elixir project instead. Download it, then run it with the versions of Elixir and Erlang/OTP to install:

``` lumis
$> cd ~

$> curl -fsSO https://elixir-lang.org/install.sh

$> sh install.sh elixir@1.20.5 otp@29.1.3
...
checking OTP... 29 ok
checking Elixir... 1.20.5 ok

Run this (or add to your ~/.bashrc or similar file):
    ...
```

💎Tip

`curl -fsSO` saves the script in a file named after the URL, `install.sh`, instead of printing it. You can read it with `less install.sh` before running it, which is a good habit with any script downloaded from the Internet.

The script installed Erlang and Elixir in a directory of your home, `~/.elixir-install`, without `sudo`. Your shell does not know about them yet: the [`PATH` environment variable](https://en.wikipedia.org/wiki/PATH_(variable)) lists the directories where it looks for commands, and does not include theirs. Add the two lines the script printed to the end of your `~/.bashrc` file, which your shell reads when it starts:

``` lumis
$> echo 'export PATH=$HOME/.elixir-install/installs/otp/29.1.3/bin:$PATH' >> ~/.bashrc
$> echo 'export PATH=$HOME/.elixir-install/installs/elixir/1.20.5-otp-29/bin:$PATH' >> ~/.bashrc
```

Warning

Use single quotes, as above, so that `$HOME` and `$PATH` are written in the file as they are, rather than replaced by their current values. Use `>>`, which adds to the end of the file, and not `>`, which would replace the whole file.

Close your SSH connection and connect again, so that your shell reads `~/.bashrc` with the new lines.

### ❓ Optional: check that everything has been correctly installed[](#optional-check-that-everything-has-been-correctly-installed)

You can check that **Erlang and Elixir have been correctly installed** by displaying the version of the `elixir` command:

``` lumis
$> elixir --version
Erlang/OTP 29 [erts-17.1.2] [source] [64-bit] ... [jit]

Elixir 1.20.5 (compiled with Erlang/OTP 29)
```

You can also check that Elixir is working correctly by running the following command which executes Elixir code directly from the command line and prints the result:

``` lumis
$> elixir -e 'IO.puts(1 + 2)'
3
```

📚

The installation script downloaded Erlang and Elixir already compiled, so it did not need to build them from source. It installed them for your user only: the other users of your server, including the `minesweeper` user you will create later, cannot get into your home directory to use them.

That is not a problem. Elixir is needed to **build** Minesweeper, which you will do as yourself, by hand and later in your Git hook. Once built, a Mix release of the application contains a copy of the Erlang virtual machine, and runs without Elixir being installed at all.

Would you like to know more?

🌟 Wonderful!

📚 Always tell me more!

😵‍💫 Stop telling me more...

## ❗ Create the deployment directory[](#create-the-deployment-directory)

Create the `/srv/minesweeper` directory and give it to yourself, as you did for Guess It in the [Git clone exercise](/2026/course/501-git-clone-deployment/#create-the-deployment-directory). Then clone your fork into it.

Warning

Since you will need to commit and push changes later, **DO NOT** use the `https://github.com/ArchiDep/minesweeper.git` URL to clone the repository as suggested in the README. That repository belongs to the course. **Use your own fork’s HTTPS clone URL**.

Do not run `git clone`, `mix` or `npm` with `sudo` in this exercise. The files they create would belong to `root`.

## ❗ Perform the initial setup[](#perform-the-initial-setup)

You must perform the **initial setup** instructions indicated in the [project’s README](https://github.com/ArchiDep/minesweeper#readme), in `/srv/minesweeper`.

💎Tip

You can stop when you reach the step where you need to “Configure the application”, and continue with the next step of the exercise.

📚

What did these commands do? Read this section if you want to understand what you have done so far.

**📚 The PostgreSQL `createuser` and `createdb` commands**

The setup instructions use the `createuser` and `createdb` commands. These commands come with the PostgreSQL server and can be used to manage PostgreSQL users and databases on the command line:

- The **`createuser --interactive --pwprompt minesweeper` command** creates a PostgreSQL user named “minesweeper” and asks you to define a password for that user. The application will use this PostgreSQL username and password to connect to the database.
- The **`createdb --owner minesweeper minesweeper` command** creates an empty PostgreSQL database named “minesweeper” and owned by the “minesweeper” user. This is the database that the application will use.

They do the same as the `CREATE USER` and `CREATE DATABASE` queries of Guess It’s `schema.sql`, which you ran in the [SFTP exercise](/2026/course/410-sftp-deployment/).

The commands are prefixed with `sudo -u postgres` to run them as the `postgres` Unix user, which was created when you installed PostgreSQL, and which has administrative privileges on the entire PostgreSQL server.

**📚 The `mix` command**

[Mix](https://hexdocs.pm/mix/) is the build tool of Elixir, much like [npm](https://www.npmjs.com) for Node.js:

- **`mix deps.get`** downloads the application’s dependencies, the Elixir libraries it requires to work, like the Phoenix web framework. They are downloaded from [Hex](https://hex.pm), the package registry of the Elixir ecosystem, and saved in the `deps` directory, as npm saves them in `node_modules`.
- **`mix compile`** compiles the Elixir source code into bytecode for the Erlang virtual machine, in the `_build` directory.

The `deps`, `_build` and `priv/static` directories are listed in the project’s `.gitignore` file, like `node_modules` for Guess It: they are not committed, and `git status` does not show them.

Would you like to know more?

🎉 Terrific!

📚 Always tell me more!

😵‍💫 Stop telling me more...

### ❓ Optional: run the automated tests[](#optional-run-the-automated-tests)

Minesweeper includes an automated test suite. [Automated tests](https://en.wikipedia.org/wiki/Test_automation) are programs that check that the application works by simulating input and checking output. Running these tests is entirely optional, but it will make sure that everything is working properly, including that the application can connect to and migrate its database.

Follow the instructions in the project’s README on [how to set up and run them](https://github.com/ArchiDep/minesweeper#run-the-automated-tests).

Use the secret secret key base you generated during the initial setup, or generate a new one by running `mix phx.gen.secret` in `/srv/minesweeper`. Copy it for the next command.

Run the tests against the separate `minesweeper-test` database the README asked you to create, not the `minesweeper` database: **the database connection URL must end with `/minesweeper-test`**. Provide configuration as environment variables. For example:

``` lumis
$> MINESWEEPER_DATABASE_URL='ecto://minesweeper:********@localhost:5432/minesweeper-test' \
   MINESWEEPER_SECRET_KEY_BASE='********' \
   MIX_ENV=test mix test
```

📚More information

If you are curious, the source code for these tests is in [the `test` directory](https://github.com/ArchiDep/minesweeper/tree/main/test).

### ❓ Optional: run the application in development mode[](#optional-run-the-application-in-development-mode)

Before setting up the systemd service to run the application in production mode, configuring nginx and setting up the automated deployment, you can run the application in development mode by hand to make sure it works. The [project’s README](https://github.com/ArchiDep/minesweeper#readme) explains how to do this.

You can run it on port `3001` for this simple test, as that is one of the ports that are open in your server’s firewall. Then visit `http://W.X.Y.Z:3001` to check that the application works (replacing `W.X.Y.Z` with your server’s IP address). Stop it by typing `Ctrl-C` twice once you are done.

💎Tip

The commands to run the application in development mode need the application to be configured. You can provide the configuration as environment variables in front of the command, as you did with Guess It in the [configuration exercise](/2026/course/504-config-through-environment/#run-the-application) or to run the tests earlier in this exercise. For example:

``` lumis
$> MINESWEEPER_DATABASE_URL='ecto://minesweeper:********@localhost:5432/minesweeper' \
   MINESWEEPER_SECRET_KEY_BASE='********' \
   MINESWEEPER_HTTP_PORT=3001 \
   mix ecto.migrate  # or mix phx.server
```

📚More information

The README has you run `mix ecto.migrate` first. It runs the application’s [database migrations](https://en.wikipedia.org/wiki/Schema_migration): scripts that create the tables the application needs in its database, and that change them when a new version needs it. In development mode, you run them yourself. The production release you will build next runs them by itself each time it starts.

This is a simplified architecture of the running processes and communication flow when you are running Minesweeper in development mode:

In this diagram, your browser talks to Minesweeper, running in development mode on your server. Minesweeper talks to the PostgreSQL database server also running on your server. You started Minesweeper by hand in your SSH session, in a shell running on the server. In development mode, it also runs a few helper processes, stacked behind it.

Your terminal is connected to your server over SSH. PostgreSQL is running with Minesweeper’s database, which you migrated, and Minesweeper is compiled in `/srv/minesweeper`.

You run `mix phx.server`. Your shell starts Minesweeper on port 3001, which starts development mode helpers, stacked behind it, that rebuild the frontend when a file changes.

Minesweeper connects to PostgreSQL on port 5432, with the database URL you put in front of the command. It keeps the connection open for the requests to come.

You open a browser on your computer.

You type your server’s public IP address and port 3001 into the browser, which connects to Minesweeper.

The browser sends an HTTP request for the home page over the connection, and waits for the answer.

Minesweeper works, building the home page: an almost empty HTML page that loads the frontend.

The page travels back to the browser, with its stylesheet and the JavaScript compiled from the frontend’s Elm code.

The browser works, displaying the page and starting the JavaScript code, which needs the list of previous games.

The JavaScript code of the page asks Minesweeper’s API for the previous games, without loading a new page, and waits for the answer.

Minesweeper sends a query for the previous games to PostgreSQL, and waits for the answer.

PostgreSQL works, running the query.

The rows of the previous games travel back to Minesweeper.

Minesweeper answers with the previous games, as JSON, which travel back to the browser.

The browser works: the JavaScript code of the page displays the previous games.

Warning

This is **NOT** the final architecture of this exercise. This is a temporary development version that you can launch by hand to make sure that Minesweeper works correctly. At this stage, systemd and nginx do not run it yet.

## ❗ Run the application in production mode[](#run-the-application-in-production-mode)

Follow the instructions in the [project’s README](https://github.com/ArchiDep/minesweeper#readme) to build the application in production mode, and assemble a Mix release.

💎Tip

If you want, you can run the release by hand on port `3001` to check that it works, as you did in development mode, before you have systemd run it.

📚

A **Mix release** is a self-contained directory, in `_build/prod/rel/minesweeper`, which holds the compiled application, all its dependencies, and a copy of the Erlang virtual machine. You could copy that directory to another server with the same operating system and run it there, without installing Erlang or Elixir. The `bin/minesweeper` script in it starts the application.

This is a difference with Guess It. Node.js reads Guess It’s JavaScript code each time the application starts, so the code you deploy is the code that runs. Minesweeper’s code is compiled beforehand: changing a source file changes nothing until you build a new release.

The frontend build compiles the frontend’s Elm code to JavaScript and bundles it in production mode, and `mix phx.digest` then compresses and digests the result. To “digest” a web asset is to include a hash of its contents in the file name [for the purposes of caching](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Caching). You can list the `priv/static/js` directory to see the digested assets. When a file’s content changes, its hash changes, and so does its name. Browsers can therefore keep an asset in their cache indefinitely: a new version always has a new name.

Would you like to know more?

👏 Fabulous!

📚 Always tell me more!

😵‍💫 Stop telling me more...

## ❗ Create a dedicated user[](#create-a-dedicated-user)

Create a system user named `minesweeper` to run the application, and give it read access to `/srv/minesweeper`, as you did for Guess It in the [systemd exercise](/2026/course/506-systemd-deployment/#create-a-dedicated-user): the directory must belong to the `minesweeper` group, with the permissions `750`, and the files inside must stay yours.

Note

As with Guess It, the same name is used for several things that belong to the same application: the `minesweeper` Unix user that runs the application, the `minesweeper` PostgreSQL user it connects to the database as, the `minesweeper` database, the `/srv/minesweeper` and `/etc/minesweeper` directories, and the `minesweeper` service.

## ❗ Put the configuration in a file[](#put-the-configuration-in-a-file)

Create a configuration file under the `/etc` system directory, readable and writable only by `root`, as you did for Guess It in the [systemd exercise](/2026/course/506-systemd-deployment/#put-the-configuration-in-a-file). Put in it the variables described in the [configuration section of the project’s README](https://github.com/ArchiDep/minesweeper#configuration), with the values of your deployment. You may leave out the limits on the number and duration of games, whose default values are fine.

💎Tip

The `MINESWEEPER_URL` variable is the address at which the application is publicly available: the address of your nginx site, with `https://`.

Use the secret key base you generated during the initial setup.

💎Tip

You may use the publicly accessible port 3001 temporarily for testing, but you must use another free port that is not exposed to complete the exercise, since one of the requirements is to expose the application only through nginx. Port 3000 is already used by Guess It.

🔑Solution

Your `/etc/minesweeper/minesweeper.env` file on your server should look something like this, with your database password, your secret key base, a port that is free on your server, and your hostname:

``` lumis
MINESWEEPER_DATABASE_URL=ecto://minesweeper:********@localhost:5432/minesweeper
MINESWEEPER_SECRET_KEY_BASE=********
MINESWEEPER_HTTP_PORT=4400
MINESWEEPER_URL=https://minesweeper.jde.archidepN.ch
```

It must belong to `root`, with the permissions `600`:

``` lumis
$> ls -l /etc/minesweeper/minesweeper.env
-rw------- 1 root root 251 Dec  3 10:12 /etc/minesweeper/minesweeper.env
```

## ❗ Create a systemd service[](#create-a-systemd-service)

Create and enable a systemd unit file like in the [systemd exercise](/2026/course/506-systemd-deployment/). Make the necessary changes to run Minesweeper instead of Guess It.

💎Tip

You will find the command to run the release in [the project’s README](https://github.com/ArchiDep/minesweeper#readme). Remember that systemd requires the absolute path of the program in `ExecStart`.

Once you have enabled and started the service, it should start automatically the next time you restart the server with `sudo reboot`.

🔑Solution

The `/etc/systemd/system/minesweeper.service` file on your server should look something like this:

``` lumis
[Unit]
Description=Minesweeper

# Minesweeper should start after PostgreSQL, since it stores its games in the
# database.
After=postgresql.service

[Service]

# Run the release in production mode.
ExecStart=/srv/minesweeper/_build/prod/rel/minesweeper/bin/minesweeper start

# Run it in the directory of the deployment.
WorkingDirectory=/srv/minesweeper

# Run it as the dedicated user, which cannot modify its code or use sudo.
User=minesweeper

# Read the configuration, including the database password and the secret key
# base, from a file that only root can read.
EnvironmentFile=/etc/minesweeper/minesweeper.env

# Restart it if it crashes.
Restart=on-failure

[Install]

# Automatically start on boot.
WantedBy=multi-user.target
```

## ❗ Serve the application through nginx[](#serve-the-application-through-nginx)

Create an nginx configuration to serve the application at `minesweeper.jde.archidepN.ch`, like in the [reverse proxy exercise](/2026/course/511-nginx-reverse-proxy-deployment/). Its `proxy_pass` directive must forward requests to the port you configured for Minesweeper.

📚More information

Minesweeper serves its own static files (the compiled frontend, its stylesheets and images) from its `priv/static` directory, so a single `location /` that proxies everything to the application is enough, as for Guess It.

🔑Solution

Before you provision a TLS certificate, your `/etc/nginx/sites-available/minesweeper` file on your server should look something like this, with the port you configured for Minesweeper:

``` lumis
server {
  listen 80;
  server_name minesweeper.jde.archidepN.ch;

  # Forward every request to Minesweeper.
  location / {
    proxy_pass http://127.0.0.1:4400;
  }
}
```

It must be enabled with a symbolic link in `/etc/nginx/sites-enabled`:

``` lumis
$> ls -l /etc/nginx/sites-enabled/minesweeper
lrwxrwxrwx 1 root root 38 Dec  3 10:31 /etc/nginx/sites-enabled/minesweeper -> /etc/nginx/sites-available/minesweeper
```

## ❗ Provision a TLS certificate[](#provision-a-tls-certificate)

Obtain a TLS certificate valid for `minesweeper.jde.archidepN.ch`, and configure nginx to use it, like in the [TLS exercise](/2026/course/514-certbot-deployment/).

Your certificate from the TLS exercise is not valid for the new name. Run `sudo certbot --nginx` **once**, and select **all** your sites, including Minesweeper. Certbot tells you that you have an existing certificate with some of these names, and asks whether to expand it: answer `E` to replace it with a certificate valid for all of them.

Let’s Encrypt limits how many certificates the same domain may get per week, and your whole class shares the same domain. Make sure Minesweeper works at `http://minesweeper.jde.archidepN.ch` before you run Certbot, and do not run it again to experiment.

🔑Solution

Once Certbot has modified it, your `/etc/nginx/sites-available/minesweeper` file should look something like this, with the name of your certificate’s directory:

``` lumis
server {
  server_name minesweeper.jde.archidepN.ch;

  # Forward every request to Minesweeper.
  location / {
    proxy_pass http://127.0.0.1:4400;
  }

    listen 443 ssl; # managed by Certbot
    ssl_certificate /etc/letsencrypt/live/brewscale.jde.archidepN.ch/fullchain.pem; # managed by Certbot
    ssl_certificate_key /etc/letsencrypt/live/brewscale.jde.archidepN.ch/privkey.pem; # managed by Certbot
    include /etc/letsencrypt/options-ssl-nginx.conf; # managed by Certbot
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem; # managed by Certbot

}
server {
    if ($host = minesweeper.jde.archidepN.ch) {
        return 301 https://$host$request_uri;
    } # managed by Certbot


  listen 80;
  server_name minesweeper.jde.archidepN.ch;
    return 404; # managed by Certbot


}
```

Your other sites’ files use the same certificate.

## ❗ Set up an automated deployment with a Git hook[](#set-up-an-automated-deployment-with-a-git-hook)

Change your deployment so that the application can be automatically updated via a Git hook, like in the [automated deployment exercise](/2026/course/602-git-automated-deployment/): configure the repository in `/srv/minesweeper` to accept pushes, and write a `post-receive` hook.

Compared to Guess It, the hook must perform additional steps for the automated deployment to work correctly:

- The hook must add Erlang and Elixir to the `PATH` before it runs `mix`, with the same lines you added to your `~/.bashrc`, since it does not read that file:

  ``` lumis
  export PATH=$HOME/.elixir-install/installs/otp/29.1.3/bin:$PATH
  export PATH=$HOME/.elixir-install/installs/elixir/1.20.5-otp-29/bin:$PATH
  ```

- Both backend and frontend dependencies must be updated, in case there are new or upgraded ones.

- The frontend must be rebuilt, in case its source files have changed.

- A new Mix release must be assembled, in case the backend’s source files have changed.

- The systemd service must be restarted, so that the new release runs.

The [project’s README](https://github.com/ArchiDep/minesweeper#updating) explains how to do all of this except restarting the systemd service, which you can do with `sudo systemctl restart minesweeper`, as for Guess It.

🔑Solution

The repository in `/srv/minesweeper` must accept pushes to its checked-out branch:

``` lumis
$> git -C /srv/minesweeper config receive.denyCurrentBranch
updateInstead
```

Your `/srv/minesweeper/.git/hooks/post-receive` file on your server should look something like this:

``` lumis
#!/usr/bin/env bash
set -e

# Git runs this hook in the .git directory: go to the deployment first.
cd /srv/minesweeper

# The hook does not read ~/.bashrc: add Erlang and Elixir to the PATH.
export PATH=$HOME/.elixir-install/installs/otp/29.1.3/bin:$PATH
export PATH=$HOME/.elixir-install/installs/elixir/1.20.5-otp-29/bin:$PATH

echo Updating dependencies...
mix do deps.get + frontend.update

echo Building the frontend and the release...
MIX_ENV=prod mix do frontend.build + phx.digest + release --overwrite

echo Restarting Minesweeper...
sudo systemctl restart minesweeper

echo Deployment successful
```

It must be executable, and belong to you:

``` lumis
$> ls -l /srv/minesweeper/.git/hooks/post-receive
-rwxr-xr-x 1 jde jde 607 Dec  3 11:05 /srv/minesweeper/.git/hooks/post-receive
```

### ❗ Test the automated deployment[](#test-the-automated-deployment)

🛠️

Do this part of the exercise on your computer, not on your server.

Clone your fork of the repository on your computer, add a remote pointing to your server, then commit and push a change to test the automated deployment.

Here’s some visible changes you could easily make:

- Change the title in the page’s header, in the [`lib/minesweeper_web/layout/app.html.eex`](https://github.com/ArchiDep/minesweeper/blob/ecc0782751f4a011dc6d24780ea27046b4794d1c/lib/minesweeper_web/layout/app.html.eex#L12) file.
- Change the names of the difficulty levels, such as “Beginner”, in the frontend’s [`assets/elm/Main.elm`](https://github.com/ArchiDep/minesweeper/blob/ecc0782751f4a011dc6d24780ea27046b4794d1c/assets/elm/Main.elm#L696-L699) file.

## ❗ Delivery instructions[](#delivery-instructions)

Send an email to Simon Oulevay with the URL to your deployed application (e.g. `https://minesweeper.jde.archidepN.ch`), no later than Wednesday, December 9th 2026 at 23:59.

## 🏁 What have I done?[](#what-have-i-done)

You have deployed a new application to your server from scratch, in a language you had never deployed before, using the knowledge you acquired during the previous deployment exercises.

Most of the deployment did not depend on the language. systemd runs a release of Minesweeper as it ran Guess It’s `node` process, as a user of its own with its configuration from a file in `/etc`. nginx forwards requests to it as it did to Guess It, and does not know what language answers them. Certbot and Git did the same work for both applications.

What changed is how the application gets from its source code to a running process. Guess It’s code runs as it is. Minesweeper’s must be built first, as [Brewscale’s](/2026/course/512-brewscale-deployment/#build-the-application) was: Mix compiles its Elixir code into bytecode for the Erlang virtual machine, as Maven compiled Brewscale’s Java code into bytecode for the JVM, and the build also bundles its frontend. The release is what Brewscale did not have: Brewscale’s jar needed Java installed on the server to run, while Minesweeper’s release brings its own copy of the Erlang virtual machine. The tools to build it, Erlang and Elixir, are only needed where it is built.

Your hook now does that build on every push. Like any deployment step done by a program rather than by you, it runs without your shell’s configuration, so everything it needs must be written in the hook itself.

### 🏛️ Architecture[](#architecture)

This is a simplified architecture of the main running processes and communication flow at the end of this exercise:

In this diagram, a browser reaches Minesweeper over HTTPS, at `https://minesweeper.jde.archidep2.ch`. nginx listens on port 443 and forwards each request to Minesweeper, on port 4000 of the loopback address, over plain HTTP. systemd, the init process, started all three when the server booted.

systemd started PostgreSQL, Minesweeper and nginx at boot. Minesweeper connected to PostgreSQL, and listens on port 4000. nginx listens on port 443, and on port 80 to redirect to HTTPS.

Someone opens a browser on their computer.

They type Minesweeper’s address into the browser, starting with `https://`. The browser looks up `minesweeper.jde.archidep2.ch` in the DNS, which answers with your server’s public IP address.

The browser connects to port 443, the default port of HTTPS, where nginx listens. The connection is encrypted with the certificate nginx holds.

The browser sends an HTTP request for the home page over the connection, and waits for the answer.

nginx works: it decrypts the request, and picks the configuration whose `server_name` is the name in the `Host` header. That configuration says to proxy the request to `http://127.0.0.1:4000`.

nginx connects to Minesweeper on port 4000, at `127.0.0.1`, the server’s own loopback address.

nginx sends the request on to Minesweeper, in plain HTTP, and waits for the answer.

Minesweeper works: the Erlang virtual machine runs its compiled Elixir code, which builds the home page, an almost empty HTML page that loads the frontend.

The page travels back to nginx, in plain HTTP, over the connection nginx opened, with its stylesheet and the JavaScript compiled from the frontend’s Elm code.

nginx encrypts the page and sends it on to the browser, over the browser’s connection.

The browser works, displaying the page and starting the JavaScript code, which needs the list of previous games.

The JavaScript code of the page asks Minesweeper’s API for the previous games, without loading a new page, and waits for the answer.

nginx forwards the request to Minesweeper, as it did for the page, and waits for the answer.

Minesweeper sends a query for the previous games to PostgreSQL, over the connection it opened when it started, and waits for the answer.

PostgreSQL works, running the query.

The rows of the previous games travel back to Minesweeper.

Minesweeper answers with the previous games, as JSON, which travel back to nginx.

nginx encrypts the answer and sends it on to the browser.

The browser works: the JavaScript code of the page displays the previous games.

## 💥 Troubleshooting[](#troubleshooting)

Here’s a few tips about some problems you may encounter during this exercise. Note that some of these errors can happen in various situations:

- When running a command manually from your terminal.
- When systemd tries to start your service.
- When your `post-receive` Git hook executes.

### 💥 `elixir: command not found` or `mix: command not found`[](#elixir-command-not-found-or-mix-command-not-found)

Your shell cannot find Erlang and Elixir, which are installed in your home directory:

- If you see this in your terminal, check that you have added the two `export` lines to the end of your `~/.bashrc` file, with `tail ~/.bashrc`, and that you have connected to your server again since.
- If you see this in the output of your Git hook, with `remote:` in front of it, your hook must set the `PATH` variable itself: see [Set up an automated deployment with a Git hook](#set-up-an-automated-deployment-with-a-git-hook).

### 💥 `Shall I install Hex?`[](#shall-i-install-hex)

Mix needs [Hex](https://hex.pm), the package manager of Elixir, to download the dependencies, and asks whether to install it the first time you run `mix deps.get`. Answer `Y`. Mix installs it in your home directory, once for all your projects.

If your Git hook asks this question, it cannot answer it, and fails. Run `mix local.hex --force` on your server, as yourself, then push again.

### 💥 Warnings when compiling (xref, unused require)[](#warnings-when-compiling-xref-unused-require)

When Mix compiles the application’s dependencies, it may print warnings like these:

``` lumis
warning: "xref: [exclude: ...]" in your mix.exs file is deprecated, instead use: "elixirc_options: [no_warn_undefined: ...]"
```

``` lumis
    warning: unused require EEx
    │
  5 │   require EEx
    │   ~
    │
    └─ lib/excoveralls/html/view.ex:5:3
```

You can ignore them. They are about the source code of some of the libraries in the `deps` directory, not about Minesweeper or your deployment, and the compilation still succeeds. The “your mix.exs file” of the first warning is the `mix.exs` file of one of these libraries, not Minesweeper’s.

### 💥 `inotify-tools` is needed to run `file_system`[](#inotify-tools-is-needed-to-run-file_system)

When you run the application in development mode, it may log these lines:

``` lumis
[error] `inotify-tools` is needed to run `file_system` for your system, ...
[warning] Not able to start file_system worker, reason: {:error, :fs_inotify_bootstrap_error}
[warning] Could not start Phoenix live-reload because we cannot listen to the file system.
```

You can ignore them, despite the `[error]`: the application still runs. Live reload refreshes your browser when you change a source file, which is only useful when you develop the application. You do not need to install `inotify-tools`, and the production release does not use live reload.

### 💥 Daemons using outdated libraries[](#daemons-using-outdated-libraries)

APT may open a purple full-screen dialog to prompt you to restart some services. See the [same problem in the SFTP exercise](/2026/course/410-sftp-deployment/#daemons-using-outdated-libraries).

### 💥 `password authentication failed for user "minesweeper"`[](#password-authentication-failed-for-user-minesweeper)

If you see errors that look like this:

``` lumis
10:13:52.200 [info] Limits: at most 100 ongoing games, games expire after 3600 seconds, 20 completed games kept
10:13:52.234 [error] Postgrex.Protocol (#PID<0.1548.0> ("db_conn_5")) failed to connect: ** (Postgrex.Error) FATAL 28P01 (invalid_password) password authentication failed for user "minesweeper"
10:13:52.235 [error] Postgrex.Protocol (#PID<0.1550.0> ("db_conn_7")) failed to connect: ** (Postgrex.Error) FATAL 28P01 (invalid_password) password authentication failed for user "minesweeper"
...
10:13:58.200 [error] Could not create schema migrations table. This error usually happens due to the following:

...

The full error report is shown below.

{exit,terminating,[{application_controller,call,2,[{file,"application_controller.erl"},{line,521}]},10:13:58.201 [notice] Application minesweeper exited: Minesweeper.Application.start(:normal, []) returned an error: shutdown: failed to start child: Ecto.Migrator
    ** (EXIT) an exception was raised:
        ** (DBConnection.ConnectionError) [Elixir.Minesweeper.Repo] connection not available and request was dropped from queue after 5999ms. This means requests are coming in and your connection pool cannot serve them fast enough. You can address this by:

  1. Ensuring your database is available and that you can connect to it
  2. Tracking down slow queries and making sure they are running fast enough
  3. Increasing the pool_size (although this increases resource consumption)
  4. Allowing requests to wait longer by increasing :queue_target and :queue_interval
```

The application or its automated tests cannot connect to the database:

- Did you properly create the `minesweeper` PostgreSQL user and database?
- Is the database connection URL correct, with the right password? Check the `MINESWEEPER_DATABASE_URL` variable, in your configuration file or in front of the command you are running.
- If you are running the automated tests, does the URL point to the `minesweeper-test` database?

### 💥 `Secret key base is not set`[](#secret-key-base-is-not-set)

Minesweeper checks its whole configuration before running any `mix` command that needs it, such as `mix ecto.migrate`, `mix phx.server` and the automated tests. Put the `MINESWEEPER_SECRET_KEY_BASE` variable in front of the command, as well as the database connection URL, like in [Optional: run the automated tests](#optional-run-the-automated-tests).

### 💥 `eaddrinuse`: port 3000 is already in use[](#eaddrinuse-port-3000-is-already-in-use)

The application does not start, and its logs say `eaddrinuse` (**e**rror, **addr**ess **in use**):

``` lumis
10:08:00.160 [info] Limits: at most 100 ongoing games, games expire after 3600 seconds, 20 completed games kept
10:08:00.209 [info] Migrations already up
10:08:00.210 [error] Running MinesweeperWeb.Endpoint with Bandit 1.15.0 at http failed, port 3000 already in use
{exit,terminating,[{application_controller,call,2,[{file,"application_controller.erl"},{line,521}]},{application,enqueue_or_start,6,[{file,"application.erl"},{line,376}]},{application,ensure_all_started,3,[{file,"application.erl"},{line,355}]},{elixir,start_cli,0,[{file,"src/elixir.erl"},{line,182}]},{init,start_it,1,[]},{init,start_em,1,[]},{init,do_boot,3,[]}]}
10:08:00.255 [notice] Application minesweeper exited: Minesweeper.Application.start(:normal, []) returned an error: shutdown: failed to start child: MinesweeperWeb.Endpoint
    ** (EXIT) shutdown: failed to start child: {MinesweeperWeb.Endpoint, :http}
        ** (EXIT) shutdown: failed to start child: :listener
            ** (EXIT) :eaddrinuse
Kernel pid terminated (application_controller) ("{application_start_failure,minesweeper,{{shutdown,{failed_to_start_child,'Elixir.MinesweeperWeb.Endpoint',{shutdown,{failed_to_start_child,{'Elixir.MinesweeperWeb.Endpoint',http},{shutdown,{failed_to_start_child,listener,eaddrinuse}}}}}},{'Elixir.Minesweeper.Application',start,[normal,[]]}}}")
```

This means that another process is already listening on port 3000. Only one process at a time can listen on a given port, so Minesweeper cannot listen on it too.

Why does Minesweeper try to use port 3000? Look at the default value of `MINESWEEPER_HTTP_PORT` in the [configuration section of the README](https://github.com/ArchiDep/minesweeper#configuration). Have you deployed another application earlier in the course that may already be listening on that port?

If you did choose another port, check that the configuration actually reaches the application: in front of the command you are running, or in the configuration file your systemd service reads.

### 💥 `eaddrinuse`: port 3001 is already in use[](#eaddrinuse-port-3001-is-already-in-use)

The application does not start, and its logs say `eaddrinuse` (**e**rror, **addr**ess **in use**): another process already listens on its port. Find which one with `sudo ss -tlpn`, as in the [SFTP exercise](/2026/course/410-sftp-deployment/#optional-see-who-listens-where).

If it is the backend of Revprod, listening on port 3001, you have not done the last step of the [Revprod exercise](/2026/course/515-revprod-deployment/#hide-the-backends-port), which moves it to another port. Do that step, or stop the backend and keep it from starting again when the server boots:

``` lumis
$> sudo systemctl disable --now revprod-backend
```

### 💥 My systemd service does not start[](#my-systemd-service-does-not-start)

Look at the last lines of its logs, with `sudo systemctl status minesweeper`. The [troubleshooting section of the systemd exercise](/2026/course/506-systemd-deployment/#troubleshooting) explains the most common errors, such as `status=200/CHDIR`, `status=203/EXEC` or `status=217/USER`.

You can display the full logs of your service with the following command:

``` lumis
$> sudo journalctl -u minesweeper
```

💎Tip

You can scroll in `journalctl` logs using the up/down arrow keys, jump directly to the bottom with `Shift-G` (uppercase G), or back to the top with `g` (lowercase g). Exit with `q`.

### 💥 My push is rejected, or my hook does not run[](#my-push-is-rejected-or-my-hook-does-not-run)

The [troubleshooting section of the automated deployment exercise](/2026/course/602-git-automated-deployment/#troubleshooting) explains the most common errors, such as `branch is currently checked out` or `Working directory has unstaged changes`.

### 💥 `[emerg] could not build server_names_hash, you should increase server_names_hash_bucket_size`[](#emerg-could-not-build-server_names_hash-you-should-increase-server_names_hash_bucket_size)

Your domain name is too long for nginx’s default settings. Fix it as in the [same problem in the static site exercise](/2026/course/510-nginx-static-deployment/#emerg-could-not-build-server_names_hash-you-should-increase-server_names_hash_bucket_size).

### 💥 502 Bad Gateway[](#502-bad-gateway)

If you get a 502 Bad Gateway error in your browser, you have reached nginx, but nginx could not reach the address in the `proxy_pass` directive of your site’s configuration:

- Is your application running? Check with `sudo systemctl status minesweeper`.
- Does your `proxy_pass` directive use the port in your configuration file?

### 💥 I forgot to fork the Minesweeper repository and I have already cloned it[](#i-forgot-to-fork-the-minesweeper-repository-and-i-have-already-cloned-it)

You may have cloned the exercise’s repository directly:

``` lumis
$> git remote -v
origin  https://github.com/ArchiDep/minesweeper.git (fetch)
origin  https://github.com/ArchiDep/minesweeper.git (push)
```

Then you won’t have push access because this repository does not belong to you. [Fork](https://docs.github.com/en/get-started/quickstart/fork-a-repo) the repository, then change your clone’s remote URL by running this command in your clone’s directory on the server (replacing `MyGitHubUser` with your GitHub username):

``` lumis
$> git remote set-url origin https://github.com/MyGitHubUser/minesweeper.git
```

### 💥 I don’t remember the password I used for the `minesweeper` PostgreSQL user[](#i-dont-remember-the-password-i-used-for-the-minesweeper-postgresql-user)

You can change it with the following command:

``` lumis
$> sudo -u postgres psql -c '\password minesweeper'
```

### 💥 I made the `minesweeper` PostgreSQL user a superuser[](#i-made-the-minesweeper-postgresql-user-a-superuser)

You answered `y` when `createuser` asked `Shall the new role be a superuser?`. A superuser can do anything on your PostgreSQL server, including reading and deleting the databases of your other applications, such as Guess It’s. Minesweeper does not need this. Delete the user and create it again.

Delete the user with the `dropuser` command, which comes with PostgreSQL like `createuser`:

``` lumis
$> sudo -u postgres dropuser minesweeper
```

If this fails with `role "minesweeper" cannot be dropped because some objects depend on it`, you have already created the `minesweeper` database, and maybe the `minesweeper-test` database. They belong to the user, so you must delete them before the user. Any games stored in them are lost:

``` lumis
$> sudo -u postgres dropdb minesweeper
$> sudo -u postgres dropdb minesweeper-test
$> sudo -u postgres dropuser minesweeper
```

Run the second command only if you created the `minesweeper-test` database.

Then run the `createuser` command of the [initial setup](#perform-the-initial-setup) again, and answer `n` to all questions this time. If you deleted the databases, create them again with `createdb`, as in the README. Use the same password as before, or update the database connection URL wherever you have used it.

### 💥 PostgreSQL debugging[](#postgresql-debugging)

You can list available databases with the following command:

``` lumis
$> sudo -u postgres psql -l
```

You can connect to a database with the following command:

``` lumis
$> sudo -u postgres psql minesweeper
minesweeper=#
```

Note that the prompt has changed, because you are now connected to the interactive PostgreSQL console. You can obtain help by typing the `\?` command (`q` to exit the help page), or type SQL queries. For example, `\d` lists the tables in the current database, and `select count(*) from games;` counts the games that have been played.

Run the `exit` command when you are done to exit the PostgreSQL console.

### 💥 Updating your fork of the repository[](#updating-your-fork-of-the-repository)

If changes (e.g. bugfixes) are made to the original repository after you have started the exercise, these changes will not automatically be included into your fork of the repository. You can follow this procedure to update it.

🛠️

Do this on your computer, not on your server.

``` lumis
# Move into your clone of your fork of the repository.
cd /path/to/minesweeper

# Add a remote to the original repository.
git remote add upstream https://github.com/ArchiDep/minesweeper.git

# Fetch the latest changes from all remotes.
git fetch --all

# Merge the latest changes from the original repository into your branch.
git merge upstream/main

# Push the new version to your fork on GitHub.
git push origin main
```

If you have already set up the automated deployment, push to your `archidep` remote as well. Otherwise, pull the latest changes in `/srv/minesweeper` on your server, with `git pull`.

### 💥 `too many certificates already issued`[](#too-many-certificates-already-issued)

Certbot says that there were too many requests: you have run into a [rate limit of the Let’s Encrypt service](https://letsencrypt.org/docs/rate-limits/), which limits how many certificates may be issued per domain per week. Notify the teacher immediately if you run into this issue, and do not run Certbot again.

[Back to top](#top)
