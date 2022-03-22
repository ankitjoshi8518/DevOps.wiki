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





 
