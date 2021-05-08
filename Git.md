[Git](https://git-scm.com/) is a Version Control System (VCS).

## Instalation
Update the package index  
```sh
    sudo apt update
```  
Install Git  
```sh
    sudo apt install git
```  

Install Git  
```sh
    sudo apt-get install git-core
```  

Check installed version  
```sh
    git --version
```  

Add git user  
```sh
    sudo useradd git
```  

Set/Change git user password    
```sh
    passwd git
```

## Standard Graphical interface to Git  
View History and Changes    
```sh
    gitk
```  
  
Edit and Manage your projects  
```sh
    git-gui
```

## Setup and Config  
Usar Saídas do GIT Coloridas
```sh
    git config color.ui true
```  
  
Exibir Log em Apenas uma Linha por Commit  
```sh
    git config format.pretty oneline
```