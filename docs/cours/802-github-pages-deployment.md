# Deploy static sites to GitHub Pages

The goal of this exercise is to deploy a **static website** (only HTML, JavaScript and CSS) on [GitHub Pages](https://pages.github.com), a static site hosting service, instead of your own server in the Infrastructure-as-a-Service (IaaS) Microsoft Azure Web Services cloud.

On this page Table of contents

- [📜 Legend](#legend)
- [❗ Fork the clock project](#fork-the-clock-project)
- [❗ Configure GitHub Pages](#configure-github-pages)
  - [❗ What else?](#what-else)
- [❗ Make a change to test the automated deployment](#make-a-change-to-test-the-automated-deployment)
- [🏁 What have I done?](#what-have-i-done)

## 📜 Legend

Parts of this exercise are annotated with the following icons:

- ❗ A task you MUST perform to complete the exercise
- ❓ Optional step that you may perform to make sure that everything is working correctly, or to set up additional tools that are not required but can help you, or optional extra exercises to explore the topic further
- 👾 Advanced tips on how to go further (or challenges!)
- 🏁 The end of the exercise
- 🏛️ The architecture of the software you ran or deployed during this exercise
- 💥 Troubleshooting tips: how to fix common problems you might encounter

## ❗ Fork the clock project[](#fork-the-clock-project)

Fork the [static clock website repository](https://github.com/ArchiDep/static-clock-website):

![Fork the static clock repository](./images/github-pages-fork-8f22622b0543546b316dbb5d35d4352f.png)

![Fork the static clock repository](./images/github-pages-fork-2-54af6421f94a0e9be5bd3b0b280b89f3.png)

Once that is done, you should have your own copy of the clock repository under your GitHub username:

![Your fork of the static clock repository](./images/github-pages-forked-69aa5647081b14f2d9926168ffbf87c3.png)

## ❗ Configure GitHub Pages[](#configure-github-pages)

Go to the **Pages Settings** and configure GitHub Pages to deploy the **root of the `main` branch**:

![Configure GitHub Pages](./images/github-pages-configure-3e1c5056a34c1de209838ef799671c1c.png)

Save the changes.

### ❗ What else?[](#what-else)

You’re done! It’s as simple as that.

You should be able to access your deployed static website at https://JohnDoe.github.io/static-clock-website (replacing `JohnDoe` with your GitHub username).

💎Tip

It may take a couple of minutes for the site to become available.

## ❗ Make a change to test the automated deployment[](#make-a-change-to-test-the-automated-deployment)

If you push a new commit to your repository (or make one on GitHub), you can see that the new version will be automatically deployed!

💎Tip

It can take a couple of minutes for new commits to be deployed by GitHub Pages.

## 🏁 What have I done?[](#what-have-i-done)

In this exercise, you have deployed a static website to GitHub Pages, a static site hosting service and a type of PaaS platform, using nothing but the web interface provided by GitHub. You did not have to do any of the following:

- Hosting
- Reverse proxying
- TLS encryption
- Automated deployments
- Domain name

GitHub Pages is **free** for public repositories. Read [their documentation](https://docs.github.com/en/pages/getting-started-with-github-pages/about-github-pages) for more information.

[Back to top](#top)
