Welcome to the VIRT2 wiki!

# Documentation
Contains the installation and setup of proxmox

https://github.com/CPNV-DGS-VIRT2/VIRT2/wiki/Documentation

# Wrapper Script
Details about the script to manage the containers

https://github.com/CPNV-DGS-VIRT2/VIRT2/wiki/Wrapper-Script

# Possible Upgrades

This was designed to a max 3 instances demo, if we want to scale to a 20 student class some changes need to be done on the local-lvm storage.

For the script, it can technically scale to whatever the user wants since its loops and variables that are doing the work on Proxmox. Some changes could be made to make it more dynamic, like better options, some options repeat or show when they aren't needed (Example : If you Select 5 to Show IP's it still asks the instances, not needed for that command).

For the local-lvm storage, it would be best to create better template containers, that take less space than 4.29GB and to give more storage to the proxmox VM.