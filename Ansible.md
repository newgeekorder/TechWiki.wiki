Back [[Home]]

## Ansible 
Ansible is a configuration/devOps tool that can be used to manage a range of servers and deployments
* Ansible only needs to be installed on the machines that you use to manage your 
infrastructure. It does not need a client.

## Installation 
Ansible is based on python and can be installed using the python2 package manager _pip_ (pip2). Ansible is python compiled and needs python2-devel installed 
```
 sudo pip2 install ansible 
```
it can also be installed from source from github.

## Configuration 
Ansible uses server configuration files in _/etc/ansible_

## Getting Started 
The servers can be ping'd 
```
$  ansible  localhost  -u root -k -m ping 
```
You will be prompted to the SSH password: and if the the message succeeds one should see 
```
localhost | success >> {
    "changed": false,
    "ping": "pong"
}
```