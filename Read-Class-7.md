[SSH Protocol](https://www.ssh.com/ssh/protocol/)
***

### 1.What is the Secure Shell (SSH) Protocol?
- The SSH is a secure network protocol used to remotely access and manage network devices. It provides encrypted communication and authentication.
### 2.What are the typical uses of the SSH protocol?
- Typically it's used to log into servers, configure network devices and securely forward TCP/IP connections remotly.

### 3.How does the SSH protocol work?
- First the client initiates a connection to the server and sends a public key for authentication. 
- The server checks the public key against its own list of authorized keys and sends back an encrypted session key.
-  The client decrypts the session key using its own private key and uses the session key to encrypt all communications with the server for the session.
> **_SSH can also use a password-based authentication method, in which the client sends the password to the server for verification_**

### 4.How is the data kept safe when transmitted between the SSH client and server?
- SSH connection uses a combination of encryption, authentication, and key exchange that ensures the data is secure and only accessible by the intended parties.

### 5.What is SFTP?
- SFTP is a secure and more advanced version of FTP, that allows you to transfer files between computers securely over a network using the SSH protocol.