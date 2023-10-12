# Israel's Ops Readings
## Reading 7

### Why it matters?
This Module matters because it's important to protect Data with extreme security especially at corporate level and learning how to make sure you using secure networks keeps you safe from data breaching, specially if people work from home.

### SSH Protocol
1. What is the Secure Shell (SSH) Protocol?
its a software package that enables secure system administration and file transfers over insecure networks.For secure remote login from one computer to another. strong authentication, and it protects communications security and integrity with strong encryption.

2. What are the typical uses of the SSH protocol?
- secure access for users and automates processes.
- interactive and automated file transfers
- giving remote commands
- managing network infrastructure and other mission-critical system components.

3. How does the SSH protocol work?
In The client server model, meaning the connection is made by the SSH client connecting to the SSH server. Uses public key cryptography to verify the SSH server. After setup SSH uses strong symmetric encryption and hashing algorithms making sure the data between client and server is private.

4. How is the data kept safe when transmitted between the SSH client and server?
Data that is transmitted is encrypted. during negotiation the client and server agree on the symmetric encryption algorithm to be used and make the key that will be used. SSH includes a mechanism that ensures integrity of the transmitted data by using strong algorithm.

5. What is SFTP?
Secure file transfer protocol over SSH protocol. supports full security and authentication functionality of SSH. protects password sniffing and man in the middle attacks. Authenticates both server and user.

### What is RDP? And how to use it
1. What is Windows Remote Desktop Connection?
Tool that makes it able to connect to a remote PC or server over the internet or on a local network, having full access.

2. What is RDP?
allows remote users to see and use windows in another location. key and mouse are shared allowing it to use it as if you were there. need RDP server and RDP client.

3. What is the RDP port number?
RDP operates over TCP port 3389

### Analogy
This lab teaches us about the importance of network connectivity and keeping data safe by using apps and software  used by servers and the client.

## Things I want to know more about
- Can data be breached at this point? if so how? is it ever safe?

### sources:
- https://www.ssh.com/academy/ssh/protocol
- https://www.comparitech.com/net-admin/what-is-rdp/


