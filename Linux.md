rm filename - delete file
rm -rf - delete file and its contents

Ctrl + D to save and exit from cat > filepath

more filename.txt   -- displays all contents of file at once
  Space - scroll by one screen
  Enter- Scroll by one line
  b - scroll backwards one screen
  / - search for text 

less filename.txt  
  UP arrow - scroll one line up
  DOWN arrow - scroll one line down


ls -l (long list)
ls -a (list all files including hidden ones)
  This will display . or .. appended before file/folder. . is for data in current directory. .. is for hidden data in the directory above current 
  working directory.

ls -lt (list files from newest to oldest)
ls -ltr (list files from oldest to newest)

whatis ls (tells us one line about what does a command do)
man command (shows manual page)
command --help
apropos file share (searches for specific keywords)

echo $HOME - prints home directory of logged in user

echo $SHELL - prints current shell. $SHELL is environment variable
chsh - change shell

TAB + SPACE - for autocomplete in bash

alias dt=date - sets alias for a command

history - prints previously used commands

env - prints all environment variables
export ENVVARNAME=variablevalue  - adds environment variable value for use by system until system reboot
ENVVARNAME=value - temporary environment variable which can be used until the shell session is open
add environment variable to a file to preserve the environment variable value permanently  -->  ~/.profile or ~/.pam_environment 

External commands use path variable. If path variable is not defined, all external commands will fail
echo $PATH - prints the path variable

which command - finds location of a command. If location is missing for a command, it'll result in an error

add path for Video editing software obs-studio 
export PATH=$PATH:/opt/obs/bin

Bash prompt can be modified to display ~ for home directory, user@hostname etc. This config is saved in PS1 environment variable
echo $PS1

[\W]$ 

  \W - current working directory
  $ - for user prompt

PS1="MYSERVER:" 

![image](https://user-images.githubusercontent.com/51059319/159410479-14844e2d-bd7d-4e98-8161-2934d74f1004.png)


TO make any of the above change persistent add it to ~/.profile file

![image](https://user-images.githubusercontent.com/51059319/159560279-778f70d7-5170-4d26-8157-66d16f6c2153.png)

![image](https://user-images.githubusercontent.com/51059319/159560535-5d0cc9d0-a63a-4065-b765-dee3ae404247.png)

![image](https://user-images.githubusercontent.com/51059319/159560726-590aacc1-e54f-4ea7-aa7a-a73ab06f990e.png)

![image](https://user-images.githubusercontent.com/51059319/159560856-be2549de-33db-4b5f-8719-e812952a1622.png)

Removing a USB mouse generates the following data:
![image](https://user-images.githubusercontent.com/51059319/159560972-40e53b84-4c14-433e-abbc-d1925a4928fc.png)

![image](https://user-images.githubusercontent.com/51059319/159561058-15f5fb8b-1551-4e02-8371-ea8b010fa0b9.png)

![image](https://user-images.githubusercontent.com/51059319/159561210-8febf157-3a02-4c4b-a2c9-38d77c7e367d.png)

lscpu - shows CPU architecture details

![image](https://user-images.githubusercontent.com/51059319/159561405-4099b452-47b8-4882-9700-dd4a0aca3a3b.png)

![image](https://user-images.githubusercontent.com/51059319/159561557-3c78790f-198f-40ce-bf8f-825e3957751c.png)

![image](https://user-images.githubusercontent.com/51059319/159561640-5c4a6046-559c-4c1a-bcdf-181ef792c851.png)

![image](https://user-images.githubusercontent.com/51059319/159561689-61e897aa-3158-4d2d-87b0-1bca8c7bf36a.png)

LINUX BOOT PROCESS:
![image](https://user-images.githubusercontent.com/51059319/159864173-05c19956-92f6-48b5-b396-b5dd3cebb53d.png)

BOOT Power On Self Test - tests the hardware
GRUB (boot loader) - provides option to load the operating system and then boot loads kernel into memory, supplies it with parameters and hand over control to the kernel
Kernel initialization - Kernel initializes hardware, memory management tasks. THen looks for init task for kernel and user process. 
Init calls systemd which mounts file systems and starts other operating system processses

old OS like RHEL6 use sys5 over systemd
ls -l /sbin/init

![image](https://user-images.githubusercontent.com/51059319/159864891-4c38a917-7262-42d0-bdf7-9825d58ef2c2.png)

Runlevel - 

![image](https://user-images.githubusercontent.com/51059319/159865242-76a80fb7-134a-4b2e-b894-e9ba188f6153.png)

![image](https://user-images.githubusercontent.com/51059319/159865334-c1ad0f0d-f846-4772-9619-91e3620d53fd.png)

![image](https://user-images.githubusercontent.com/51059319/159865376-97ca8130-fc54-41dd-aa71-ab9c5a19d420.png)

![image](https://user-images.githubusercontent.com/51059319/159865585-db104409-610f-4c57-9270-5288f29493b6.png)

TYPES OF FILES IN LINUX:

1) REGULAR: Text, data images, config files, etc

2) DIRECTORY- Stores other files and directories within, ex. home dir

3) SPECIAL FILES: 1) character files - represents devices under /dev ex. mouse, keyboard 2) block files- files representing block devices (RAM/HDD) this reads or writes to data in blocks 3) Links: hard links associates 2 or more file names that share same block of data on physical disk. They both are considered as different file and deleting the link deletes the associated files while soft links or symbolic links are just pointers. When deleting soft links, actual data is preserved, only pointer is deleted  4) Socket FIles: special file that allows communication between 2 processes 5) Named pipe: allows connecting one process as input to another. Data flow is unidirectional

IDENTIFYING FILE TYPES:

file /home/ankit

![image](https://user-images.githubusercontent.com/51059319/159866881-9a23b59c-54eb-47b3-8452-43cdc90a4521.png)

![image](https://user-images.githubusercontent.com/51059319/159866954-b3469836-34a8-4160-8c4b-1e6d6f008c8b.png)

DIRECTORY HIERARCHY:

Root user's home directory is at /root
/opt - any third party programs. ex web apps
/mnt - temporary mount location. Mount drives here and copy data to /tmp then unmount
/tmp - store temp data .. use it and delete it
/media - removable drives/external media are mounted here

df -hP shows mounted file systems

/dev - external hard disks, mouse, keyboards
/bin - Basic programs and binaries cp mv and other basic commands
/etc - store most of config files 
/lib and /lib64 - shared libraries 
/usr - user specific application data . ex. thunderbird emails, browser data etc
/var - log files, cached data

sudo lshw - shows hardware information like ethernet controller manufacturer, other ethernet controller details, processor etc

PACKAGE MANAGEMENT:
![image](https://user-images.githubusercontent.com/51059319/160051809-a641cbaf-2350-4269-b9b6-ca7cb4e1e80a.png)

![image](https://user-images.githubusercontent.com/51059319/160052164-6fb7725e-607a-48cb-85cd-64e8df21d007.png)

![image](https://user-images.githubusercontent.com/51059319/160052251-553aa922-5e56-40d0-887b-d1f8443076a4.png)

rpm -ivh package.rpm - i is for install , V is for verbose
rpm -e package.rpm - uninstall 
rpm -Uvh package.rpm - Upgrade
rpm -q package.rpm - Query a package
rpm -Vf <pathToFile> - Verifying a package
rpm does not install any dependencies

YUM - Yellowdog updater modifier - Uses rpm in the background
/etc/yum/repos.d - Create repository in this directory to install packages that are not available on official repo
repository file extension - .repo
yum repolist - shows all repos added to the system
yum provides packagename - FIND which package provides a specific command
yum install
yum remove
yum update packagename
yum update - updates all packages and dependencies

dpkg -i package
dpkg -r
dpkg -l - list the dependency
dpkg -s - status of package
dpkg -p - display details about package. Ex. version , maintainer

APT - advanced package manager and is better than apt-get. Frontend package manager that relies on dpkg. 
apt install packagename
apt-get install packagename

Repos are configured at /etc/apt/sources.list

apt update - updates the package information from all sources . Use this on fresh OS and after adding a repo source
apt upgrade - upgrade packages
apt edit-sources  - add/remove repo source
apt remove package
apt search packagename - searches for packages or commands from the repo source
apt list - lists all packages

FILE COMPRESSION AND ARCHIVAL:

du -sh filename - displays size of a file in MB
ls -lh filename - similar as du
tar - tape archive
tar -cf file.tar file1 file2 file3 - c for compression, f for filename
gzip file.tar - compresses the file using gzip .. file extension changes to file.tar.gz
tar -tf - view the files inside .tar file
tar -xf - extract files from tar file no matter what the compression type is, file.tar.gz, file.tag.bgz etc
tar -zcf file.tar file1 file2 file3 - compress and reduce the size of the file

COMPRESSION: 
bzip2 filename - Compress and reduce file size. Adds .bz2 extension to the file
bunzip2 filename.bz2 - uncompressing files 

gzip filename
gunzip filename.gz

xz filename
unxz filename.xz

zcat/bzcat/xzcat allows using the file without uncompressing them

SEARCHING FILES:

locate city.txt - depends on database mlocate.db which is not updated immediately
updatedb - to update mlocate.db database 
find /home -name city.txt  - finding file within directory

Grep - used to search text within file
grep keyword file.txt - returns only the line containing the keyword. Command is case sensitive, use -i for case insensitive. This also returns the line which has the "Keywordfile" text
grep -w keyword file.txt - returns only the line that contains keyword as a word 
grep -r "keyword" /home/ankit - looks for all files containing keyword in the entire directory
grep -v "keyword" file.txt - displays the lines of file that does not contain keyword
grep -A1 keyword file.txt - prints the line that contains keyword and one additional line above it as we are using A1
grep -B2 keyword file.txt - prints the line that contains keyword and two additional line below it as we are using B2..
grep -A2 -B2 keyword file.txt can also be used

![image](https://user-images.githubusercontent.com/51059319/162117781-0439b498-609a-46d4-96fc-2126e98ee582.png)

redirect standard output to file
echo "hello" > file.txt , >> to append
redirect standard error
echo "Error1" 2> file.txt , 2>> to append

| can be used to use standard output from one command to the other

echo "text" | tee file.txt - tee command can also be used to redirect standard output to a file.. with tee command, the output is printed first and then text is redirected. use tee -a file.txt to append the contents of the file

NETWORKING IN LINUX:

ip link # list and modify interfaces
ip addr add 192.168.10.11/24 dev eth0 # assigning IP address to network interface
route #print kernel route
ip route add 192.168.2.0/24 via 192.168.1.1 #access to 2.0/24 network is available via 192.168.1.1
ip route add default via 192.168.1.1 #0.0.0.0/24 or default OR sudo ip r add default via 172.16.238.1
for permanent changes: /etc/network/interfaces

OS SECURITY:
each user has UID and info about users is stored at /etc/passwd file
group has GID and information about groups is stored at /etc/group file
id - displays information about a user
system accounts - ex ssh, mail
Service accounts
who - all logged in users
last - date time when system was last rebooted
su - command can be used to switch user but it needs password of the user that we are switching to
USers in sudoers file can run sudo command
Users can be prevented to login to the shell directly as root users as shown below:

![image](https://user-images.githubusercontent.com/51059319/163097541-e5119c9c-76aa-4de6-9bcc-26ccfa747857.png)

![image](https://user-images.githubusercontent.com/51059319/163097780-33aededc-ba75-44cd-a23a-9245bea49d44.png)

useradd username - create new local user with default shell and home directory
passwd username - set password for the user
whoami - know logged in user
passwd - change password for logged in user

![image](https://user-images.githubusercontent.com/51059319/163098085-6763ccdf-fb71-4f9c-b57d-738ae24c62b3.png)

userdel username
groupadd -g 1004 developers
groupdel developers

/etc/passwd file - all users have read access but only root users have access to write to it
/etc/shadow - hashed passwords

![image](https://user-images.githubusercontent.com/51059319/163098622-fc3158d1-eb0e-48de-b24b-c35358a396a2.png)

![image](https://user-images.githubusercontent.com/51059319/163099404-8f5e6dde-2950-40a8-a518-920d97c74baa.png)

![image](https://user-images.githubusercontent.com/51059319/163099415-556e5448-c0c5-42d6-8c33-c1991381a502.png)

![image](https://user-images.githubusercontent.com/51059319/163099440-6718466d-9e0d-4ebf-ad2f-2c38b5f3fcf5.png)

sudo useradd -u 1010 -g 1010 -s /bin/sh john = set specific userid and primary group id and default shell

![image](https://user-images.githubusercontent.com/51059319/163101210-3fa4f633-888d-463d-8683-93f8b4cfda6a.png)

ls -l = shows files and folders in the directory along with permissions
ls -ld = shows file and folders with permissions in the directory
OS checks if the user is the owner, then only owner permissions will apply, if user is not owner but a member of group, then only group permissions apply. Otherwise others permission applies.
Execute permission for directory is required to cd into the directory.

ssh-keygen = create public private keypair.. 
private key is kept in our system while public key can be copied to the server using utility ssh-copy-id username@hostname
scp /home/bob/folder server:/home/destinationpath = secure copy using certificate from local system to server without doing ssh

IPTABLES is the command line utility to setup firewall rules. Later firewalld is used for managing firewall but firewalld uses iptables in backend:
sudo iptables -A INPUT -p TCP -s sourceip --dport portno -j ACCEPT = input for incoming traffic 
sudo iptables -A INPUT -j DROP = drop all other incoming requests
sudo iptables -A OUTPUT -p TCP -d 172.16.238.11 --dport 5432 -j ACCEPT = allow outgoing traffic to specific destination
sudo iptables -A OUTPUT -p tcp --dport 443 -j DROP = drop traffic on specific destination port

-A in above commands is to append the rule at the bottom of the chain
-I instead of -A is used to insert the rule at the top of the chain

IPTABLES -D OUTPUT 5 = delete 5th line on OUTPUT chain

CRONJOBS:

crontab -l = list all cron jobs for currently logged in user
sudo crontab -l = lists cron jobs for root user
crontab -e = edit cronjobs for logged in user
tail /var/log/syslog = check logs if the cron job ran successfully

![image](https://user-images.githubusercontent.com/51059319/163467740-36814acc-91da-497d-8ac8-187495727628.png)

LINUX STORAGE:


![image](https://user-images.githubusercontent.com/51059319/163468629-c44f3074-93a1-4e5e-bf49-e1e987ded4cf.png)

fdisk -l /dev/sda lists the disk
MBR - 2 TB per drive max and supports only 4 primary partitions
gdisk /dev/sdb = create partitions, n for new partition, 
gdisk -l

![image](https://user-images.githubusercontent.com/51059319/163591317-655c9b7b-d5fa-494f-8751-ed322fd4c8d6.png)

mkfs.ext4 /dev/sdb1 = creates file system
mkdir /mnt/newfilesystem
mount /mnt/sdb1 /mnt/newfilesystem

![image](https://user-images.githubusercontent.com/51059319/163591606-6ea22820-a39f-4dbc-987a-d2d738f6aec1.png)

blkid /dev/sdb1 = displays details about the filesystem and UUID

![image](https://user-images.githubusercontent.com/51059319/163592307-983cc50f-cf12-4b71-906b-3411a7020633.png)

![image](https://user-images.githubusercontent.com/51059319/163592987-45fee99c-92e0-49e7-94b2-5d49a49ce9b4.png)

LVM - Logical volumes .. volumes can be resized very easily
apt install lvm2 
![image](https://user-images.githubusercontent.com/51059319/163593323-96848d64-1fe5-40f6-8abc-57b4e6a4bb71.png)

![image](https://user-images.githubusercontent.com/51059319/163593422-25829630-3eef-4e85-a376-d46f6abb5d90.png)

![image](https://user-images.githubusercontent.com/51059319/163593527-f58c545c-b8a2-46a8-b7df-163fa1ae52d5.png)


![image](https://user-images.githubusercontent.com/51059319/163593727-5c0f7ad3-6a4d-4b22-a587-5cd1f2338369.png)

pvcreate, pvdisplay, vgcreate, vgdisplay, lvcreate, lvdisplay
![image](https://user-images.githubusercontent.com/51059319/163594531-9832662c-5767-4a04-8d30-a85945b78d85.png)

![image](https://user-images.githubusercontent.com/51059319/163594695-60b492cc-3894-484b-9f8f-bd7d35c29b3a.png)

Identify the port being used by an application:
netstat -natulp | grep postgres | grep LISTEN


SYSTEMD
By default any new service that is created will run as root user
Adding a new service file in /etc/systemd/system/myapp.service is called service unit
systemctl daemon-reload = loads the service unit file again after changes are made to it

![image](https://user-images.githubusercontent.com/51059319/163589351-120e7308-4d73-44a1-b9bd-de05bb7a4033.png)

systemctl edit myapp.service --full = any change made like this does not need daemon-reload

systemctl list-units --all = lists all service units including active as --all is specified

journalctl -u myapp.service = shows logs for service




   




 
