# The Image Gallery

A demonstration of a security flaw, performed in class by one volunteer while the others follow along. If you are not the volunteer, you do not need to do anything on this page (unless you wish to reproduce the demonstration).

On this page Table of contents

- [📜 Legend](#legend)
- [❗ Get your public SSH key](#get-your-public-ssh-key)
- [❗ Launch a virtual server](#launch-a-virtual-server)
- [❗ Set up the image gallery application](#set-up-the-image-gallery-application)

## 📜 Legend

Parts of this exercise are annotated with the following icons:

- ❗ A task you MUST perform to complete the exercise
- ❓ Optional step that you may perform to make sure that everything is working correctly, or to set up additional tools that are not required but can help you, or optional extra exercises to explore the topic further
- 👾 Advanced tips on how to go further (or challenges!)
- 🏁 The end of the exercise
- 🏛️ The architecture of the software you ran or deployed during this exercise
- 💥 Troubleshooting tips: how to fix common problems you might encounter

## ❗ Get your public SSH key[](#get-your-public-ssh-key)

You can display your public SSH key in your terminal with the following command:

``` lumis
$> cat ~/.ssh/id_ed25519.pub
```

You should copy the output of this command. You will need it later.

## ❗ Launch a virtual server[](#launch-a-virtual-server)

You will launch a virtual server to deploy the vulnerable application.

- Access the [Azure portal](https://portal.azure.com) and go to the **Virtual machines** section:

  ![Azure Portal](./images/azure-portal-61b07742514d046d42f168e3c82b9521.png)

- Create a new virtual machine with these settings, then go to the **Disks** settings:

  ![Gallery virtual machine](./images/ex-gallery-azure-f568e8b9aa55f3fff83e275853b743d9.png)

- Keep the default **Disks** settings.

  Go to the **Networking** settings:

  ![Azure: go to the networking settings](./images/azure-vm-go-to-networking-7094f11fb283e22db89d20fef21b15d2.png)

- In the **Networking** settings:

  - Make sure inbound ports 22 (SSH) and 80 (HTTP) are open.
  - Enable the option to automatically **Delete public IP and NIC when VM is deleted**.

  ![Gallery virtual machine](./images/ex-gallery-azure-networking-9e7249ff35957dd6c6c93d99798bb918.png)

- Create the VM.

## ❗ Set up the image gallery application[](#set-up-the-image-gallery-application)

Follow the [instructions in this repository](https://github.com/ArchiDep/vulnerable-image-gallery).

Warning

Be sure to do this on the gallery server you just launched, not on your main cloud server.

You can connect to it with `ssh gallery@W.X.Y.Z` (where `W.X.Y.Z` is the IP address of the server, which you can find in the Azure portal).

[Back to top](#top)
