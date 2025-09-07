# Generating a Public and Private Key Pair
Public/private key pairs allow for encrypted communication between devices on an insecure line. If you are interested in learning about the theory behind this method, you can find Whitfield Diffie and Martin E. Hellman's paper at cs.jhu.edu.

To generate a key pair, use the following command:
```shell
ssh-keygen -t rsa -b 2048 -C "your_email@conestogac.on.ca"
```
This command will ask you to add an optional password to your private key file. I encourage you to do so. It will then create two files: one with a `.pub` extension and one extensionless. The `.pub` file is your public key and can be opened with any text editor (Windows may try to open it with Publisher, which will not work). This public key can be freely distributed on insecure channels and will allow others to encrypt messages that only you can decrypt using your private key.

# SSHing into the Server
To SSH into the server, you first need to generate a key pair and give the public key to an active server admin. Once your key has been added to the server, you can SSH into it using `ssh -i /path/to/private/key yourUsername@serverIP`.

> [!NOTE] Dev Server Access
> Devs hopefully won't need to access the server directly. If you are granted access to the server, then you will be given a custom user account that will have your first name as the username.