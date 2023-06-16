Welcome to the VIRT2 wiki!

# Installation documentation

## Proxmox

> After testing with Proxmox and Docker, we found out that Proxmox with the LXC containers was easier to deploy and manage with the Cli.
>
> That's why this solution was chosen for this project.

##### Proxmox Installation

Download from the official website : [[Get the free Proxmox VE ISO installer](https://www.proxmox.com/en/downloads/category/iso-images-pve)](https://www.proxmox.com/en/downloads/category/iso-images-pve)

##### Setup basic debian template

![image-20230607222648506](https://github.com/CPNV-DGS-VIRT2/VIRT2/assets/48351164/b5bb68fc-573a-40c9-8efc-8bc75b2e4f0e)

##### Configure DHCP Nat Network

![image-20230607222741046](https://github.com/CPNV-DGS-VIRT2/VIRT2/assets/48351164/5f2ebb44-733c-4362-8516-8df6f06ca955)

Once we have our debian, we'll create a template with ssh installed.

### SSH

On the new container 

```markdown
apt update 
apt upgrade
```

Check if SSH Service is active

```
systemctl status ssh
```

Edit the **/etc/ssh/sshd_config** file to permit root login

```
PermitRootLogin yes
```

Convert to template once this is done

## Setup the Ansible Operator

Start with making a clone of the ssh template and apply the following commands to the new container

```
apt update && upgrade
apt install ansible
```

Ansible user created

```
name : ope
password : Pa$$w0rd
```

###### Optional Step

To make using Ansible a bit easier, we can setup ssh-keys once the other containers are created

```
#Generate a keypair on Ansible Container
ssh-keygen

#Copy the pub key to the ansible clients
ssh-copy-id admind@IPKali
ssh-copy-id admind@IPPentesterLab

#Remove passwords
admind ALL=(ALL) NOPASSWD:ALL >/etc/sudoers.d/admind_without_password

#/etc/ssh/sshd_config on the ansible clients
PermitRootLogin yes
PubkeyAuthentifcation yes
PermitEmptyPasswords yes
```

## Create Kali Template

> Kali container can also be referred as "Attacker" in this documentation

Clone the ssh template and create a new user with sudo rights

```
adduser admind ; Pa$$w0rd
usermod -aG sudo admind
```

### On the Ansible Operator

Create an inventory.cfg file and add the following

```
kaliIP ansible_user=admind
```

Next run the following playbook

Using the command : `ansible-playbook playbook-kali.yaml -i inventory.cfg`

```yaml
---
- hosts: all
  become: yes
  tasks:
    - name: update & upgrade
      apt:
        upgrade: yes
        update_cache: yes

    - name: enable Root Login
      lineinfile:
        dest: /etc/ssh/sshd_config
        regexp: '^PermitRootLogin'
        line: "PermitRootLogin yes"
        state: present
        backup: yes
      notify:
      - restart ssh

    - name: install nmap
      apt:
        name: nmap
        state: latest

    - name: install patator
      apt:
        name: patator
        state: latest

    - name: install crunch
      apt:
        name: crunch
        state: latest

    - name: install lynx
      apt:
        name: lynx
        state: latest

    - name: install weevely
      apt:
        name: weevely
        state: latest

    - name: install sqlmap
      apt:
        name: sqlmap
        state: latest

    - name: install nano
      apt:
        name: nano
        state: latest
```



## Create Pentester Lab Template

Clone the ssh template and create a new user with sudo rights

```
adduser admind ; Pa$$w0rd
usermod -aG sudo admind
```

### On the Ansible Operator

Edit the inventory.cfg file and add the following

```
pentesterlabIP ansible_user=admind
```

Next run the following playbook

Using the command : `ansible-playbook playbook-pentest.yaml -i inventory.cfg`

```yaml
---
- hosts: all
  become: yes
  tasks:
    - name: update & upgrade
      apt:
        upgrade: yes
        update_cache: yes

    - name: enable Root Login
      lineinfile:
        dest: /etc/ssh/sshd_config
        regexp: '^PermitRootLogin'
        line: "PermitRootLogin yes"
        state: present
        backup: yes
      notify:
      - restart ssh

    - name: install iptables
      apt:
        name: iptables
        state: latest

    - name: install apache2
      apt:
        name: apache2
        state: latest

    - name: install php
      apt:
        name: php
        state: latest

    - name: install pip3
      apt:
        name: python3-pip
        state: latest

    - name: install php-mysqli
      apt:
        name: php-mysqli
        state: latest
      notify:
      - restart apache2

    - name: install mariadb-server
      apt:
        name: mariadb-server
        state: latest

    - name: install git
      apt:
        name: git
        state: latest

    - name: Remove index.html page
      ansible.builtin.file:
        path: /var/www/html/index.html
        state: absent

    - name: Clone the photoblog
      ansible.builtin.git:
        repo: https://github.com/7ric/Photoblog.git
        dest: /var/www/html/
        update: no

    - name: Verify pymysql
      become: true
      pip:
        name: pymysql
        state: present

    - name: Create new database shop
      community.mysql.mysql_db:
        login_unix_socket: /var/run/mysqld/mysqld.sock
        state: import
        target: /var/www/html/photoblog.sql
        name: all
      ignore_errors: true

    - name: Change file permission
      file:
        path: /var/www/html/
        owner: www-data
        group: www-data
        recurse: true
        
    - name: display_errors on photoblog page
      lineinfile:
        dest: /etc/php/7.4/apache2/php.ini
        regexp: '^display_errors = Off'
        line: "display_errors = On"
        state: present
        backup: yes
        
    - name: disable_functions on php
      lineinfile:
        dest: /etc/php/7.4/apache2/php.ini
        regexp: '^disable_functions'
        line: "; disable_functions"
        state: present
        backup: yes
      notify:
      - restart apache2

  handlers:
    - name: restart ssh
      systemd:
        name: sshd
        state: restarted
    - name: restart apache2
      systemd:
        name: apache2
        state: restarted
```

> Convert to template or keep as container, doesn't matter do as you prefer
>
> Templates will take slightly less space on the lvm-local data.

## Change the templates

> If we want to add more features or change the templates, we can do so on the playbooks
>
> Here's an example for a new installation

SO we want to add "cowsay" to our templates, we just add the following in each playbook

```yaml
    - name: install cowsay
      apt:
        name: cowsay
        state: latest
```

##