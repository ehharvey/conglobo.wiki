My idea is to create a service for people to recycle their old computers. The service burns an ISO to a flash drive, which the person can plug in and boot off of their old computer.

The old computer would then connect to the service. The user can then login to the service and manage their old computer from there. The user can click on things to install on the old computer. For example, a user could select to host WordPress, and the old computer would automatically install and launch that.

The user would also probably want to access the WordPress site after it installs. They can do so by installing a VPN client (which our service would provide). If the user owns a website domain and adds it to CloudFlare, the user could also host the WordPress site on their domain so that anyone can access it (w/o needing to install a VPN client).

**^^ NOTE**: We could probably circumvent any need for a VPN by rendering WordPress inside our own website service. We could use something like an [iframe](https://www.tutorialrepublic.com/html-tutorial/html-iframes.php).

I was aiming for this idea to target the goal 9 (specifically about infrastructure). It can also target 12, since one of my motivations was providing a way to reuse old machines (I noticed that the college throws away a ton). We can also target goal 10, since the service essentially lets users build a private cloud, which could be useful for small businesses. Lastly, we can target goal 4 if we create educational applications, like ones that demonstrate software vulnerabilities. I think this kind of system would be super helpful for CS students not interested in infrastructure or DevOps; the system will basically automate these things, so CS students can use it for doing ML stuff easily, for example.

In terms of the tech stack, I'm thinking we would use:
- Flutter (for the web app)
- Kubernetes (this is how the old computer would run applications)
- NetMaker or TailScale (these are VPN-like services)
- CloudFlare (if the user has their own domain)
- Ansible/Terraform (config management)
- Google Cloud (maybe some VMs, data storage like SQL, etc.)