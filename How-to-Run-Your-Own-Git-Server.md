# Server Setup
Get Updates and Install Git on your server machine.
</br>
`sudo apt update && sudo apt install git`

Create the git user
</br>
`sudo useradd -r -m -U -d /home/git -s /bin/bash git`

Change the current user to 'git'.
</br>
`sudo su - git`

Create the directory '.ssh' and set the permissions to '0700'.
</br>
`mkdir -p ~/.ssh && chmod 0700 ~/.ssh`

Create a file for the authorized keys and set the permissions to '0600'.
</br>
`touch ~/.ssh/authorized_keys && chmod 0600 ~/.ssh/authorized_keys`


# Create a Repository

Create a new Repository on your server
</br>
`git init --bare ~/projectname.git`


# Configure your Local Git Repository

Show your public key (if you have)
</br>
`cat ~/.ssh/id_rsa.pub`

Create a public key (if you don't have)
</br>
`ssh-keygen -t rsa -b 4096 -C "your_email@domain.com"`

Copy your public key from local client to remote server (Windows -> Linux)
</br>
`type $env:USERPROFILE\.ssh\id_rsa.pub | remote_username@server_ip_address "cat >> .ssh/authorized_keys"`

Copy your public key from local client to remote server (Linux -> Linux)
</br>
`ssh-copy-id remote_username@server_ip_address`


