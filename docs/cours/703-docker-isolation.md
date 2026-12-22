# Docker Isolation

Learn about Docker container isolation mechanisms as it pertains to networking and storage.

On this page Table of contents

- [Build the demonstration image](#build-the-demonstration-image)
- [Docker networks](#docker-networks)
  - [The default bridge network](#the-default-bridge-network)
  - [Create isolated networks](#create-isolated-networks)
  - [Reach a container by its name](#reach-a-container-by-its-name)
  - [Automating network creation](#automating-network-creation)
- [Persistent storage](#persistent-storage)
  - [Container file system isolation](#container-file-system-isolation)
  - [Using bind mounts](#using-bind-mounts)
  - [Using volumes](#using-volumes)
    - [Where is the data?](#where-is-the-data)
    - [Remove a volume](#remove-a-volume)
  - [Bind mount or volume?](#bind-mount-or-volume)
- [Conclusion](#conclusion)
- [Appendix: dev containers are not a sandbox](#appendix-dev-containers-are-not-a-sandbox)

## Build the demonstration image[](#build-the-demonstration-image)

The following demonstrations need a few tools that are not in the official Docker images: netcat, and a command line editor. Instead of installing them in each container, let’s put them in an image.

Create a directory for this image:

``` lumis
$> cd /path/to/projects
$> mkdir docker-isolation-demo
$> cd docker-isolation-demo
```

Use your favorite editor to create a file named `Dockerfile` in this directory, with the following content:

``` lumis
FROM nginx:1.30

RUN apt update
RUN apt install -y netcat-openbsd nano vim
```

The base image is the official `nginx` image, which you will need to demonstrate [persistent storage](#persistent-storage).

Build the image:

``` lumis
$> docker build -t isolation-demo .
```

## Docker networks[](#docker-networks)

[Docker networking](https://docs.docker.com/engine/network/) allows containers to communicate with each other and with external services outside of Docker.

You can list the available Docker networks on your system using the command:

``` lumis
$> docker network ls
NETWORK ID     NAME      DRIVER    SCOPE
4fbcb80199ab   bridge    bridge    local
0dca506f97c0   host      host      local
d54b832d124f   none      null      local
```

There are 3 networks available out of the box in a fresh Docker installation:

- The [`bridge` network](https://docs.docker.com/engine/network/drivers/bridge/) is the **default network for containers**. It provides network isolation between the host system and the containers, while allowing communication between containers on the same bridge network.
- The [`host` network](https://docs.docker.com/engine/network/drivers/host/) removes network isolation between the container and the host system. Containers using the host network share the host’s network stack and can directly access the host’s network interfaces.
- The [`none` network](https://docs.docker.com/engine/network/drivers/none/) disables all networking for the container.

📚More information

There are other types of [Docker network drivers](https://docs.docker.com/engine/network/drivers/), but these are the most commonly used on a development machine. The others are outside the scope of this course.

### The default bridge network[](#the-default-bridge-network)

Let’s demonstrate how the default bridge network works.

You may remember that before you started deployment exercises, you [established a bi-directional TCP connection between servers using the `nc` (**n**et**c**at) command](/2026/course/407-tcp/#establish-a-bi-directional-tcp-connection). Let’s do the same between containers.

Run a shell in a container from the `isolation-demo` image, naming it `nc-server`:

``` lumis
$> docker run --name nc-server --rm -it isolation-demo bash
```

Your prompt should have changed to reflect that you are now inside the container.

You should now be able to run the `nc` command like you did in the TCP exercise (but from inside the container):

``` lumis
$> nc -l 3000
```

📚More information

This starts netcat in **l**istening mode (with the `-l` option) on TCP port `3000`. It now waits for a TCP client to connect on that port.

Leave this running and open a new terminal window. In the new terminal, inspect the `nc-server` container:

``` lumis
$> docker inspect nc-server
...
  "Networks": {
    "bridge": {
      "IPAMConfig": null,
      "Links": null,
      "Aliases": null,
      "MacAddress": "92:6b:1c:1c:18:13",
      "DriverOpts": null,
      "GwPriority": 0,
      "NetworkID": "58a6dc73cfa3ff37e7...",
      "EndpointID": "146ed4bb30b95ff2a...",
      "Gateway": "172.17.0.1",
      "IPAddress": "172.17.0.2",
      "IPPrefixLen": 16,
      "IPv6Gateway": "",
      "GlobalIPv6Address": "",
      "GlobalIPv6PrefixLen": 0,
      "DNSNames": null
    }
  },
...
```

The output is a JSON object with a lot of information about the container. Somewhere in there, you should see the `Networks` property, indicating that the container is connected to the `bridge` network. You should also see the container’s IP address on that network, in this example: `172.17.0.2` (it might be another address on your machine). Copy this address.

Now run a second container from the same image, naming it `nc-client`:

``` lumis
$> docker run --name nc-client --rm -it isolation-demo bash
```

Again, your prompt should have changed to reflect that you are now inside the new container.

From this new container, use netcat to connect to the `nc-server` container using its IP address on the bridge network:

``` lumis
$> nc 172.17.0.2 3000
```

💎Tip

Make sure to use the same IP address as shown in the output of the `docker inspect nc-server` command you ran earlier.

You should now have a bi-directional TCP connection open between the two containers. Type something in the `nc-client` container terminal:

![Netcat client: type hello](./images/nc-client-hello-e62008aa34f7f51e9694bbfbbcd26583.png)

You should see the message appear in the `nc-server` container terminal as soon as you press Enter:

![Netcat client: press enter](./images/nc-client-enter-c34f8558cfa5d4ddf5737fa4b726d9c4.png)

Similarly, if you type something in the `nc-server` container terminal:

![Netcat server: type world](./images/nc-server-world-8788085f9b789472007dbca06bba4b39.png)

You should see the message appear in the `nc-client` container terminal as soon as you press Enter:

![Netcat server: press enter](./images/nc-server-enter-282c9dea0c10cc28c0c1f5f26273695b.png)

This demonstrates that **the two containers can communicate with each other over the default bridge network**.

Indeed, if you inspect the `nc-client` container from a third terminal window, you should see that it is also connected to the `bridge` network, with its own IP address (`172.17.0.3` in this example):

``` lumis
$> docker inspect nc-client
...
  "Networks": {
    "bridge": {
      "IPAMConfig": null,
      "Links": null,
      "Aliases": null,
      "MacAddress": "0a:6c:41:11:c4:e9",
      "DriverOpts": null,
      "GwPriority": 0,
      "NetworkID": "58a6dc73cfa3ff37e7...",
      "EndpointID": "77d30c2e90d76910f...",
      "Gateway": "172.17.0.1",
      "IPAddress": "172.17.0.3",
      "IPPrefixLen": 16,
      "IPv6Gateway": "",
      "GlobalIPv6Address": "",
      "GlobalIPv6PrefixLen": 0,
      "DNSNames": null
    }
  }
...
```

This is the architecture of what you have just set up. Step through the diagram to follow the demonstration: the two containers started, then netcat connecting them and carrying a line each way.

In this diagram, the Docker daemon runs two containers on the default `bridge` network, each running Bash and netcat. The netcat of `nc-client` is connected to that of `nc-server`, which listens on port 3000.

Docker Desktop runs the Docker daemon, with the `isolation-demo` image you built. Two terminals are open on your computer.

In your first terminal, you run `docker run` for the `nc-server` container. The Docker CLI connects to the Docker daemon’s local socket.

The Docker daemon runs Bash in the `nc-server` container, on the `bridge` network. The Docker CLI stays attached: what you type goes to Bash.

You type `nc -l 3000`: Bash starts netcat, its child process, in the container, listening on port 3000.

In your second terminal, you run `docker run` for the `nc-client` container, whose Docker CLI also connects to the Docker daemon.

The Docker daemon runs Bash in the `nc-client` container, on the same `bridge` network.

You type `nc 172.17.0.2 3000`: netcat connects to port 3000 at the address of `nc-server` on the `bridge` network.

You type `Hello` in `nc-client` and press Enter. Its netcat sends it over the connection…

…and the netcat of `nc-server` prints it in your first terminal.

You type `World` in `nc-server` and press Enter…

…and the netcat of `nc-client` prints it. The two containers communicate over the `bridge` network.

Great! Now stop both netcat containers by pressing `Ctrl+C` and then running `exit` in each terminal.

### Create isolated networks[](#create-isolated-networks)

You can create your own isolated Docker networks using the `docker network create <name>` command. Let’s create two networks named `net1` and `net2`:

``` lumis
$> docker network create net1
10e2717736fa2d7a3a1af09ac0f1eb550250e433cfc2fa36b29908cf1a06fd60
$> docker network create net2
36677fbfb79571eab4ba1541758bf9cce8461dc7c9ec0f1e4e3f03bbbb39e328
```

💎Tip

The network IDs returned by the commands will be different on your machine.

Run `docker network ls` again to check that the new networks were created:

``` lumis
$> docker network ls
NETWORK ID     NAME      DRIVER    SCOPE
58a6dc73cfa3   bridge    bridge    local
0dca506f97c0   host      host      local
10e2717736fa   net1      bridge    local
36677fbfb795   net2      bridge    local
d54b832d124f   none      null      local
```

As you can see, Docker creates networks with the `bridge` driver by default. But these are not the same network as the default `bridge` network: they are **isolated** from it and from each other.

Let’s demonstrate that. Run a new `nc-server` container again, but this time attach it to the `net1` network using the `--network <name>` option instead of leaving it on the default bridge network:

``` lumis
$> docker run --name nc-server --network net1 --rm -it isolation-demo bash
```

Run netcat in listening mode on port 3000 in this container, as before:

``` lumis
$> nc -l 3000
```

In another terminal, run a new `nc-client` container, this time attaching it to the `net2` network:

``` lumis
$> docker run --name nc-client --network net2 --rm -it isolation-demo bash
```

Now open a third terminal and inspect the `nc-server` container to get its IP address on the `net1` network:

``` lumis
$> docker inspect nc-server
...
  "Networks": {
    "net1": {
      "IPAMConfig": null,
      "Links": null,
      "Aliases": null,
      "MacAddress": "52:e7:07:9b:1a:f5",
      "DriverOpts": null,
      "GwPriority": 0,
      "NetworkID": "10e2717736fa2d7a3a...",
      "EndpointID": "2cd905711f423d477...",
      "Gateway": "172.18.0.1",
      "IPAddress": "172.18.0.2",
      "IPPrefixLen": 16,
      "IPv6Gateway": "",
      "GlobalIPv6Address": "",
      "GlobalIPv6PrefixLen": 0,
      "DNSNames": [
        "nc-server",
        "1a5eca960467"
      ]
    }
  }
...
```

As you can see, Docker indicates that the container is connected to the `net1` network instead of the `bridge` network. In this example, its IP address is `172.18.0.2` (it might be different on your machine). Copy this address.

From the `nc-client` container terminal, try to connect to the `nc-server` container using its IP address on the `net1` network:

``` lumis
$> nc 172.18.0.2 3000
```

You can try typing something in the `nc-client` container terminal and pressing Enter, or the other way around, but it won’t work this time—nothing will appear in the other terminal:

![Netcat isolated](./images/nc-isolated-036628d3c4fc01f4647483ab5efb0062.png)

📚

By default, netcat will not fail or show any error message if it cannot connect to the server. If you want to see an error, stop the `nc` command with `Ctrl-C` in the `nc-client` container, and re-run the command with the additional `-w 3` option to **w**ait at most 3 seconds for a connection before giving up:

``` lumis
$> nc -w 3 172.18.0.2 3000

# 3 seconds later...
$> echo $?
1
```

Netcat will exit with a non-zero status code to indicate that it could not connect.

Would you like to know more?

✨ Terrific!

📚 Always tell me more!

😵‍💫 Stop telling me more...

These two containers **cannot communicate with each other**. Indeed, if you inspect the `nc-client` container from another terminal window, you should see that it’s connected to the `net2` network, with its own IP address (`172.19.0.2` in this example):

``` lumis
$> docker inspect nc-client
...
  "Networks": {
    "net2": {
      "IPAMConfig": null,
      "Links": null,
      "Aliases": null,
      "MacAddress": "7a:df:a1:99:26:af",
      "DriverOpts": null,
      "GwPriority": 0,
      "NetworkID": "36677fbfb79571eab4...",
      "EndpointID": "3af04b372fc784400...",
      "Gateway": "172.19.0.1",
      "IPAddress": "172.19.0.2",
      "IPPrefixLen": 16,
      "IPv6Gateway": "",
      "GlobalIPv6Address": "",
      "GlobalIPv6PrefixLen": 0,
      "DNSNames": [
        "nc-client",
        "e6f6bf404361"
      ]
    }
  }
...
```

You learned about the concept of [IP subnets and netmasks](/2026/course/406-unix-networking/slides/#cidrs) when we covered Unix networking.

Look at the `IPPrefixLen` property in the JSON description of both containers, which defines the netmask: it is `16` in both examples above, meaning the first 16 bits of each IP address define the subnet. In other words: the first half of each address is the subnet, since IPv4 addresses have 32 bits. This means that:

| Container   | IP address   | Netmask | CIDR  | Subnet       |
|:------------|:-------------|:--------|:------|:-------------|
| `nc-server` | `172.18.0.2` | 16 bits | `/16` | `172.18.X.Y` |
| `nc-client` | `172.19.0.2` | 16 bits | `/16` | `172.19.X.Y` |

This is what the architecture now looks like. Step through the diagram to follow the demonstration: the two containers started on their networks, then netcat’s connection attempt, which Docker blocks.

In this diagram, the Docker daemon runs two containers, each on one of the networks you created, with its own subnet. Docker blocks the traffic between them: the connection the netcat of `nc-client` attempts never reaches that of `nc-server`.

Docker Desktop runs the Docker daemon, with the `isolation-demo` image you built and the `net1` and `net2` networks you created. Two terminals are open on your computer.

In your first terminal, you run `docker run` for the `nc-server` container. The Docker CLI connects to the Docker daemon’s local socket.

The Docker daemon runs Bash in the `nc-server` container, on the `net1` network. The Docker CLI stays attached: what you type goes to Bash.

You type `nc -l 3000`: Bash starts netcat, its child process, in the container, listening on port 3000.

In your second terminal, you run `docker run` for the `nc-client` container, whose Docker CLI also connects to the Docker daemon.

The Docker daemon runs Bash in the `nc-client` container, this time on the other network, `net2`.

You type `nc 172.18.0.2 3000`: netcat tries to connect to port 3000 at the address of `nc-server` on the `net1` network.

Docker blocks the traffic between its networks: the connection never reaches `nc-server`, and netcat waits.

Both containers are in different subnets, one for each Docker network. That alone would not stop them from communicating: going from one subnet to another is what routers are for, and both containers can reach the Internet, which is in neither subnet. They cannot communicate with each other because **Docker blocks the traffic between its networks**.

### Reach a container by its name[](#reach-a-container-by-its-name)

So far, you have had to look for the IP address of a container to connect to it. That is not very practical, as Docker may give it another address the next time you run it. On a network that you have created, you can use **the name of the container** instead.

Leave the `nc-server` container running, with netcat listening on port 3000. Stop netcat in the `nc-client` container with `Ctrl-C` if it is still running, then run `exit` to stop the container.

Run the `nc-client` container again, this time attaching it to the `net1` network, where the `nc-server` container is:

``` lumis
$> docker run --name nc-client --network net1 --rm -it isolation-demo bash
```

Use netcat to connect to the `nc-server` container by its name:

``` lumis
$> nc nc-server 3000
```

Type something in either terminal and press Enter. It should appear in the other terminal: the two containers are now in the same network, and can communicate again.

Docker runs a **DNS server** for the networks you create. It knows the name of each container in the network, and translates it to the container’s current IP address. These names are the `DNSNames` you saw when you inspected the containers.

This does not work on the default bridge network, where `DNSNames` was `null`. Stop netcat and exit the `nc-client` container, then run it once more without the `--network` option: netcat does not find the server.

``` lumis
$> nc nc-server 3000
nc: getaddrinfo for host "nc-server" port 3000: Name or service not known
```

Stop both netcat containers by pressing `Ctrl-C` and then running `exit` in each terminal. You can also remove the networks:

``` lumis
$> docker network rm net1 net2
net1
net2
```

### Automating network creation[](#automating-network-creation)

You will generally want to create isolated networks for your applications in production for more isolation and thus increased security. You can do this manually as shown above, but it’s more common to automate this using Compose files. We will see how to do this when we learn about [Docker Compose](/2026/course/705-docker-compose/) later.

## Persistent storage[](#persistent-storage)

There are two main ways to persist data in Docker:

- Using [bind mounts](https://docs.docker.com/engine/storage/bind-mounts/) to mount a directory from the host machine into the container.
- Using [volumes](https://docs.docker.com/engine/storage/volumes/), which are managed by Docker (stored in a specific location on the host machine by default).

We will first demonstrate that data created inside a container is lost when the container is removed, and then we will see how to persist data using both bind mounts and volumes.

### Container file system isolation[](#container-file-system-isolation)

As you learned in the previous [Docker](/2026/course/701-docker/) lesson, the file system of a container is a thin writable layer over its image’s read-only layers. This means that any data created or modified inside a container is lost when the container is removed.

Let’s demonstrate this. Run a new container from the `isolation-demo` image. Like the official `nginx` image it is based on, it runs nginx when you do not specify a command:

``` lumis
$> docker run -d --name web -p 3000:80 isolation-demo
```

📚More information

The `-d` (or `--detach`) option runs the container in the background. The `--name` option gives the container a name for easier reference. The `-p` (or `--publish`) option maps port `3000` on the host machine to port `80` in the container.

You should see this container running with `docker ps`:

``` lumis
$> docker ps
CONTAINER ID   IMAGE            COMMAND                  CREATED         STATUS        PORTS                                     NAMES
b720d8b8d7d7   isolation-demo   "/docker-entrypoint.…"   2 seconds ago   Up 1 second   0.0.0.0:3000->80/tcp, [::]:3000->80/tcp   web
```

Since you have published its main port, you should also be able to access this nginx server in your browser at [http://localhost:3000](http://localhost:3000):

![Docker nginx](./images/docker-nginx-ede38348f5830fa2c89d1cc00b0ce34a.png)

Great! You have nginx running in a container on your machine.

Let’s make a small change. Start a shell session inside the running `web` container:

``` lumis
$> docker exec -it web /bin/bash
```

📚More information

The `docker exec` subcommand executes a command in a running container. The `-i` (or `--interactive`) option keeps standard input open, and the `-t` (or `--tty`) option allocates a pseudo-TTY (terminal). Both options are needed to run an interactive shell session.

Your prompt should have changed to reflect that you are now inside the container.

Let’s investigate a bit. We know that the main nginx configuration file is generally located at `/etc/nginx/nginx.conf`. Let’s see what’s in it:

``` lumis
root@b720d8b8d7d7:/# cat /etc/nginx/nginx.conf

user  nginx;
worker_processes  auto;

events {
    worker_connections  1024;
}

http {
    include       /etc/nginx/mime.types;
    default_type  application/octet-stream;

    log_format  main  '$remote_addr - $remote_user [$time_local] "$request" '
                      '$status $body_bytes_sent "$http_referer" '
                      '"$http_user_agent" "$http_x_forwarded_for"';

    access_log  /var/log/nginx/access.log  main;

    sendfile        on;
    #tcp_nopush     on;

    keepalive_timeout  65;

    #gzip  on;

    include /etc/nginx/conf.d/*.conf;
}
```

The line that interests us most is the [`include` directive](https://nginx.org/en/docs/ngx_core_module.html#include) at the end:

``` lumis
    include /etc/nginx/conf.d/*.conf;
```

This tells nginx to include any configuration files located in the `/etc/nginx/conf.d/` directory.

📚

Note that this is a simpler nginx configuration than what you find when you install nginx on a regular server [like you did when you learned about reverse proxying](/2026/course/509-reverse-proxy/#includes).

There are no `sites-available` or `sites-enabled` directories here, for example; only `conf.d`. Containers are intended to be minimal, so they often have simpler configurations than a full-fledged installation.

Additionally, containers are also supposed to be ephemeral: you are not supposed to modify running containers directly in production, so the rationale for the `sites-available` and `sites-enabled` directories, i.e. to be able to quickly disable/enable sites, does not apply here. The Docker way would be to build a new image with the desired configuration changes instead, or to use a reverse proxy that is aware of Docker and able to re-configure itself automatically, like [Traefik](https://traefik.io) or [Caddy](https://caddyserver.com).

Would you like to know more?

👍 Cool!

📚 Always tell me more!

😵‍💫 Stop telling me more...

So let’s see what’s in this `conf.d` directory:

``` lumis
root@b720d8b8d7d7:/# ls /etc/nginx/conf.d
default.conf
```

Just one site configuration file: `default.conf`. Let’s see what’s in it:

``` lumis
root@b720d8b8d7d7:/# cat /etc/nginx/conf.d/default.conf
server {
    listen       80;
    listen  [::]:80;
    server_name  localhost;

    #access_log  /var/log/nginx/host.access.log  main;

    location / {
        root   /usr/share/nginx/html;
        index  index.html index.htm;
    }

    #error_page  404              /404.html;

    # redirect server error pages to the static page /50x.html
    #
    error_page   500 502 503 504  /50x.html;
    location = /50x.html {
        root   /usr/share/nginx/html;
    }

    ...
}
```

This is a simple site configuration that serves static files, similar to [the one you created during the nginx static site deployment exercise](/2026/course/510-nginx-static-deployment/):

- The [`root` directive](https://nginx.org/en/docs/http/ngx_http_core_module.html#root) specifies the directory where the static files are located: the `/usr/share/nginx/html` directory inside the container.
- The [`index` directive](https://nginx.org/en/docs/http/ngx_http_index_module.html) specifies the default files to serve when a directory is requested: `index.html` or `index.htm`.

So let’s look at that `index.html` file:

``` lumis
root@b720d8b8d7d7:/# cat /usr/share/nginx/html/index.html
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
<style>
html { color-scheme: light dark; }
body { width: 35em; margin: 0 auto;
font-family: Tahoma, Verdana, Arial, sans-serif; }
</style>
</head>
<body>
<h1>Welcome to nginx!</h1>
<p>If you see this page, the nginx web server is successfully installed and
working. Further configuration is required.</p>

<p>For online documentation and support please refer to
<a href="http://nginx.org/">nginx.org</a>.<br/>
Commercial support is available at
<a href="http://nginx.com/">nginx.com</a>.</p>

<p><em>Thank you for using nginx.</em></p>
</body>
</html>
```

Great! You’ve found the HTML for the default nginx welcome page that you see in your browser:

![Docker nginx](./images/docker-nginx-ede38348f5830fa2c89d1cc00b0ce34a.png)

Now let’s modify this file to see what happens. Docker images are minimal, so the official `nginx` image does not even have a text editor, but you added some to the `isolation-demo` image. Open the `index.html` file with your favorite one:

``` lumis
root@b720d8b8d7d7:/# nano /usr/share/nginx/html/index.html  # or vim
```

Modify this line:

``` lumis
<h1>Welcome to nginx!</h1>
```

To this:

``` lumis
<h1>Welcome to nginx in a container!</h1>
```

💎Tip

Save with `Ctrl-X`, then `Y`, then `Enter` if you are using nano. Save with `Esc`, then `:wq`, then `Enter` if you are using Vim.

Now exit the container shell:

``` lumis
root@b720d8b8d7d7:/# exit
```

Reload the page in your browser at [http://localhost:3000](http://localhost:3000). You should see the updated welcome message:

![Docker nginx modified](./images/docker-nginx-modified-66c0f71961043f05fc59a52e37755c70.png)

Amazing! You have successfully modified a file inside a running container.

Going back to what we discussed about layers in the previous lesson, you have modified the thin writable layer of the container at the top of the Union File System:

![Docker thin writable layer](./images/docker-nginx-layers-4aecbd80917422e58924cbb1326991fa.jpg)

Now stop the `web` container:

``` lumis
$> docker stop web
web
```

Confirm the container is no longer running:

``` lumis
$> docker ps
CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES
```

Stopping the container has stopped the nginx server that was running in it, so you should no longer be able to access it in your browser:

![Docker nginx connection refused](./images/docker-nginx-connection-refused-da139f29dc8a63eea8b3f1bb168d115c.png)

Start the container again:

``` lumis
$> docker start web
web
```

Visit [http://localhost:3000](http://localhost:3000) again in your browser:

![Docker nginx modified](./images/docker-nginx-modified-66c0f71961043f05fc59a52e37755c70.png)

Yay! The modified welcome message is still there. This is because the thin writable layer of the container is preserved when the container is stopped, so your changes are still there.

Run a second container named `web2` based on the same image:

``` lumis
$> docker run -d --name web2 -p 3001:80 isolation-demo
```

You should have two containers running, one exposed on port 3000 and the other on port 3001:

``` lumis
$> docker ps
CONTAINER ID   IMAGE            COMMAND                  CREATED          STATUS         PORTS                                     NAMES
d85ff1b3ecf4   isolation-demo   "/docker-entrypoint.…"   2 minutes ago    Up 2 minutes   0.0.0.0:3001->80/tcp, [::]:3001->80/tcp   web2
b720d8b8d7d7   isolation-demo   "/docker-entrypoint.…"   49 minutes ago   Up 3 minutes   0.0.0.0:3000->80/tcp, [::]:3000->80/tcp   web
```

Now visit both [http://localhost:3000](http://localhost:3000) and [http://localhost:3001](http://localhost:3001) in your browser. You should see the modified welcome message on port 3000, since it’s served by the `web` container that you modified earlier; and the original welcome message on port 3001, since it’s served by the fresh `web2` container that you just created and never modified:

![Docker nginx two containers](./images/docker-nginx-two-containers-9407b70dba2f81292659069186d9b0dd.png)

This shows you that **each container has its own isolated file system**. Changes made in one container do not affect other containers, even if they are based on the same image.

At a lower level, each container has its own thin writable layer on top of the same read-only image layers:

![Docker shared layers](./images/docker-nginx-sharing-layers-0b4a2a850415115f629464df861b2de6.jpg)

📚More information

If you want to take this demonstration a step further, start a shell session into the new `web2` container and make a different change to the welcome page, then see the effect in your browser. You will see that the changes you make in the `web` container do not affect the `web2` container, and vice versa.

Stop and remove both containers:

``` lumis
$> docker stop web web2
web
web2

$> docker rm web web2
web
web2
```

Now you haven’t just stopped the containers, you have also removed them. Re-run the `web` container with the same command as before:

``` lumis
$> docker run -d --name web -p 3000:80 isolation-demo
```

Visit [http://localhost:3000](http://localhost:3000) in your browser again:

![Docker nginx](./images/docker-nginx-ede38348f5830fa2c89d1cc00b0ce34a.png)

You are seeing the original welcome message again. This is because when you removed the `web` container, its thin writable layer was permanently deleted by the Docker daemon. It only existed as long as the container existed.

When you just re-ran the container, a new and **empty** thin writable layer was created on top of the same read-only image layers, so any changes you had previously made were lost.

Stop and remove the `web` container again:

``` lumis
$> docker rm -f web
web
```

📚More information

The `-f` (or `--force`) option of the `docker rm` subcommand forces the removal of a running container by stopping it first.

One way to persist data beyond the lifetime of a container, as we’ve already seen in the previous lesson, is to [create an image from the modified container using `docker commit`](/2026/course/701-docker/#commit-a-containers-state-to-an-image-manually). This persists the thin writable layer of the container as a new read-only image layer. You can then run new containers from that image, where the changes will be present.

This works, and is the basis of how Docker images are built with Dockerfiles as you’ve previously seen. It is a good way to persist:

- The code of an application that you intend to containerize (e.g. the code of the Brewscale application you copied with a `COPY` instruction in the Dockerfile).
- Dependencies required by that application (e.g. the libraries that Maven downloaded when you built Brewscale with the `mvn package` command).
- System packages and libraries required by that application (e.g. the base Ubuntu image and any additional packages you might install with `apt`, such as the tools of the `isolation-demo` image).

All of these are things that you want to bake into Docker images so that new containers can be started from those images with the basics already in place. **However, this is not the recommended way to persist data** in Docker, especially these types of data:

- Application data, such as database files.
- User-generated content, such as uploaded files.
- Configuration files that may change frequently (and may contain sensitive data).

For these types of data, it’s better to use bind mounts or volumes, which we will see next.

### Using bind mounts[](#using-bind-mounts)

[Docker bind mounts](https://docs.docker.com/engine/storage/bind-mounts/) allow you to mount a directory from the host machine (the machine running the Docker daemon) into a container. This way, any data created or modified in that directory inside the container is actually stored on the host machine, and thus persists beyond the lifetime of the container.

Let’s create a directory for this demonstration:

``` lumis
$> cd /path/to/projects
$> mkdir docker-bind-mount-demo
$> cd docker-bind-mount-demo
```

Use your favorite editor to create an `index.html` file in this directory with the following content:

``` lumis
<!DOCTYPE html>
<html>
  <head>
    <title>Welcome to nginx!</title>
    <style>
      html {
        color-scheme: light dark;
      }
      body {
        width: 35em;
        margin: 0 auto;
        font-family: Tahoma, Verdana, Arial, sans-serif;
      }
    </style>
  </head>
  <body>
    <h1>Welcome to nginx!</h1>
    <p>
      The nginx web server is successfully installed and running in a Docker
      container.
    </p>
    <p><em>Thank you for using my container.</em></p>
  </body>
</html>
```

You should now have a directory with an `index.html` file in it:

``` lumis
$> ls
index.html
```

Now run a new `web` container from the `isolation-demo` image, this time using the `-v` (or `--volume`) option to create a bind mount that mounts the current directory from the host machine into the container at the path `/usr/share/nginx/html`, where nginx serves its static files from:

``` lumis
$> docker run -d --name web -p 3000:80 -v "$PWD:/usr/share/nginx/html" isolation-demo
```

The new `-v` (or `--volume`) option creates a **bind mount** from the current directory on the host machine to the `/usr/share/nginx/html` directory inside the container (expressed as `<host-path>:<container-path>`).

📚More information

The `$PWD` environment variable, named after the `pwd` command (**p**rint **w**orking **d**irectory), contains the absolute path of the current directory on a Unix system.

Visit [http://localhost:3000](http://localhost:3000) in your browser and you should see the welcome page you just created:

![Docker nginx bind mount](./images/docker-nginx-bind-mount-966550fa4b321495e0a30a85758e8152.png)

Note that this welcome page is different from the default one you saw earlier. This is because nginx is now serving the `index.html` file from the bind mount you created, which is located on your host machine.

Run a shell session inside the running `web` container:

``` lumis
$> docker exec -it web /bin/bash
```

Your prompt should have changed to reflect that you are now inside the container.

Edit the `index.html` file in the container:

``` lumis
root@556448e19250:/# nano /usr/share/nginx/html/index.html  # or vim
```

Modify this line:

``` lumis
<h1>Welcome to nginx!</h1>
```

To this:

``` lumis
<h1>Welcome to nginx modified!</h1>
```

Visit [http://localhost:3000](http://localhost:3000) in your browser again. You should see the updated welcome message:

![Docker nginx bind mount modified](./images/docker-nginx-bind-mount-modified-a1ee0dafec4ac910f5846f8ad7cf7651.png)

Great! You have successfully modified a file inside the container that is part of a bind mount. Now exit the container:

``` lumis
root@556448e19250:/# exit
```

Now check the `index.html` file on your host machine in the current directory:

``` lumis
$> cat index.html
```

You should see the modified title:

``` lumis
<h1>Welcome to nginx modified!</h1>
```

Amazing! This shows you what a bind mount is: the `/usr/share/nginx/html` directory inside the container is currently mapped by the Docker daemon to the current directory on the host machine. Any changes made to files in this directory inside the container will actually be made to the files on the host machine, and vice versa.

Modify the `index.html` file again, but this time do so on your machine (not inside the container), using your favorite editor (command line or not).

Modify this line:

``` lumis
<h1>Welcome to nginx modified!</h1>
```

To this:

``` lumis
<h1>Welcome to nginx modified again!</h1>
```

Visit [http://localhost:3000](http://localhost:3000) in your browser again. You should see the updated welcome message:

![Docker nginx bind mount modified again](./images/docker-nginx-bind-mount-modified-again-6f542ddf0eda5bd7eefbfbf9714ec7ad.png)

This demonstrates that changes made to files in the bind mount directory on the host machine are immediately reflected inside the container.

Indeed, you can display the contents of the `index.html` file from inside the container again to confirm that the changes you made on the host machine are also visible from inside the container:

``` lumis
$> docker exec web cat /usr/share/nginx/html/index.html
```

You should see the modified title:

``` lumis
<h1>Welcome to nginx modified again!</h1>
```

📚

Note that a bind mount is not a copy. Instead, the directory on the host machine is directly mounted into the container as a traditional Unix mount, much like an external hard drive or network drive would be mounted. You are actually seeing the same directory from both the host machine and the container. This is magically handled for you by the Docker daemon using the `-v/--volume` option.

You can confirm this using the [`df` command you previously used to inspect disk usage when learning about Unix basics](/2026/course/402-unix-basics/#inspecting-volumes). If you run this command inside the container, you should see that the `/usr/share/nginx/html` directory is a separate mount:

``` lumis
$> docker exec web df -h
Filesystem            Size  Used Avail Use% Mounted on
overlay               911G  6.7G  858G   1% /
tmpfs                  64M     0   64M   0% /dev
shm                    64M     0   64M   0% /dev/shm
/dev/vda1             911G  6.7G  858G   1% /etc/hosts
/run/host_mark/Users  927G  684G  244G  74% /usr/share/nginx/html
tmpfs                 3.9G     0  3.9G   0% /proc/scsi
tmpfs                 3.9G     0  3.9G   0% /sys/firmware
```

Additionally, the indicated `Size`, `Used` and `Avail` values for the `/usr/share/nginx/html` mount should match those of your own host machine (at least on Unix systems).

Would you like to know more?

👍 Terrific!

📚 Always tell me more!

😵‍💫 Stop telling me more...

Now stop and remove the `web` container:

``` lumis
$> docker rm -f web
web
```

Confirm that the container is no longer running:

``` lumis
$> docker ps
CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES
```

Confirm that the container has been completely removed by listing all containers (including stopped ones):

``` lumis
$> docker ps -a
CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES
...
```

💎Tip

You might see containers from previous Docker experiments in the list, but the `web` container you just removed should no longer be there.

Visit [http://localhost:3000](http://localhost:3000) in your browser again. You should no longer be able to access the nginx server, since the container has been removed:

![Docker nginx connection refused](./images/docker-nginx-connection-refused-da139f29dc8a63eea8b3f1bb168d115c.png)

Re-run the `web` container with the same command as before, including the bind mount:

``` lumis
$> docker run -d --name web -p 3000:80 -v "$PWD:/usr/share/nginx/html" isolation-demo
```

Visit [http://localhost:3000](http://localhost:3000) in your browser again. You should still see the modified welcome message:

![Docker nginx bind mount modified again](./images/docker-nginx-bind-mount-modified-again-6f542ddf0eda5bd7eefbfbf9714ec7ad.png)

Great! You’ve learned a way to persist data beyond the lifetime of a container using bind mounts.

When you remove a container that has a bind mount, the thin writable layer of the container is deleted, as before, but the bind mount is separate from that layer. The data in the bind mount directory on the host machine remains intact.

This means that when you run a fresh new container with an empty thin writable layer, but with the same bind mount, the data in the bind mount directory is still there and accessible from the new container, since it exists on your host machine, independent of the container’s lifecycle.

Stop and remove the `web` container one last time before moving on:

``` lumis
$> docker rm -f web
web
```

### Using volumes[](#using-volumes)

A bind mount ties your container to a directory of the host machine, which you have to choose and look after. A [Docker volume](https://docs.docker.com/engine/storage/volumes/) is also stored outside of the container, but **Docker manages it for you**: you only give it a name.

Create a volume named `web-data`:

``` lumis
$> docker volume create web-data
web-data
```

You can list the volumes on your machine with `docker volume ls`:

``` lumis
$> docker volume ls
DRIVER    VOLUME NAME
local     web-data
...
```

💎Tip

You might see other volumes in the list, including some with a long hash for a name. Some images, like those of databases, ask Docker to create a volume whenever you run them without giving them one.

Run a new `web` container, and mount the volume where nginx serves its static files from:

``` lumis
$> docker run -d --name web -p 3000:80 -v web-data:/usr/share/nginx/html isolation-demo
```

It is the same `-v` (or `--volume`) option as before, but with the name of a volume instead of a path on the host machine (`<volume-name>:<container-path>`).

📚More information

You did not have to create the volume first. If there is no volume with that name, `docker run` creates it.

Visit [http://localhost:3000](http://localhost:3000) in your browser:

![Docker nginx](./images/docker-nginx-ede38348f5830fa2c89d1cc00b0ce34a.png)

This is nginx’s default welcome page, yet you have not put any file in the volume. When you mount an **empty volume** in a container, Docker first **copies the image’s files into it**: here, those in the `/usr/share/nginx/html` directory.

📚More information

Docker does not do this for bind mounts. If you mount an empty directory of your machine, the container sees an empty directory, and nginx has no page to serve: it responds with a `403 Forbidden` error.

Run a shell session inside the running `web` container, and edit the `index.html` file:

``` lumis
$> docker exec -it web /bin/bash
root@8d1f6a3c27be:/# nano /usr/share/nginx/html/index.html  # or vim
```

Modify this line:

``` lumis
<h1>Welcome to nginx!</h1>
```

To this:

``` lumis
<h1>Welcome to nginx in a volume!</h1>
```

Exit the container:

``` lumis
root@8d1f6a3c27be:/# exit
```

Visit [http://localhost:3000](http://localhost:3000) in your browser again. You should see the updated welcome message:

![Docker nginx volume modified](./images/dockerized-nginx-volume-storage-61aca02eaece3b01f3cc1cc32412eeb6.png)

Now stop and remove the `web` container, then run a new one with the same volume:

``` lumis
$> docker rm -f web
web

$> docker run -d --name web -p 3000:80 -v web-data:/usr/share/nginx/html isolation-demo
```

Visit [http://localhost:3000](http://localhost:3000) in your browser again. You should still see the modified welcome message:

![Docker nginx volume modified](./images/dockerized-nginx-volume-storage-61aca02eaece3b01f3cc1cc32412eeb6.png)

The thin writable layer of the first container was deleted with it, but the volume was not. **A volume exists independently of the containers that use it.**

#### Where is the data?[](#where-is-the-data)

Inspect the volume:

``` lumis
$> docker volume inspect web-data
[
    {
        "CreatedAt": "2026-12-07T10:07:00Z",
        "Driver": "local",
        "Labels": null,
        "Mountpoint": "/var/lib/docker/volumes/web-data/_data",
        "Name": "web-data",
        "Options": null,
        "Scope": "local"
    }
]
```

The `Mountpoint` is the directory where Docker stores the data of the volume. On a Linux server, it is a directory of the server, which only `root` can access. On macOS or Windows, you will not find it on your machine: it is in the virtual machine in which Docker Desktop runs your containers.

You do not need to go there yourself. You can see the files of a volume in the **Volumes** section of Docker Desktop:

![The files of the web-data volume in Docker Desktop](./images/docker-desktop-volume-storage-55b6fb28e716b64db3528738eda14bef.png)

#### Remove a volume[](#remove-a-volume)

Docker refuses to remove a volume as long as a container uses it:

``` lumis
$> docker volume rm web-data
Error response from daemon: remove web-data: volume is in use - [8d1f6a3c27be...]
```

Remove the container first, then the volume:

``` lumis
$> docker rm -f web
web

$> docker volume rm web-data
web-data
```

Removing a volume permanently deletes the data in it. Docker does not ask for confirmation.

### Bind mount or volume?[](#bind-mount-or-volume)

Both keep data outside of the container, so that it is still there when you replace the container with a new one:

|                        | Bind mount                                                                                                     | Volume                                               |
|:-----------------------|:---------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------|
| **Where is the data?** | In a directory of the host machine that you choose                                                             | In a place managed by Docker                         |
| **`-v` option**        | `-v <host-path>:<container-path>`                                                                              | `-v <volume-name>:<container-path>`                  |
| **Use it for**         | Files that you edit yourself, such as configuration                                                            | Data that the application writes, such as a database |
| **You have used it**   | To give its `locustfile.py` to [Locust](/2026/course/512-brewscale-deployment/#run-locust-with-docker-desktop) | In this demonstration                                |

You have already run a database in a container: the `guessit-db` container, when you [ran PostgreSQL with Docker Desktop](/2026/course/205-guessit/#run-postgresql-with-docker-desktop) on your computer. You were told not to delete that container, or you would lose your database with it. With a named volume, you could have deleted it and run a new one with the same data.

📚More information

The documentation of an image says where to mount a volume. For the `postgres` image, it is in the [`PGDATA` section of its page on the Docker Hub](https://hub.docker.com/_/postgres#pgdata). Starting with version 18, it is `/var/lib/postgresql`:

``` lumis
$> docker run -d --name db -e POSTGRES_PASSWORD=changeme -v db-data:/var/lib/postgresql postgres:18
```

## Conclusion[](#conclusion)

The processes of a container are isolated from the rest of the machine, and you choose what to open:

- **Network**: nothing outside of Docker can connect to a container, unless you **publish a port**. Containers can communicate with each other if they are in the same **network**, and on a network you create, they can find each other by name.
- **Files**: a container has its own files, which are deleted with it. To keep data, store it outside of the container, in a **bind mount** or a **volume**.

## Appendix: dev containers are not a sandbox[](#appendix-dev-containers-are-not-a-sandbox)

A [dev container](https://containers.dev) is a container you develop in. A file in the project describes the image and the tools to install in it, and an editor such as Visual Studio Code opens the project inside the container. Everyone who works on the project gets the same environment, without installing anything but Docker and the editor.

It is tempting to conclude that a dev container also protects your computer from the code you run in it: a library you do not know, or an AI agent. But a container is only as isolated as you leave it, and **to make a dev container convenient, the editor opens it for you**. This is what Visual Studio Code does by default:

- **Your files**: when you open a project of your computer in a dev container, its directory is a bind mount. Code in the container can modify or delete your real files, including a script that you later run outside of the container.
- **Your identity**: Visual Studio Code [shares your Git credentials](https://code.visualstudio.com/remote/advancedcontainers/sharing-git-credentials) with the container, as well as your [SSH agent](/2026/course/104-hello-ssh/#ssh-agent) if you are running one. Code in the container cannot read your private key, but it can use it to push to your repositories or to connect to your server.
- **Your editor**: part of Visual Studio Code runs in the container, and it can send commands to the part that runs on your computer. Security researchers have shown that a malicious extension in the container can use this to [open a terminal on your computer and run commands in it](https://blog.theredguild.org/leveraging-vscode-internals-to-escape-containers/).

Use dev containers to have the same environment as the rest of your team, not to run code that you do not trust.

[Back to top](#top)
