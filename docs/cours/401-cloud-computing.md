# Cloud Computing

Learn what cloud computing is, the common service models available today, and where the Linux operating system your cloud server runs comes from.

On this page Table of contents

- [Presentation](#presentation)
- [The client-server model](#the-client-server-model)
  - [Servers, servers everywhere…](#servers-servers-everywhere)
- [Service models](#service-models)
- [Appendix: cloud deployment models](#appendix-cloud-deployment-models)
  - [Private and public clouds](#private-and-public-clouds)
  - [Hybrid clouds](#hybrid-clouds)
  - [Distributed clouds](#distributed-clouds)

## Presentation

[](/2026/course/401-cloud-computing/slides/?show-notes=true) [](/2026/course/401-cloud-computing/slides/)

## The client-server model[](#the-client-server-model)

The [client-server model](https://en.wikipedia.org/wiki/Client%E2%80%93server_model) is one of the main ways distributed and networked computer systems are organized today. In this model, **servers** share their resources with **clients**, who **request a server’s content or services**.

![Client-server model](images/client-server-f96539cd0461a528c38168d940069ebb.jpg)

The communication is not only one way. In modern web applications, servers may also **push data to their clients**.

### Servers, servers everywhere…[](#servers-servers-everywhere)

![File server](images/file-server-0d3d7fb5dc973c49ff53c4d968733582.png)

![Database server](images/db-server-e29ea3b9de4d9bce690c7c3189ed7e9d.png)

![Web server](images/web-server-1366030de7b989ab51ecd9c8a9a82f4f.png)

A server can provide many different kinds of content or services:

- A [**file server**](https://en.wikipedia.org/wiki/File_server) provides shared disk access accessible over the network (using protocols such as [FTP](https://en.wikipedia.org/wiki/File_Transfer_Protocol) or [AFP](https://en.wikipedia.org/wiki/Apple_Filing_Protocol)), to store files such as text, image, sound or video.
- A [**database server**](https://en.wikipedia.org/wiki/Database_server) houses an application that provides database services to other computer programs.
- A [**web server**](https://en.wikipedia.org/wiki/Web_server) can serve contents over the Internet (using [HTTP](https://en.wikipedia.org/wiki/HTTP)).

These are just a few examples. There are many [types of servers](https://en.wikipedia.org/wiki/Server_(computing)#Purpose) depending on the scenario and the resources you want to provide. One computer may fulfill one or several of these roles.

## Service models[](#service-models)

Cloud providers offer their resources at different levels of abstraction. These are some of the most common service models:

| Model                       | Acronym | What is provided                                            | Examples                                                                                                                                                                       |
|:----------------------------|:--------|:------------------------------------------------------------|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Infrastructure as a Service | `IaaS`  | Virtual machines, servers, storage, load balancers, network | [Amazon Web Services](https://aws.amazon.com), [Google Cloud](https://cloud.google.com), [Microsoft Azure](https://azure.microsoft.com)                                        |
| Platform as a Service       | `PaaS`  | Execution runtime, database, web server, development tools  | [Cloud Foundry](https://www.cloudfoundry.org), [Heroku](https://www.heroku.com), [OpenShift](https://www.openshift.com), [Render](https://render.com)                          |
| Function as a Service       | `FaaS`  | Event-based hosting of individual functions                 | [AWS Lambda](https://aws.amazon.com/lambda/), [Azure Functions](https://azure.microsoft.com/en-us/services/functions/), [Cloud Functions](https://cloud.google.com/functions/) |
| Software as a Service       | `SaaS`  | Web applications such as CMS, email, games                  | [Dropbox](https://www.dropbox.com), [Gmail](https://www.google.com/gmail/), [Slack](https://slack.com), [WordPress](https://wordpress.com)                                     |

## Appendix: cloud deployment models[](#appendix-cloud-deployment-models)

This appendix describes who a cloud is operated for, and by whom.

### Private and public clouds[](#private-and-public-clouds)

![](images/private-cloud-9ea145bde5a32bf00ba11e545277fa5f.png)

Cloud infrastructure operated solely for a single organization

![](images/public-cloud-04ec0173823ecd77d7d06cf73470ec5c.png)

Cloud services open for public use, provided over the Internet

A **private cloud** is cloud infrastructure operated solely **for a single organization**, managed and hosted internally or by a third party. These clouds are very capital-intensive (they require physical space, hardware, etc) but are usually more customizable and secure.

**Providers:** Microsoft, IBM, Dell, VMWare, HP, Cisco, Red Hat

A **public cloud** provides cloud services **open for public use**, over the Internet.

Infrastructure is often shared through virtualization. Security guarantees are not as strong. However, costs are low and the solution is highly flexible.

**Platforms:** [Amazon Web Services](https://aws.amazon.com), [Google Cloud Platform](https://cloud.google.com), [Microsoft Azure](https://azure.microsoft.com)

### Hybrid clouds[](#hybrid-clouds)

![Hybrid cloud](images/hybrid-cloud-c858d4b0925cf8af24b649070c76e6fc.png)

There are also **hybrid clouds** composed of two or more clouds bound together to benefit from the advantages of multiple deployment models. For example, a platform may store sensitive data on a private cloud, but connect to other applications on a public cloud for greater flexibility.

### Distributed clouds[](#distributed-clouds)

![SETI@home](images/seti-b4de481f132a09d5292ff9b32d94bb5a.gif)

There also are a few [other deployment models](https://en.wikipedia.org/wiki/Cloud_computing#Others), for example **distributed clouds** where computing power can be provided by volunteers donating the idle processing resources of their computers.

For example, [SETI@home](https://en.wikipedia.org/wiki/SETI@home) uses volunteers’ computers to analyze radio signals with the aim of searching for signs of extraterrestrial intelligence. Also see [Science United](https://scienceunited.org) for more recent projects.

[Back to top](#top)
