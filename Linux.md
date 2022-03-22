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




 
