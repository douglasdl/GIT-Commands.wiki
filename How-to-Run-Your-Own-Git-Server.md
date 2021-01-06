# Server Setup
Get Updates and Install Git on your server machine.  
`sudo apt update && sudo apt install git`

Create the git user  
`sudo useradd -r -m -U -d /home/git -s /bin/bash git`

Change the current user to 'git'.  
`sudo su - git`

Change the user password (if you want)  
`sudo passwd username`

Create the directory '.ssh' and set the permissions to '0700'.  
`mkdir -p ~/.ssh && chmod 0700 ~/.ssh`

Create a file for the authorized keys and set the permissions to '0600'.  
`touch ~/.ssh/authorized_keys && chmod 0600 ~/.ssh/authorized_keys`


# Create a Repository

Create a new Repository on your server  
`git init --bare ~/projectname.git`


# Configure your Local Git Repository

Show your public key on Linux (if you have)  
`cat ~/.ssh/id_rsa.pub`

Show your public key on Windows (if you have)  
`type C:\Users\USERNAME\.ssh\id_rsa.pub`

Copy your public key to clipboard on Windows (if you have)  
`type  C:\Users\USERNAME\.ssh\id_rsa.pub | clip`

Create a public key (if you don't have)  
`ssh-keygen -t rsa -b 4096 -C "your_email@domain.com"`

Copy your public key from local client to remote server (Windows -> Linux)  
`type $env:USERPROFILE\.ssh\id_rsa.pub | remote_username@server_ip_address "cat >> .ssh/authorized_keys"`

Copy your public key from local client to remote server (Linux -> Linux)  
`ssh-copy-id remote_username@server_ip_address`


