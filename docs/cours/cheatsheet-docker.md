# Docker

Useful commands and tips for working with Docker.

On this page Table of contents

- [Common Docker commands](#common-docker-commands)
- [Common Dockerfile instructions](#common-dockerfile-instructions)
- [Dockerfile tips](#dockerfile-tips)
  - [Using smaller base images](#using-smaller-base-images)
  - [Labeling images](#labeling-images)
  - [Environment variables](#environment-variables)
    - [Non-root users](#non-root-users)
  - [Speeding up builds](#speeding-up-builds)
  - [Documenting exposed ports](#documenting-exposed-ports)

## Common Docker commands[](#common-docker-commands)

| Command                                                                                          | Purpose                                                        |
|:-------------------------------------------------------------------------------------------------|:---------------------------------------------------------------|
| [`docker run <image>`](https://docs.docker.com/engine/reference/commandline/run/)                | Create and start a container from an image.                    |
| [`docker ps [-a] [-s]`](https://docs.docker.com/engine/reference/commandline/ps/)                | Lists running containers.                                      |
| [`docker stop <container>`](https://docs.docker.com/engine/reference/commandline/stop/)          | Gracefully stops a running container.                          |
| [`docker start <container>`](https://docs.docker.com/engine/reference/commandline/start/)        | Restarts a stopped container.                                  |
| [`docker rm <container>`](https://docs.docker.com/engine/reference/commandline/rm/)              | Removes a container.                                           |
| [`docker exec -it <container> bash`](https://docs.docker.com/engine/reference/commandline/exec/) | Provides shell access to a running container.                  |
| [`docker logs <container>`](https://docs.docker.com/engine/reference/commandline/logs/)          | Displays a container’s logs.                                   |
| [`docker stats`](https://docs.docker.com/engine/reference/commandline/stats/)                    | Shows a live stream of container(s) resource usage statistics. |

To see a full list of Docker commands and their options, see the [Dockerfile CLI reference](https://docs.docker.com/reference/cli/docker/).

## Common Dockerfile instructions[](#common-dockerfile-instructions)

| Instruction                                                                        | Purpose                                                          |
|:-----------------------------------------------------------------------------------|:-----------------------------------------------------------------|
| [`FROM image_name`](https://docs.docker.com/reference/dockerfile/#from)            | Specifies the base image to use for the new image.               |
| [`WORKDIR /some/path`](https://docs.docker.com/reference/dockerfile/#workdir)      | Sets the working directory for the instructions that follow.     |
| [`COPY <src> <dest>`](https://docs.docker.com/reference/dockerfile/#copy)          | Copies files or directories from the build context to the image. |
| [`RUN <command>`](https://docs.docker.com/reference/dockerfile/#run)               | Executes commands in the shell during image builds.              |
| [`EXPOSE <port>`](https://docs.docker.com/reference/dockerfile/#expose)            | Port(s) Docker will be listening on at runtime.                  |
| [`ENV KEY=VALUE`](https://docs.docker.com/reference/dockerfile/#env)               | Sets environment variables.                                      |
| [`USER user`](https://docs.docker.com/reference/dockerfile/#user)                  | Set user and group ID.                                           |
| [`CMD <command>`](https://docs.docker.com/reference/dockerfile/#cmd)               | The default command to execute when the container starts.        |
| [`ENTRYPOINT <command>`](https://docs.docker.com/reference/dockerfile/#entrypoint) | Similar as `CMD`, but cannot be overriden.                       |

To see a full list of Dockerfile instructions, see the [Dockerfile reference](https://docs.docker.com/reference/dockerfile/).

## Dockerfile tips[](#dockerfile-tips)

The following tips suggest various best practices for writing Dockerfiles.

### Using smaller base images[](#using-smaller-base-images)

Many popular Docker images these days have an Alpine variant. This means that the image is based on the [official `alpine` image](https://hub.docker.com/_/alpine/) on Docker hub, based on the [Alpine Linux](https://alpinelinux.org) distribution. Alpine Linux is much smaller than most distribution base images (~5MB), and thus leads to much slimmer images in general.

``` lumis
FROM node:24-alpine
```

Here we use the `node:24-alpine` tag instead of simply `node:24`.

These variants are highly recommended when final image size being as small as possible is desired.

The main caveat to note is that Alpine Linux uses [musl libc](http://www.musl-libc.org) instead of [glibc and friends](http://www.etalabs.net/compare_libcs.html), so certain software might run into compilation issues depending on the depth of their libc requirements. However, most software doesn’t have an issue with this, so this variant is usually a very safe choice. See this [Hacker News comment thread](https://news.ycombinator.com/item?id=10782897) for more discussion of the issues that might arise and some pro/con comparisons of using Alpine-based images.

To minimize image size, it’s uncommon for additional related tools (such as Git or Bash) to be included in Alpine-based images. Using this image as a base, add the things you need in your own Dockerfile (see the [alpine image description](https://hub.docker.com/_/alpine/) for examples of how to install packages if you are unfamiliar).

### Labeling images[](#labeling-images)

Labels are metadata attached to images and containers. They can be used to influence the behavior of some commands, such as `docker ps`. You can add labels from a Dockerfile with the `LABEL` instruction.

A popular convention is to add a `org.opencontainers.image.authors` label to provide an author (and potential maintenance contact e-mail):

``` lumis
LABEL org.opencontainers.image.authors="john.doe@example.com"
```

You may see the labels of an image or container with `docker inspect`.

You may also filter containers by label. For example, to see all running containers that have the `foo` label set to the value `bar`, you can use the following command:

``` lumis
docker ps -f label=foo=bar
```

### Environment variables[](#environment-variables)

The `ENV` instruction allows you to set environment variables. Many applications change their behavior in response to some variables. For example, a Node.js application might run in production mode if the `$NODE_ENV` variable is set to `production`. Additionally, it might listen on the port specified by the `$PORT` variable.

Here’s how you could set both variables:

``` lumis
ENV NODE_ENV=production \
    PORT=3000
```

#### Non-root users[](#non-root-users)

All commands run by a Dockerfile (`RUN` and `CMD` instructions) are **run by the `root` user** of the container by default. This is not a good idea as any security flaw in your application may give root access to the entire container to an attacker.

The security impact of this would be mitigated since the container is isolated from the host machine, but it could still be a **severe security issue** depending on your container’s configuration.

Therefore, it is good practice to create an **unprivileged user** to run your application even in the container. Here we use Alpine Linux’s `addgroup` and `adduser` commands to create a user, and make sure that your application’s directory, e.g. `/app`, where you copy the application is owned by that user:

``` lumis
RUN addgroup -S app && \
    adduser -S -G app app && \
    mkdir -p /app && \
    chown app:app /app
```

(Note that these commands are specific to Alpine Linux. You would use `groupadd` and `useradd` on Ubuntu, for example, which use different options.)

Finally, we use the `USER` instruction to make sure that all further commands run in this Dockerfile (by `RUN` or `CMD` instructions) are executed as the new user instead of the root user:

``` lumis
USER app:app
```

When using the `COPY` command, you can use the `--chown=app:app` flag to copy files and set their ownership in one go.

### Speeding up builds[](#speeding-up-builds)

The following pattern is popular to speed up builds of applications that use a package manager (e.g. npm, RubyGems, Composer).

Installing packages is often one of the slowest command to run for small applications, so we want to take advantage of Docker’s build cache as much as possible to avoid running it every time. Suppose you did this like in the Dockerfile for a Node.js application:

``` lumis
COPY ./ /app/
WORKDIR /app
RUN npm ci
```

Every time you make the slightest change in any of the application’s files, the `COPY` instruction’s cache, and all further commands’ caches will be invalidated, including the cache for the `RUN npm ci` instruction. Therefore, any change will trigger a full installation of all dependencies from scratch.

To improve this behavior, you can split the installation of your application in the container into two parts. The first part is to copy only the package manager’s files (in this case `package.json` and `package-lock.json`) into the application’s directory, and to run an `npm ci` command like before:

``` lumis
COPY package.json package-lock.json /app/
WORKDIR /app
RUN npm ci
```

Now, if a change is made to the `package.json` or `package-lock.json` files, the cache of the `RUN npm ci` instruction will be invalidated like before, and the dependencies will be re-installed, which we want since the change was probably a dependency update. However, changes in any other file of the application will not invalidate the cache for those 3 instructions, so the result of the `RUN npm ci` instruction will remain cached.

The second part of the installation process is to copy the rest of your application into the directory:

``` lumis
COPY ./ /app/
```

Now, if any file in your application changes, the cache of further instructions will be invalidated, but since the `RUN npm ci` instruction comes before, it will remain in the cache and be skipped at build time (unless you modify the `package.json` or `package-lock.json` files).

### Documenting exposed ports[](#documenting-exposed-ports)

The `EXPOSE` instruction informs Docker that the container listens on the specified network ports at runtime.

``` lumis
EXPOSE 3000
```

The `EXPOSE` instruction does not actually publish the port. It functions as a type of documentation between the person who builds the image and the person who runs the container, about which ports are intended to be published. To actually publish the port when running the container, use the `-p` option on `docker run` to publish and map one or more ports, or the `-P` option to publish all exposed ports and map them to high-order ports.

[Back to top](#top)
