# Containerize a web application using Docker

In this exercise, you will apply your knowledge of Docker and Linux administration to containerize a standalone web application (without a database). The application you will be containerizing is [Brewscale](https://github.com/ArchiDep/brewscale), the café from the [horizontal scaling exercise](/2026/course/512-brewscale-deployment/).

On this page Table of contents

- [📜 Legend](#legend)
- [❗ Containerize Brewscale](#containerize-brewscale)
  - [❗ Requirements](#requirements)
  - [❗ Create a `.dockerignore` file](#create-a-dockerignore-file)
  - [❗ Create a Dockerfile](#create-a-dockerfile)
  - [❗ Choose a base image](#choose-a-base-image)
  - [❗ Create a user](#create-a-user)
  - [❗ Create a working directory](#create-a-working-directory)
  - [❗ Copy files to the working directory](#copy-files-to-the-working-directory)
  - [❗ Build the application](#build-the-application)
  - [❗ Switch user](#switch-user)
  - [❗ Launch the application](#launch-the-application)
  - [❗ Build and run the image](#build-and-run-the-image)
  - [❗ Map your container’s ports](#map-your-containers-ports)
  - [❗ Compare with your server](#compare-with-your-server)
  - [🏛️ Local architecture](#local-architecture)
  - [❗ Commit your changes](#commit-your-changes)
- [❗ Run the recipe on your cloud server](#run-the-recipe-on-your-cloud-server)
  - [❗ Install Docker on the server](#install-docker-on-the-server)
  - [❗ Clone your repository on the server](#clone-your-repository-on-the-server)
  - [❗ Build the Docker image on the server](#build-the-docker-image-on-the-server)
  - [❗ Run the containerized Brewscale application on the server](#run-the-containerized-brewscale-application-on-the-server)
  - [❗ Find the container among your processes](#find-the-container-among-your-processes)
  - [❗ Stop the container](#stop-the-container)
  - [🏛️ Server architecture](#server-architecture)
- [🏁 What have I done?](#what-have-i-done)
- [💥 Troubleshooting](#troubleshooting)
  - [💥 `port is already allocated` or `address already in use`](#port-is-already-allocated-or-address-already-in-use)
  - [💥 The container runs, but the browser says that the connection was reset or that the page sent no data](#the-container-runs-but-the-browser-says-that-the-connection-was-reset-or-that-the-page-sent-no-data)
  - [💥 `Unable to access jarfile target/brewscale.jar`](#unable-to-access-jarfile-targetbrewscalejar)
  - [💥 `Permission denied (publickey)` or `Permission to ArchiDep/brewscale.git denied` when pushing](#permission-denied-publickey-or-permission-to-archidepbrewscalegit-denied-when-pushing)

## 📜 Legend

Parts of this exercise are annotated with the following icons:

- ❗ A task you MUST perform to complete the exercise
- ❓ Optional step that you may perform to make sure that everything is working correctly, or to set up additional tools that are not required but can help you, or optional extra exercises to explore the topic further
- 👾 Advanced tips on how to go further (or challenges!)
- 🏁 The end of the exercise
- 🏛️ The architecture of the software you ran or deployed during this exercise
- 💥 Troubleshooting tips: how to fix common problems you might encounter

## ❗ Containerize Brewscale[](#containerize-brewscale)

🛠️

This exercise begins on your local machine (in the WSL on Windows).

When you deployed Brewscale on your server, you installed Java and Maven, cloned the repository, built the application, created a user, and told systemd how to run it. You will now write all of this down in a single file, from which Docker can do it on any machine.

### ❗ Requirements[](#requirements)

You need to have Docker installed on your machine. To do so, install [Docker Desktop](https://www.docker.com/products/docker-desktop/) and use the recommended settings. Make sure it is running.

You will also need your own copy of Brewscale on GitHub, to which you can push your work. [Fork](https://docs.github.com/en/get-started/quickstart/fork-a-repo) the [Brewscale repository](https://github.com/ArchiDep/brewscale), then clone your fork on your machine:

``` lumis
$> cd /path/to/projects
$> git clone git@github.com:MyGitHubUser/brewscale.git brewscale-docker
```

💎Tip

Replace `MyGitHubUser` with your GitHub username. The last argument is the name of the directory to clone into. You may already have a `brewscale` directory, from when you [ran Locust](/2026/course/512-brewscale-deployment/#run-locust-with-docker-desktop): leave it as it is.

Open the project in your favorite text editor.

### ❗ Create a `.dockerignore` file[](#create-a-dockerignore-file)

If you look at the Brewscale repository on your cloud server, you may notice that it contains a directory which was not there when you cloned it:

``` lumis
└── brewscale
    ├── LICENSE.txt
    ├── locustfile.py
    ├── Makefile
    ├── package.json
    ├── package-lock.json
    ├── pom.xml
    ├── README.md
    ├── src
    └── target         <---- Created when running "mvn package"
```

The `target` directory contains the compiled application, which can be produced from the source code. If you look at the [repository’s `.gitignore` file](https://github.com/ArchiDep/brewscale/blob/main/.gitignore), you will see that it is ignored by Git.

Docker has a similar mechanism: the `.dockerignore` file. It lists the files and directories to exclude from the build context, so that they are not copied into the Docker image.

Create a `.dockerignore` file at the root of the project to exclude two directories:

- `target`: Docker will build the application itself, so it does not need what you may have built on your machine.
- `.git`: the history of the repository is not needed to build the application.

The syntax is similar to that of a `.gitignore` file: one name per line.

📚

When building an image, Docker sends the context (i.e. the files and directories located in the build’s root directory) to the Docker daemon. Excluding large or unnecessary files makes the build faster, and the image smaller.

It also makes the image safer, by preventing sensitive files from being included in it by accident, such as a `.env` file containing passwords. Anyone who has the image can read all the files in it.

The `.dockerignore` file is generally a superset of the `.gitignore` file. In other words, it ignores the same files as the `.gitignore` file, as well as other files that are in the repository but are not relevant to a Docker build. In the case of Brewscale, for example, you might also ignore `locustfile.py`, which is only used to load test the application.

Would you like to know more?

😎 Awesome!

📚 Always tell me more!

😵‍💫 Stop telling me more...

### ❗ Create a Dockerfile[](#create-a-dockerfile)

To build a Docker image, you need to create a file named “Dockerfile” at the root of the project, so go ahead and do that.

You will now need to add several instructions to this file to define how the image should be built. In other words, you will write the recipe for your Docker image.

📚More information

Do not hesitate to use the [Dockerfile reference](https://docs.docker.com/engine/reference/builder/) for more information about each instruction.

### ❗ Choose a base image[](#choose-a-base-image)

The first step when building an image is to choose a **base image**. A base image in a Dockerfile serves as the foundational layer upon which all other layers of a Docker container are built. It typically includes the operating system and essential system libraries, providing the basic environment and tools necessary for running applications and services within the container.

Brewscale’s [requirements](https://github.com/ArchiDep/brewscale#requirements) are [Java](https://openjdk.org) 25 and [Maven](https://maven.apache.org) 3.9 or more recent.

Explore the [Docker Hub](https://hub.docker.com/search?q=&image_filter=official) to find a base image fulfilling these requirements: one of the images of Maven comes with Java. We recommend only using **official Docker images**.

An image is available in many versions, its **tags**. Choose one whose name indicates both Maven 3.9 and version 25 of `eclipse-temurin`, which is a distribution of Java. Do not choose a tag that ends with `alpine`: the commands of this exercise are for Ubuntu, which the other `eclipse-temurin` tags are based on.

Given this information, insert the `FROM` instruction followed by the base image you chose at the top of your Dockerfile.

💎Tip

Using a base image in Docker without specifying a tag, like `awesome` (or `awesome:latest` which is equivalent), can lead to unpredictable behaviors, as it always pulls the latest version, which may introduce breaking changes or incompatibilities.

In contrast, specifying a tag like `awesome:4.2` ensures consistency and reliability: you always build your image from the same version (4.2 in this example).

### ❗ Create a user[](#create-a-user)

Friends don’t let friends run containers as root.

By default, Docker containers run with root privileges (UID 0), including the application that runs inside them. This is considered a significant security risk because it grants full administrative privileges inside the container.

📚

If an attacker gains access to the container, they could exploit these elevated privileges to perform malicious activities, such as accessing sensitive data, installing unauthorized software, or attacking other parts of the system. This is particularly dangerous because the effects can potentially extend beyond the container, especially if the container runtime is not properly isolated or if there are vulnerabilities in the host system. To mitigate this risk, it’s best practice to run containers with a non-root user, thereby limiting the potential impact of a security breach.

Would you like to know more?

😎 Terrific!

📚 Always tell me more!

😵‍💫 Stop telling me more...

The next step in your Dockerfile will be to create a new user without administrative privileges. Use the same command as when you [deployed Brewscale on your server](/2026/course/512-brewscale-deployment/#create-a-dedicated-user), but without `sudo`, since the commands of a Dockerfile already run as `root`:

``` lumis
$> useradd --system --shell /usr/sbin/nologin brewscale
```

Given this information, insert the necessary `RUN` instruction into your Dockerfile.

### ❗ Create a working directory[](#create-a-working-directory)

It’s a good idea to define a dedicated workspace within the container for our app. It avoids the need for repetitive `cd` (**c**hange **d**irectory) commands and reduces the risk of file misplacement or path errors, ensuring that all operations are performed in the intended directory, thus making the Dockerfile more organized and error-resistant.

You can create this workspace by adding the following line to your Dockerfile:

``` lumis
WORKDIR /brewscale
```

The `WORKDIR` instruction in a Dockerfile is used to set the working directory for any subsequent `RUN`, `CMD`, `ENTRYPOINT`, `COPY`, and `ADD` instructions in the Dockerfile.

### ❗ Copy files to the working directory[](#copy-files-to-the-working-directory)

At this point, you have a base image, a new user and a working directory. However, none of the application’s files are actually anywhere in the image. Let’s do that now by using the `COPY` instruction.

The `COPY` instruction follows the syntax `COPY <source> <destination>`. Here, `<source>` refers to the file(s) or directory(s) you want to copy from the Docker build context (the directory containing the Dockerfile and other resources), and `<destination>` is the path within the container where these files should be placed.

To copy everything in the project’s folder (excluding the patterns specified in the `.dockerignore` file) to the working directory, add the following line to your Dockerfile:

``` lumis
COPY ./ ./
```

💎Tip

The first `./` in the command refers to the current directory on the host machine (the build context). This will be the directory where your Dockerfile is located. The second `./` refers to the current directory inside the container, which will be the working directory set by the `WORKDIR` instruction by default.

The copied files belong to `root`. The `brewscale` user can read them, but not modify them, like on your server.

### ❗ Build the application[](#build-the-application)

Brewscale must be compiled before it can run. Add the necessary `RUN` instruction to your Dockerfile to build it, with the command [documented in the README](https://github.com/ArchiDep/brewscale#initial-setup). You do not need the `git clone` and `cd` commands: Docker has copied the files, and the build is already in the working directory.

### ❗ Switch user[](#switch-user)

Up to this point in our Docker environment, we have created a user named `brewscale`, yet all operations have been executed with root privileges. While using the `root` user is fine to install and build the application, it’s essential to shift to the `brewscale` user to run it, in order to reduce privileges and thus enhance security.

To make this transition, add a `USER` instruction to your Dockerfile.

This instruction changes the user context, meaning that all subsequent `RUN`, `CMD`, `ENTRYPOINT`, and `COPY` instructions in the Dockerfile will be executed under the user you specify rather than `root`.

### ❗ Launch the application[](#launch-the-application)

The last step in your Dockerfile will be to determine the command executed when running the container. This is done using the `CMD` instruction, which there can only be one of.

In this exercise, you are launching the Brewscale application. The command to run it is [documented in the README](https://github.com/ArchiDep/brewscale#run-the-application).

Add the necessary `CMD` instruction to your Dockerfile.

Warning

Don’t confuse `RUN` with `CMD`:

- `RUN` runs a command during the Docker build process and commits the result into a new layer of the final image.
- `CMD` doesn’t execute anything at build time, but specifies the intended command for the image. This command will be executed when a container is started from the image.

💎Tip

The `CMD` instruction can be specified in [two formats](https://docs.docker.com/reference/dockerfile/#shell-and-exec-form):

- The **exec form**: `CMD ["command", "param1", "param2"]` (preferred)
- The **shell form**: `CMD command param1 param2`

### ❗ Build and run the image[](#build-and-run-the-image)

Your Dockerfile should now be ready to be built. To do so, navigate to your project directory in the command line and start the building process:

``` lumis
$> cd /path/to/projects/brewscale-docker
$> docker build -t brewscale .
```

This takes a while the first time: Docker downloads the base image, then Maven downloads the libraries Brewscale uses, compiles the code and runs the tests.

Let’s break down the second command:

1.  `docker build`: This is the Docker subcommand used to build an image from a Dockerfile and a “context”. The build context is typically a set of files at a specified location, which are required for building the image.
2.  `-t brewscale`: The `-t` (or `--tag`) flag stands for “**t**ag”. It allows you to assign a name to the image you’re creating. In this case, the name (or tag) you’re giving to your new Docker image is `brewscale`. Naming images is crucial for identification and later use, especially when you want to run or push the image to a registry.
3.  `.`: The dot at the end of the command represents the current directory, indicating that Docker should look for the Dockerfile in the current directory. This current directory also becomes the build context sent to the Docker daemon. It means Docker includes the files and folders in this directory (except those specified in `.dockerignore`, if present) to build the image.

If the build succeeds, you should see it in your list of available images by running:

``` lumis
$> docker images
IMAGE              ID             DISK USAGE   CONTENT SIZE
brewscale:latest   531d1982f618        902MB          259MB
```

You can now run the image by running:

``` lumis
$> docker run brewscale
mkdir: cannot create directory ‘/root’: Permission denied
Can not write to /root/.m2/copy_reference_file.log. Wrong volume permissions? Carrying on ...
The barista listening on 0.0.0.0:3000, brewing in 1s
```

📚More information

The first two lines are not a problem. When a container starts, a script of the Maven image tries to prepare Maven’s files in the home directory of `root`. Your container runs as the `brewscale` user, which is not allowed to write there: that is precisely why you created it. Brewscale no longer needs Maven once it is built.

Beautiful! It looks like the Brewscale application is up and running in our container. Let’s try to visit the café by opening [http://localhost:3000](http://localhost:3000) in our browser.

Sadly… 😭

![Connection refused](./images/connection-refused-cca6624e4b3c4c0d3b2a91ef0306ade7.png)

Pause and think about what could possibly be wrong. 🤔

Stop the container with `Ctrl-C`.

### ❗ Map your container’s ports[](#map-your-containers-ports)

When you run a Docker container, it operates in its own isolated network environment. This means that services running inside the container, such as the Brewscale application, aren’t automatically accessible outside of it. To make your application accessible from your host machine (or outside the container’s network), you need to map the container’s ports to your host machine’s ports. This is where the `-p` or `--publish` flag in the `docker run` command becomes essential.

The Brewscale application inside your container is set to listen on port 3000. However, this port is only exposed within the container’s private network. To access your application from a web browser on your host machine, you must map the container’s port 3000 to a port on your host machine. For example, if you want to access the application via port 8080 on your local machine, you would start the container with the following command:

``` lumis
$> docker run -p 8080:3000 brewscale
```

Here, `-p 8080:3000` instructs Docker to forward traffic coming into port 8080 of your host machine to port 3000 in the container. As a result, when you navigate to [http://localhost:8080](http://localhost:8080) in your browser, Docker routes these requests to port 3000 in the container, where Brewscale is listening.

![Brewscale in a container](./images/dockerized-brewscale-020ac46539504c8bec3ff2124a996f48.png)

**Success!** 🎉 Order a coffee to celebrate.

This port mapping is crucial for web development and testing with Docker, as it bridges the gap between the isolated container environment and your accessible host network, allowing you to interact with your web application as if it were running natively on your local machine. Remember, port numbers on both sides of the colon can be changed based on your needs and the availability of ports on your system.

📚

For clarity and best practice, it’s advisable to specify in your Dockerfile which ports the container is expected to use, by incorporating the `EXPOSE` instruction. While this instruction doesn’t actually open or map any ports, it serves as an important form of documentation. It informs anyone using the image about the ports that the application within the container is set to listen on. This helps users understand how to interact with the containerized application and can guide them in setting up proper port mappings when they run the container.

Would you like to know more?

😎 Cool!

📚 Always tell me more!

😵‍💫 Stop telling me more...

🔑Solution

Here’s what your `.dockerignore` file could look like:

``` lumis
.git
target
```

And here’s what your Dockerfile could look like:

``` lumis
# Base image
FROM maven:3.9-eclipse-temurin-25

# Create a dedicated user
RUN useradd --system --shell /usr/sbin/nologin brewscale

# Set the working directory
WORKDIR /brewscale

# Copy the source files
COPY ./ ./

# Build the application
RUN mvn package

# Switch to the dedicated user
USER brewscale

# Set the command to launch the application
CMD ["java", "-jar", "target/brewscale.jar"]
```

Stop the container with `Ctrl-C` once you have had your coffee.

### ❗ Compare with your server[](#compare-with-your-server)

Each instruction of your Dockerfile does something that you did by hand when you [deployed Brewscale on your server](/2026/course/512-brewscale-deployment/):

| On your server                             | In your Dockerfile |
|:-------------------------------------------|:-------------------|
| Install Java and Maven with `apt install`  | `FROM`             |
| Create the `brewscale` user with `useradd` | `RUN`              |
| Set `WorkingDirectory=` in the unit file   | `WORKDIR`          |
| Get the code with `git clone`              | `COPY`             |
| Build the application with `mvn package`   | `RUN`              |
| Set `User=` in the unit file               | `USER`             |
| Set `ExecStart=` in the unit file          | `CMD`              |

### 🏛️ Local architecture[](#local-architecture)

This is a simplified architecture of the main running processes and communication flow you have set up in this exercise so far. Step through the diagram to follow the exercise: the Docker daemon running Brewscale in a container, then your browser loading the order form through the published port.

In this diagram, the Docker daemon has started Brewscale in a container, on Docker’s default network, `bridge`. Brewscale listens on port 3000 inside its container, and Docker publishes it on port 8080 of your computer, where your browser connects.

Your terminal is open on your computer, with a shell. Docker Desktop runs the Docker daemon, which manages containers and has the `brewscale` image you built.

You run `docker run -p 8080:3000 brewscale`. The Docker CLI connects to the Docker daemon’s local socket.

The Docker CLI does not run Brewscale itself: it asks the Docker daemon to run the `brewscale` image.

The Docker daemon starts Brewscale in a container on the `bridge` network. Brewscale listens on port 3000, and Docker publishes port 8080 of your computer, forwarding it there.

The Docker CLI stays connected: the Docker daemon sends it Brewscale’s output, which it prints in your terminal.

You open a browser on your computer.

You type `http://localhost:8080` into the browser, which connects to port 8080 of your computer. Docker forwards the connection to port 3000 in the container, where Brewscale listens.

The browser sends an HTTP request for the order form over the connection, and waits for the answer.

Brewscale works, building the order form.

The order form travels back to the browser, which displays it.

Note

You will learn more about the default bridge network in [Docker Isolation](/2026/course/703-docker-isolation/#the-default-bridge-network).

### ❗ Commit your changes[](#commit-your-changes)

Finally, don’t forget to commit your changes to your Git repository for posterity:

``` lumis
$> git add .
$> git commit -m "Containerize Brewscale with Docker"
$> git push origin main
```

## ❗ Run the recipe on your cloud server[](#run-the-recipe-on-your-cloud-server)

🛠️

Connect to your cloud server with SSH for the rest of this exercise.

Now that your Dockerfile is ready and committed to your Git repository, it’s time to run it on your cloud server, and to see how easy it is to deploy your containerized application anywhere Docker is installed!

This is a demonstration. The container will not replace your existing deployment of Brewscale, and you will stop it at the end of the exercise.

### ❗ Install Docker on the server[](#install-docker-on-the-server)

Follow the [official instructions to install Docker on Ubuntu](https://docs.docker.com/engine/install/ubuntu/#install-using-the-repository) on your cloud server.

### ❗ Clone your repository on the server[](#clone-your-repository-on-the-server)

Then clone your fork on your server:

``` lumis
$> git clone https://github.com/MyGitHubUser/brewscale.git brewscale-docker
```

💎Tip

Replace `MyGitHubUser` with your GitHub username.

### ❗ Build the Docker image on the server[](#build-the-docker-image-on-the-server)

You can now build your Docker image on the server by running the same command as before, but with `sudo`:

``` lumis
$> cd brewscale-docker
$> sudo docker build -t brewscale .
```

This takes longer than on your computer.

You need `sudo` for all `docker` commands on your server. They send requests to the Docker daemon, which runs as `root`, and by default only `root` is allowed to do that. On your computer, Docker Desktop gives your user access to it.

📚More information

Why not copy the image you have already built? An image is built for one family of processors: your computer’s. If you have a Mac with an Apple processor, for example, it is `arm64`, while your server is `amd64`, which has [another instruction set](/2026/course/411-how-a-computer-works/#different-instruction-sets). The Dockerfile works for both.

### ❗ Run the containerized Brewscale application on the server[](#run-the-containerized-brewscale-application-on-the-server)

Run your containerized Brewscale application in the background, in a container named `brewscale` which is removed when it stops (`--rm`):

``` lumis
$> sudo docker run -d --rm --name brewscale -p 3001:3000 brewscale
```

💎Tip

For the first port of the `-p` option, you need to use a port that is publicly accessible and not already in use on your cloud server. In this example, we are using port `3001`, which is one of the two ports we asked that you open when you [set up your cloud server](/2026/course/404-run-virtual-server/#configure-open-ports).

If port 3001 is already in use, see the [troubleshooting section](#port-is-already-allocated-or-address-already-in-use).

The second port of the `-p` option is the port Brewscale listens on within the container, which is `3000`.

You should now be able to access your containerized café by visiting http://jde.archidepN.ch:3001 in your web browser (replace `jde.archidepN.ch` with your hostname)!

This café is a deployment of its own, separate from the one you made in the [horizontal scaling exercise](/2026/course/512-brewscale-deployment/), which keeps running at https://brewscale.jde.archidepN.ch (with your hostname). You can tell them apart by their colour: you started this barista without a number, so it serves the café in its plain brown, while your other baristas each have the colour of the number systemd gives them.

💥Troubleshooting

If you get a “Page Web Bloquée” page instead, see [The school’s network blocks your server](/2026/course/515-revprod-deployment/#the-schools-network-blocks-your-server).

### ❗ Find the container among your processes[](#find-the-container-among-your-processes)

A container is not a separate machine. List the Java processes of your server:

``` lumis
$> ps -ef | grep java
brewsca+   10601       1  0 Dec03 ?        00:01:12 /usr/bin/java -jar target/brewscale.jar 1
brewsca+   10744       1  0 Dec03 ?        00:01:10 /usr/bin/java -jar target/brewscale.jar 2
brewsca+   10745       1  0 Dec03 ?        00:01:11 /usr/bin/java -jar target/brewscale.jar 3
999        24310   24287  2 10:31 ?        00:00:01 java -jar target/brewscale.jar
jde        24402   23950  0 10:32 pts/0    00:00:00 grep java
```

The first three are the baristas you run with systemd, if you did the [horizontal scaling exercise](/2026/course/512-brewscale-deployment/). The one without a number, after them, is the barista in your container: **a process of your server like any other**, with its own process ID.

📚More information

The first column may show something else than `999` for your container, even the name of another user of your server. The kernel only knows users by their number. The container’s `brewscale` user is number 999 in the image’s own list of users, but `ps` looks for that number in your server’s list.

Now list the processes as seen from inside the container:

``` lumis
$> sudo docker exec brewscale ps -ef
UID          PID    PPID  C STIME TTY          TIME CMD
brewsca+       1       0  2 10:31 ?        00:00:01 java -jar target/brewscale.jar
brewsca+      41       0  0 10:33 ?        00:00:00 ps -ef
```

The same barista is process 1 here, and the rest of your server has disappeared. The container has its own view of the processes.

Finally, compare the kernel of your server with that of the container:

``` lumis
$> uname -r
$> sudo docker exec brewscale uname -r
```

It is the same one. The container has no kernel of its own: your server’s runs the containerized barista, as it runs the others.

### ❗ Stop the container[](#stop-the-container)

You have shown that you can make the same deployment with Docker. You do not need to keep this container running, so stop it:

``` lumis
$> sudo docker stop brewscale
brewscale
```

Check that it is no longer running:

``` lumis
$> sudo docker ps
CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES
```

### 🏛️ Server architecture[](#server-architecture)

This is a simplified architecture of the main running processes and communication flow you have set up on your cloud server in this exercise. Step through the diagram to follow the exercise: the Docker daemon running Brewscale in the background, then your browser loading the order form through the published port.

In this diagram, systemd, the init process, started the Docker daemon when your server booted. The daemon has started Brewscale in a container on Docker’s default network, `bridge`, and publishes its port 3000 on port 3001 of your server, where your browser connects.

Your terminal is connected to your server over SSH. systemd, the init process, started the Docker daemon when the server booted. The daemon has the `brewscale` image you built there.

You run `docker run` with `sudo`: the Docker CLI connects to the Docker daemon’s local socket, which only `root` may use.

The Docker CLI asks the Docker daemon to run the `brewscale` image in the background (`-d`), and waits for the answer.

The Docker daemon starts Brewscale in a container on the `bridge` network, and publishes port 3001 of your server, forwarding it to Brewscale’s port 3000.

The Docker daemon answers with the container’s ID. The Docker CLI exits, and its connection closes: Brewscale keeps running.

You open a browser on your computer.

You type `http://jde.archidep2.ch:3001` into the browser, which connects to port 3001 of your server. Docker forwards the connection to Brewscale’s port 3000.

The browser sends an HTTP request for the order form over the connection, and waits for the answer.

Brewscale works, building the order form.

The order form travels back to the browser, which displays it.

## 🏁 What have I done?[](#what-have-i-done)

You have deployed the same application twice: once by hand, and once with Docker. The work is the same, but this time it is written down in a Dockerfile, which Docker can follow again on any machine.

**An image contains everything the application needs to run**, except the kernel. This is why you did not have to install Java or Maven, neither on your computer nor on your server: both came with the base image.

**Docker is all your server needs.** Whatever language or tools an application uses, its image brings them: you will not install Java, Maven or anything else on your server for an application again. Deploying another containerized application is cloning its repository and starting it. With Docker Compose, in the next exercises, starting it is a single command that brings up all of its services.

**Building and running are two different moments.** Building prepares the files of the image, including the compiled application. Nothing of Brewscale runs until you start a container from that image.

**A container has its own network.** Brewscale was running, but your browser could not reach it until you published its port. The two ports do not have to be the same: one is on your machine, the other is in the container.

**A container is not a virtual machine.** On your server, the containerized barista was one more process, run by the same kernel as the others. It only had its own view of the machine.

**The application must not run as `root`**, even in a container. By default, it does: this is why you created a user and switched to it in your Dockerfile. An attacker who takes control of the application then only gets the permissions of that user.

Your containerized café works alone. Most applications need other processes next to them, such as a database, and data that must not disappear with a container.

## 💥 Troubleshooting[](#troubleshooting)

Here’s a few tips about some problems you may encounter during this exercise.

### 💥 `port is already allocated` or `address already in use`[](#port-is-already-allocated-or-address-already-in-use)

The container does not start, and Docker says that the port is already allocated, or that the address is already in use:

``` lumis
docker: Error response from daemon: failed to set up container networking: ...
Bind for 0.0.0.0:3001 failed: port is already allocated
```

Another process already listens on the first port of the `-p` option. If Docker says `port is already allocated`, it is another container: list them with `docker ps`, and stop it with `docker stop` (both with `sudo` on your server).

On your server, find which process it is with `sudo ss -tlpn`, as in the [SFTP exercise](/2026/course/410-sftp-deployment/#optional-see-who-listens-where). If it is the backend of Revprod, listening on port 3001, you have not done the last step of the [Revprod exercise](/2026/course/515-revprod-deployment/#hide-the-backends-port), which moves it to another port. Do that step, or stop the backend and keep it from starting again when the server boots:

``` lumis
$> sudo systemctl disable --now revprod-backend
```

### 💥 The container runs, but the browser says that the connection was reset or that the page sent no data[](#the-container-runs-but-the-browser-says-that-the-connection-was-reset-or-that-the-page-sent-no-data)

Look at what Brewscale says when it starts. It must listen on `0.0.0.0`:

``` lumis
The barista listening on 0.0.0.0:3000, brewing in 1s
```

If it says `127.0.0.1`, you have set the `BREWSCALE_HOST` variable, as in your systemd unit file. Remove it. A container has its own network, with its own loopback address: when Brewscale listens on the container’s `127.0.0.1`, only the processes of that container can connect to it.

### 💥 `Unable to access jarfile target/brewscale.jar`[](#unable-to-access-jarfile-targetbrewscalejar)

There is no jar where the `CMD` instruction looks for it. Check that your Dockerfile builds the application with a `RUN` instruction, and that it does so after the `WORKDIR` and `COPY` instructions.

### 💥 `Permission denied (publickey)` or `Permission to ArchiDep/brewscale.git denied` when pushing[](#permission-denied-publickey-or-permission-to-archidepbrewscalegit-denied-when-pushing)

Check the URL of your remote with `git remote -v`. It must be the SSH URL of your fork, with your GitHub username. If it is not, change it:

``` lumis
$> git remote set-url origin git@github.com:MyGitHubUser/brewscale.git
```

[Back to top](#top)
