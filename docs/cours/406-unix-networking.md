# Unix Networking

Learn the basics of Unix networking and how to make TCP connections.

On this page Table of contents

- [Presentation](#presentation)
- [Useful commands](#useful-commands)
  - [The `ip` command](#the-ip-command)
  - [The `ping` command](#the-ping-command)
  - [The `ss` command](#the-ss-command)
  - [The `nc` command](#the-nc-command)
- [References](#references)

## Presentation

[](/2026/course/406-unix-networking/slides/?show-notes=true) [](/2026/course/406-unix-networking/slides/)

**You will need**

- A Unix CLI
- An Ubuntu server with a public IP address to connect to

**Recommended reading**

- [Unix Basics](/2026/course/402-unix-basics/)

## Useful commands[](#useful-commands)

Useful commands for unix networking

### The `ip` command[](#the-ip-command)

The [**`ip`** command](https://man7.org/linux/man-pages/man8/ip.8.html) is used to manipulate and display IP network information:

``` lumis
$> ip address
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue ...
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet `127.0.0.1`/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 `::1`/128 scope host
       valid_lft forever preferred_lft forever
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 9001 ...
    link/ether 06:5f:44:85:36:92 brd ff:ff:ff:ff:ff:ff
    inet `172.31.39.219`/20 brd 172.31.47.255 scope global dynamic eth0
       valid_lft 2665sec preferred_lft 2665sec
    inet6 `fe80::45f:44ff:fe85:3692`/64 scope link
       valid_lft forever preferred_lft forever
```

In this sample output, there are **two network interfaces**:

- The [virtual **lo**opback interface](https://en.wikipedia.org/wiki/Loopback#Virtual_loopback_interface) (`lo`) through which applications can communicate on the computer itself without actually hitting the network
- A physical **Eth**ernet interface (`eth0`) which has the private IP address `172.31.39.219` (i.e. the computer’s address in its local network)

### The `ping` command[](#the-ping-command)

The [`ping` command](https://en.wikipedia.org/wiki/Ping_(networking_utility)) tests the reachability of a host on an IP network. It measures the **r**ound-**t**rip **t**ime (`rtt`) for messages sent to a computer and echoed back. The name comes from [active sonar](https://en.wikipedia.org/wiki/Sonar#Active_sonar) terminology that sends a pulse of sound and listens for the echo to detect objects under water.

It uses the [**I**nternet **C**ontrol **M**essage **P**rotocol (ICMP)](https://en.wikipedia.org/wiki/Internet_Control_Message_Protocol), a **network layer** protocol (OSI layer 3).

``` lumis
$> ping -c 1 google.com
PING google.com (172.217.21.238) 56(84) bytes of data.
64 bytes from 172.217.21.238: icmp_seq=1 ttl=53 time=1.12 ms

--- google.com ping statistics ---
1 packets transmitted, 1 received, 0% packet loss, time 0ms
rtt min/avg/max/mdev = 1.125/1.125/1.125/0.000 ms
```

In this example, you can see that the domain name `google.com` was translated to the public IP address `172.217.21.238` by the Domain Name System, and that the round-trip to that computer took about 1.12 milliseconds.

💎Tip

The `-c 1` (or **c**ount) option tells ping to send only one ping. Remove it to keep pinging once per second.

### The `ss` command[](#the-ss-command)

The [**s**ocket **s**tatistics (`ss`) command](http://man7.org/linux/man-pages/man8/ss.8.html) (or the older `netstat` command) displays information about the open [**network sockets**](https://en.wikipedia.org/wiki/Network_socket) on the computer.

A **socket** is the software representation of a network communication’s endpoint. For a TCP connection in an IP network, it corresponds to a connection made on an IP address and port number.

``` lumis
$> sudo ss -tlpn
State   Recv-Q  Send-Q  Local Address:Port  Peer Address:Port  Process
LISTEN  0       80          127.0.0.1:3306       0.0.0.0:*     mysqld...
LISTEN  0       128     127.0.0.53%lo:53         0.0.0.0:*     systemd-resolve...
LISTEN  0       128           0.0.0.0:22         0.0.0.0:*     sshd...
LISTEN  0       128              [::]:22            [::]:*     sshd...
```

The above command lists the processes listening for TCP connections. In this example, we can see that there is a MySQL database listening on port 3306, a DNS resolver on port 53, and an SSH server on port 22.

📚More information

On some systems, you may need to add the `-e` (**e**xtended) option to display process information. You can remove the `-n` (or `--numeric`) option to see service names (e.g. `ssh` instead of `22`). The other options are `-t` for **T**CP, `-l` to only display listening sockets, and `-p` to show the **p**rocesses.

### The `nc` command[](#the-nc-command)

The [**n**et**c**at (`nc`) command](https://en.wikipedia.org/wiki/Netcat) can read from and write to network connections using TCP or UDP.

``` lumis
$> nc -zv -w 2 google.com 80
Connection to google.com 80 port [tcp/http] succeeded!
$> nc -zv -w 2 google.com 81
nc: connect to google.com port 81 (tcp) timed out: Operation now in progress
nc: connect to google.com port 81 (tcp) failed: Network is unreachable
$> nc -zv -w 2 google.com 443
Connection to google.com 443 port [tcp/http] succeeded!
```

For example, the above two commands check whether ports 80, 81 and 443 are open on the computer reached by resolving the domain name `google.com`.

📚More information

The `-z` (**z**ero bytes) option tells netcat to close the connection as soon as it opens, the `-v` option enables more **v**erbose output, and the `-w 2` tels netcat to **w**ait at most 2 seconds before giving up.

## References[](#references)

- [Internet Protocol](https://en.wikipedia.org/wiki/Internet_Protocol)
  - [IP address](https://en.wikipedia.org/wiki/IP_address)
    - [IPv4](https://en.wikipedia.org/wiki/IPv4) & [IPv6](https://en.wikipedia.org/wiki/IPv6)
    - [Subnetworks](https://en.wikipedia.org/wiki/Subnetwork)
    - [Network Address Translation (NAT)](https://en.wikipedia.org/wiki/Network_address_translation)
  - [Ports](https://en.wikipedia.org/wiki/Port_(computer_networking))
    - [List of TCP and UDP port numbers](https://en.wikipedia.org/wiki/List_of_TCP_and_UDP_port_numbers)
- [Ops School Curriculum](http://www.opsschool.org)
  - [Networking 101](http://www.opsschool.org/networking_101.html)
  - [Networking 202](http://www.opsschool.org/networking_201.html)
- [Unix Networking Basics for the Beginner](https://www.networkworld.com/article/2693416/unix-networking-basics-for-the-beginner.html)
- [Unix Top Networking Commands and What They Tell You](https://www.networkworld.com/article/2697039/unix-top-networking-commands-and-what-they-tell-you.html)
- [What happens when you type google.com into your browser and press enter?](https://github.com/alex/what-happens-when)

[Back to top](#top)
