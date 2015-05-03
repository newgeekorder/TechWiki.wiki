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
* ping 
* get server configuration 

### Ping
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

* if you have SSH key set up for the remote system then then leave off the  ```-k```
* To use a specific username it can be configuring 
 * per host basis 
 * global Ansible configuration in  _/etc/ansible/ansible.cfg_ and change _[defaults]_ section. 

_An example to configure and configured username, password and ssh port_
``` 
[webservers]     
site01 ansible_ssh_user=root    
site02 ansible_ssh_user=daniel      
site01-dr ansible_ssh_host=site01.dr ansible_ssh_port=65422      
```

_An example user and private key location_
```
[production]     
site01      
site02      
db01 ansible_ssh_user=fred ansible_ssh_private_key_file=/home/fred/.ssh.id_rsa bastion    
```
 
## Get Server configuration 

This setup module connects to the configured node, gathers data about the system, and then returns those values.

```
ansible machinename -u root -k -m setup 
```