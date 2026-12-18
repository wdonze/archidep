# Platform-as-a-Service (PaaS)

Learn to deploy web applications on Platform-as-a-Service (PaaS) cloud application platforms such as [GitHub Pages](https://pages.github.com), [Netlify](https://www.netlify.com) and [Render](https://render.com).

On this page Table of contents

- [What is PaaS?](#what-is-paas)
  - [Cloud service models](#cloud-service-models)
  - [Infrastructure as a Service (IaaS)](#infrastructure-as-a-service-iaas)
  - [Platform as a Service (PaaS)](#platform-as-a-service-paas)
  - [How does a PaaS platform work?](#how-does-a-paas-platform-work)
  - [Is it magic?](#is-it-magic)
  - [How do I use a PaaS platform?](#how-do-i-use-a-paas-platform)

**You will need**

- [Git](https://git-scm.com)
- A free [GitHub](https://github.com) account

**Recommended reading**

- [Command line](/2026/course/101-command-line/)
- [Git](/2026/course/201-git/), [Git branching](/2026/course/201-git/slides/), [Collaborating with Git](/2026/course/203-git-collaborating/), [Git hooks](/2026/course/601-git-hooks/)

## What is PaaS?[](#what-is-paas)

**Platform-as-a-Service (PaaS)** is a **cloud deployment** service model where the developer deploys applications without the complexity of building and maintaing the infrastructure.

[Heroku](https://www.heroku.com/home), one of the first cloud platforms, has been in development since June 2007, when it supported only the Ruby programming language, but now supports Java, **Node.js**, Scala, Clojure, Python, PHP, and Go. Today there are many alternatives such as [Netlify](https://www.netlify.com), [Fly](https://fly.io) or [Render](https://render.com).

### Cloud service models[](#cloud-service-models)

Cloud-computing providers offer their services according to **different models**, some of which are listed below:

| Service models                                                                 | What they provide         | Examples                                 |
|:-------------------------------------------------------------------------------|:--------------------------|:-----------------------------------------|
| [Infrastructure as a Service](https://en.wikipedia.org/wiki/Cloud_computing)   | Servers, virtual machines | Amazon EC2, Azure (Microsoft), Rackspace |
| [*Platform as a Service*](https://en.wikipedia.org/wiki/Platform_as_a_service) | *Runtime environments*    | Heroku, OpenShift, Netlify, Fly, Render  |
| [Software as a Service](https://en.wikipedia.org/wiki/Software_as_a_service)   | Online services           | Gmail                                    |
| [Functions as a Service](https://en.wikipedia.org/wiki/Function_as_a_Service)  | Serverless environments   | Amazon Lambda, OpenWhisk (IBM)           |

### Infrastructure as a Service (IaaS)[](#infrastructure-as-a-service-iaas)

With traditional cloud providers, you have to **set up, maintain and operate** the **infrastructure** on which your applications are run:

![Infrastructure-as-a-Service (IaaS)](./images/iaas-11272bc70b4278d90cf8719d066d7337.png)

You’ll often need a professional **system administrator** to do that for sizable projects.

### Platform as a Service (PaaS)[](#platform-as-a-service-paas)

The goal of PaaS platforms is to get **straight to building applications**.

![Platform-as-a-Service (PaaS)](./images/paas-c66f3a544ca9fa01067a4d2911454f05.png)

- Higher-level programming
- Reduced complexity
- Effective deployment with built-in infrastructure
- Easier maintenance
- Scaling

It’s also a part of the [DevOps](https://en.wikipedia.org/wiki/DevOps) movement where software **dev**elopers increasingly step into the world of **op**eration**s** and vice-versa.

### How does a PaaS platform work?[](#how-does-a-paas-platform-work)

PaaS platforms usually run your applications inside **containers** on a fully **managed runtime environment**.

As a developer, you will deploy your **code** written with your favorite programming language and framework to a **build system** which automatically performs the necessary steps to build and deploy your application.

The various other components required to run and deploy your applications, such as the **database** and **reverse proxy** are installed and configured for you. The **system and language** stacks are **monitored, patched, and upgraded**, so it’s always ready and up-to-date.

### Is it magic?[](#is-it-magic)

A PaaS platform will often assume you are following the **conventions** of the language or framework you’re using. For example, when deploying a Node.js application, many PaaS platforms assume:

- You are using npm, the Node.js Package Manager, and have a `package.json` file.
- The dependencies for your application can be installed by executing `npm install`.
- Your application can be run by executing `npm start`.

Similar conventions exist for each language supported by Heroku (e.g. using Maven for Java, Composer for PHP, Bundler for Ruby).

As for automation, new versions of your application will be **automatically deployed every time you push your latest commits**: either to a Git remote on the platform itself, or to GitHub, which notifies the platform with a webhook. These are the [two ways of deploying with a push](/2026/course/601-git-hooks/#deploying-with-a-push) that you have already seen.

### How do I use a PaaS platform?[](#how-do-i-use-a-paas-platform)

You will usually **deploy by pushing your commits to a remote Git repository**, hosted either directly on the PaaS platform you are using, or on GitHub (or your favorite hosting service) if the PaaS platform supports it.

Many PaaS platforms offer **free plans with restrictions**. For example, Render lets you use one free PostgreSQL database for 90 days. You can of course whip out your credit card and pay to use it longer, or to have more storage/power/etc.

When you need to **configure your application**, PaaS platforms will usually allow you to define [environment variables](https://en.wikipedia.org/wiki/Environment_variable) through a web interface. These variables will be provided to your application when it is deployed.

Some PaaS platforms provide **command line tools** to help make and manage your deployments. For example, there is the [Heroku CLI](https://devcenter.heroku.com/articles/heroku-cli) and the [Netlify CLI](https://docs.netlify.com/cli/get-started/).

[Back to top](#top)
