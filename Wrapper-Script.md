## Wrapper LXC Script

> Python was used because of personal preference, since bash is less used

Installation on the Proxmox VM

```
apt install python3
```

Python 3.9.2 is installed on the proxmox for this.

#### Execution

> Copy the file or create new one on the Proxmox VM and copy the content
>
> - Copy : scp -rv C:\User\Auggus\Desktop\wrapper-virt2.py linux@10.10.110.131:/home
> - Create : nano wrapper-virt2.py -> Copy content from GitHub

```
python3 wrapper-virt2.py
```

##### wrapper-vrit2.py

```python
# Wrapper script made in the VIRT2 module - CPNV
# Goal : Manage Proxmox LXC Containers without using the Web Interface
# Version 2.0
# Author : David Varoso Gomes - SI-T1b

import os
import re

attacker = 102 # Template Attacker
pentest = 103 # Template Pentester Lab
# Index for cloned containers
index_attacker = 201 # Kali starts at 201
index_pentest = 301  # Pentest starts at 301
# Asking what the user wants to do with an input
user_option = input("Enter an option (1. create, 2. start, 3. stop, 4. destroy, 5. Show IPs): ") 
# Max 1-3 because of the proxmox configuration, the script can scale as high as you want
user_number = input("Enter the number of instances\n Not needed for the 5th option, just use 0 \n Chose : 1-3 : ") 
counter = int(user_number)

#Main function
def perform_action(option,number,attacker,pentest,index_attacker,index_pentest,counter):
    if option == "1":
        print(f" >> Creating {number} instances << ")
        # Perform create action here

        for id_attacker in range(index_attacker, index_attacker+int(counter)):
                print(f' > Creating container {id_attacker} < ')
                #print (f'pct clone {attacker} {id_attacker}')
                os.system(f'pct clone {attacker} {id_attacker}')

        for id_pentest in range(index_pentest, index_pentest+int(counter)):
                print(f' > Creating container {id_pentest} < ')
                #print (f'pct clone {pentest} {id_pentest}')
                os.system(f'pct clone {pentest} {id_pentest}')
        
        # Start after create feature
        user_option = input (" > Start created containers ? Y/N : ")
        start_after_create(user_option)
        user_ip = input (" > Show IPs ? Y/N : ")
        show_ip(user_ip)

    elif option == "2":
        print(f" >> Starting {number} instances ... << ")
        # Perform start action here

        for id_attacker in range(index_attacker, index_attacker+int(counter)):
                print(f' > Starting container {id_attacker} < ')
                #print (f'pct start {id_attacker}')
                os.system(f'pct start {id_attacker}')

        for id_pentest in range(index_pentest, index_pentest+int(counter)):
                print(f' > Starting container {id_pentest} < ')
                #print (f'pct start {id_pentest}')
                os.system(f'pct start {id_pentest}')

        user_ip = input (" > Show IPs ? Y/N : ")
        show_ip(user_ip)

    elif option == "3":
        print(f" >> Stopping {number} instances ... << ")
        # Perform stop action here

        for id_attacker in range(index_attacker, index_attacker+int(counter)):
                print(f' > Stopping container {id_attacker} < ')
                #print (f'pct stop {id_attacker}')
                os.system(f'pct stop {id_attacker}')

        for id_pentest in range(index_pentest, index_pentest+int(counter)):
                print(f' > Stopping container {id_pentest} < ')
                #print (f'pct stop {id_pentest}')
                os.system(f'pct stop {id_pentest}')

    elif option == "4":
        print(f" >> Destroying {number} instances ... << ")
        # Perform destroy action here

        for id_attacker in range(index_attacker, index_attacker+int(counter)):
                print(f' > Destroying container {id_attacker} < ')
                #print (f'pct destroy {id_attacker}')
                os.system(f'pct stop {id_attacker}')
                os.system(f'pct destroy {id_attacker}')

        for id_pentest in range(index_pentest, index_pentest+int(counter)):
                print(f' > Destroying container {id_pentest} < ')
                #print (f'pct destroy {id_pentest}')
                os.system(f'pct stop {id_pentest}')
                os.system(f'pct destroy {id_pentest}')
                
    elif option == "5":
        # Showing IPs on menu if it didn't work properly on the start
        print(' >>> Loading IPs <<< ')
        print(f"[ Username : root ; Password : Pa$$w0rd ]")
        output = os.popen('lxc-ls -f').read()
        pattern = r"(\S+)\s+RUNNING\s+\S+\s+-\s+(\S+)"
        matches = re.findall(pattern, output)
        for match in matches:
            container_name, ip_address = match
            print(f"[Name] : {container_name} [IP Address] : {ip_address}")
        
    else:
      print("Invalid option!")

#Function to show the IPs of the new containers and the login
def show_ip(ip):
    if ip == "Y":
        print(' >>> Loading IPs <<< ')
        print(f"[ Username : root ; Password : Pa$$w0rd ]")
        output = os.popen('lxc-ls -f').read()
        pattern = r"(\S+)\s+RUNNING\s+\S+\s+-\s+(\S+)"
        matches = re.findall(pattern, output)
        for match in matches:
            container_name, ip_address = match
            print(f"[Name] : {container_name} [IP Address] : {ip_address}")
    if ip == "N":
        print('Alright sure')

def start_after_create(option):
    if option == "Y":
      print (' >> Starting << ')
      
      for id_attacker in range(index_attacker, index_attacker+int(counter)):
        print(f' > Starting container {id_attacker} < ')
        #print (f'pct start {id_attacker}')
        os.system(f'pct start {id_attacker}')
      for id_pentest in range(index_pentest, index_pentest+int(counter)):
        print(f' > Starting container {id_pentest} < ')
        #print (f'pct start {id_pentest}')
        os.system(f'pct start {id_pentest}')
      
      if option == "N":
        print(' > You can also start them with the option 2 of the menu < ')

#Execution of the main function
perform_action(user_option,user_number,attacker,pentest,index_attacker,index_pentest,counter)
```

The script will guide you for most steps, here's a basic tutorial on how to use it.

The principal functions are :

- Create
- Start
- Stop
- Destroy

It will also ask how many instances you want to apply those functions to

> 1 instance means 2 containers for 1 student, 1 Kali and 1 Pentester

You can launch it from the following command : `python3 wrapper-virt2.py`

It will prompt witch option you want

![image-20230615100436809](https://github.com/CPNV-DGS-VIRT2/VIRT2/assets/48351164/4d11493e-1526-4e06-a733-b1d203149d3d)

Here we select, option 1 ; create and 1 instance

![image-20230615100436809](https://github.com/CPNV-DGS-VIRT2/VIRT2/assets/48351164/5656cdc2-2d03-4535-8e9b-30c7d754b2e5)

Once they are created, we can start them directly from the create command or with the 2nd option, start

![image-20230615100541606](https://github.com/CPNV-DGS-VIRT2/VIRT2/assets/48351164/3768aeb2-ad8b-438a-be2f-4e4636a7c08f)

It will ask to show the IPs of started containers

![image-20230615100634899](https://github.com/CPNV-DGS-VIRT2/VIRT2/assets/48351164/c660b23c-6590-4e93-8c09-524e83a640a7)

To stop we just select 3

![image-20230615100756398](https://github.com/CPNV-DGS-VIRT2/VIRT2/assets/48351164/505c546a-e549-4b02-8cf0-8a4fdd876ba0)

Once they are stoped and we no longer need them, we can destroy the containers, we can also destroy them if they are running

![image-20230615100835783](https://github.com/CPNV-DGS-VIRT2/VIRT2/assets/48351164/e466a27b-dcb3-451d-98d2-a217b86d9d7c)

A 5th option was also added to display the IP's and login of started containers, if missed during the start command.

