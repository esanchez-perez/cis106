## What is a web server? (In the context of software Ex. Apache)
A webserver is a software that looks for HTTP or HTTPS request from clients. After listening to the request, it will then send back web pages, files, or any error messages. The browser will perform a DNS lookup, turning a domain name to an IP address. It will then open a connection and sends an HTTP request. After the request, it will send the resources that was asked for or 404 if it won't find anything.
![img](webserver.png)


## What are some different web server applications? Include definitions, project’s website/where to download it, which operating system is available for and its latest version.
- Caddy : is open-source webserver and reverse proxy written in Go. It is best known for enabling HTTPS automatically by default. The operating softwares that run on is Linux, Windows, macOS, and BSD systems.
Caddyserver: https://caddyserver.com/


![img](caddyserver.jpeg)


- Microsoft IIS : is a windows web server used to host websites, web applications, APIs, and services over the internet or private intranet. It will listen for request from browsers, clients, and then will route them to files or app sending back the response. Microsoft IIS host websites and web apps, does file and media transfers, and runs APIs including web services. It can only run on Microsoft Windows. 
Microsoft IIS: https://www.iis.net/
- Apache HTTP Server: It is an open-source web server for modern operating systems and is reliable and fast. It accepts incoming HTTP/HTTPS requests from web browsers and delivers web pages, images, and application data back to users. It also does virtual hosting, directory-level configuration, and does Multi-Processing Modules. The operating systems that Apache runs on Linux, macOS, and Microsoft windows.
Apache HTTP Server: https://httpd.apache.org/

![img](apachehttp.png)


## What is virtualization?
Virtualization uses software to create a simulation of a physical computer and its resources such as servers, networks, storage, and operating systems. 
## What is virtualbox?
Oracle VirtualBox is an open-source, free virtualization software that lets users run different OS systems inside virtual machines, on single computer at the same time.


![img](virtualbox.png)


## What is a virtual machine?
Virtual machines are software-based computers that will run their own OS and applications in its separate space. It behaves as a standalone computer that runs inside a physical computer using some of it's resources. Able to save the virtual machine in its current state and can roll back changes if it breaks or need to go back.
## In the context of virtualization, what does host machine and guest machine mean?
Host machine is the physical computer or server that is running the virtualization software and supply real hardware resources to the guest machine(which is the virtual machine). Guest machine is the virtual machine who is running the software-simulated computer. It works on the top of the physical hardware using a hypervisor.
## What is Debian?
**Debian** is an open-source operating system that is free and maintained by a community of volunteer developers worldwide. **Debian** is one of the oldest actively maintained Linux distributions.
![img](debian.png)
## What is a firewall?
A **firewall** is a network security system that controls and monitors any incoming or outgoing network traffic based on set security rules. It can also act as a barrier between an untrusted and trusted network. It will block any suspicious or unauthorized traffic.
## What is SSH?
Secure Shell is cryptographic network protocol that will allow two computers to communicate and share data securely over a network that is not secure, that often being the internet. SSH is commonly used by remote server management, secure file transfers, and Post forwarding.
![img](ssh.jpeg)
## What is an IP Address?
An IP address is a way to identify a device on a network so other devices can find it and communicate exchanging data with it. It is a unique numerical label that is assigned to a device on a network. 
## What is a network mask?
A network mask is a number that 32-bits which is paired with an IPv4 address that split it into two parts. Beginning with the network and host portion. Network mask does a Binary split which uses 1s and 0s to mark the portion of the host. It can also define the network size using bits sets to find how many host addresses fit in the subnet. 
## What is a port? (in the context of networking/computers)
A port is a virtual endpoint that is software-based that the operating system uses to sort any incoming or outgoing network traffic to the correct service or application. 
## What is port forwarding?
Port forwarding is a firewall or a router that is set to send any traffic coming in on a specific port number to a specific device on a local network.
## What is localhost? (in the context of networking/computers)
Localhost is a hostname that is reserved and points back to the exact device that is being used always. It is referred as a "loopback" connection so the traffic never leaves the device/machine.
## What does this ip address represent 127.0.0.1?
The IP address represents the "loopback" connection that the localhost does. This address points back to original device, so any traffic that is sent will remain inside the OS and doesn't leave the device. 
## What is Git?
Git is an open-source that is free that control systems that is used to track changes in files. Git distributes copies meaning that the developer has a copy of the project and the history on their own device. It has a feature called commits that record snapshots of the project through specific points.
## What is GitHub?
Github is a developer platform that is cloud-based for storing, tracking, and able to collaborate on software using Git. It is owned by Microsoft and hosts hundreds of millions of repositories. Users can post their project folders that may contain code, documents, data, or any changes made.
![img](github.png)
