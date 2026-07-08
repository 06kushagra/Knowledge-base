# Linux

- everything is a file in linux
- even devices , the commands are file

Basic Commands 

```
1
echo = used to print 
echo " Hi i am kushagra "

2
pwd = used to print working directory

3
cd .         = current directory 
cd ..        = parent directory/previous directory 
cd ~         = home directory
cd -         = previous directory 
               It prints the path of the new directory to the terminal upon execution.

4
ls = used to list directories 
ls -a  = hidden files 
ls -l  = detailed information
ls -r  = to see last item which first / reverse the list 

5
file file1.txt = determines the type of a file by analyzing its content rather 
                   than relying on file extensions. 
                   
6
touch file1.txt 
-to create new file / multiple at once 
-to modify timestamps 

touch -r file1.txt file2.txt
-to sync anther file timestamp

touch -d "2026-06-24 1:43:13" file2.txt
-specify your date 

7
cat file1.txt file2.txt
- to view file content 
- first display content of file 1 and then the content of file 2

cat > file2.txt
- to write content of a file directly in terminal 
ctrl + D (to save and exit)

8 
less file1.txt 
- to see large file contents on terminal 

9
nano file2.txt
- opens up the text editor 
ctrl + O = save
ctrl + X = exit

10
history = shows history of commands 
history -c = to clear history of current session
history -w = writes the current session's history list to the history
```

File Actions 

```
1. make directory

mkdir folder1 folder2
- multiple all at once

mkdir -p /images/anime/4k
- make heirarchy at once

2. removing directory

directory(empty) = rmdir directory
directory = rm -r directory_name

3. removing file

rm file1.txt = file deletion
rm -f  file1.txt = forcefull deletion
rm -i  file1.txt = interactive deletion

4. copying file 
- destination file exist : content overwritten
- destination file doesnt exist : file created then copied

cp file1.txt naifile.txt
cp file1.txt file2.txt /home/kushagra/Documents

5. moving file

renaming:
file = mv oldfile.txt newfile.txt
folder = mv folder1 folder2
-the content of oldfile is overwritten to newfile ( when file exist ) 
-rename the file ( when file doesnt exist )

moving : must be on that directory from where the file is moved 
mv file1.txt directory/path

6. find 
find -name file1.txt 
-gives every file path where this file exist 

7. grep 
- finding content inside a file 
grep Kushagra text.txt
grep " i am back " text.txt
grep kushagra file1.txt file2.txt
```

System information 

```
Complete Commands for System Information

1. whoami  - display current username

2. id      - returns user identity

3. hostname - print the name of current host system

4. uname   - print operating system name 

5. pwd     - working directory name

6. ifconfig - used to assign or view an address to a network interface and/or
              configure network interface parameters

7. ip      - utility to show or manipulate routing, network devices, interfaces 
						 and tunnels

8. netstat - show network status

9. ss      - another user utility to investigate sockets

10. ps     - shows process status

11. who    - display who is logged in

12. env    - prints environment or sets and executes command

13. lsblk  - lists block devices

14. lsusb  - lists USB devices

15. lsof   - lists opened files

16. lspci  - lists PCI devices

PCI - Peripheral Component Interconnect

17. TOP - table of processes
-real time monitoring 
-process management
-system overview

18. ps = process status
-static snapshot of the process currently running on a system 

19. htop - better version of top colourful

20. ps -aux - display current running process

21. uptime - shows how long system is running + load average
```

Users Management

```
sudo = super user do
boot = boot files
var  = log files
temp = temporary files
dev  = devices (contains disks,usbs)
etc  = etcetra / etsy

$ use ls with sudo to see content from anywhere
  
1. sudo adduser username = create user

2. su - tapu = switch/change users

3. cat /esc/passwd - shows daily user entries
   output :
   tapu:x: x = password stored in the a file 'shadow file'
   
4. sudo passwd tapu = change or set password for any username

5. user modification :
   sudo usermod tapu --shell /bin/bash = it changes shell use for user
   sudo usermod -l newname oldname = change name
   
6. delete a user :
   sudo userdel joy

7. create groups of users :
   sudo groupadd titan
   
   cat /etc/group
```

# Package Management

```
package manager -> automate the process of installing software
```

two types of package manager 

1. dpkg (debian based package manager)

```
like a low_level manager -> install only .deb packages 

# most package in linux depend on other to function
```

1. apt ( advanced package tool)

```
apt -> repository -> collection of softwares 

sudo apt install <package_name>
```

```
delete packages:
1. sudo apt remove nmap = it removes the app not the user data
2. sudo apt purge nmap = it delete everything regarding app and data
```

```
updating linux system :
1. sudo apt update = to update the apt repository to get newer version
2. sudo apt upgrade = get new version of every file
3. sudo apt full-upgrade = agressive in handling dependencies
                           can remove old and install new packages
                           (when necessary)
```

1. aptitude = high level , text based front end to the apt 

`sudo aptitude`

1. snapd = package manager

`sudo apt install  - - classic code → vs code installation`

# Managing linux services and daemons

**running instance of a program** or command, representing a dynamic execution context that includes the program's instructions, data, and system resources like memory and CPU time

```
ps -aux = represent all the running process 

we started the process(interaction)  -> we are shown there in (ps) 
```

ps -aux == lots of running services that we are not meant to these are the services we have nothing to do with them but they are essential , is known as deamons.

-without deamons we cannot do anything

Q) How to find deamon ?

A) there is a extra “d “ present at the end of the service name (ex: sshd, ntpd)

SystemD ( master deamon )  :

**Systemd** is the dominant **init system** and **service manager.**

It runs as the first process (**PID 1**) during boot, responsible for initializing the system, starting user-space services, and managing processes until shutdown. 

```
systemd --> units = deamons 
```

Features:

- **Parallel Boot:** Systemd starts services in parallel rather than sequentially, significantly reducing boot times.
- **Unit-Based Management:** It uses **unit files** (e.g., `.service`, `.timer`, `.mount`) to define how services, sockets, and mounts should be managed.
- **Integrated Suite:** Beyond the init daemon, systemd includes utilities for logging (`journald`), network management (`networkd`), login management (`logind`), and device handling (`udev`).
- **Process Tracking:** It uses Linux **cgroups** to track daemons, preventing them from escaping supervision even through double-forking.
    
    ```
    pstree = it shows the process tree when we boot up our system
    ```
    

controlling the deamons :

```
systemctl  : performs tasks like 1) start 
														     2) stop
														     3) restart
														     4) status
														     5) reload 
														     6) disable/enable
														     7) is-active
														     8) is-enabled
```

```
 sudo systemctl list-units : (shows acitve deamon) 
 displays a list of all systemd units currently loaded in memory
 , defaulting to those that are active, have pending jobs, 
 or have failed. 
 
 sudo systemctl list-units -t service = shows active service
 sudo systemctl list-units --all      = shows all services even inactive.
```

# Linux process management

```
1)
ps -u kali | grep firefox = shows the process running and all
2) 
ps + grep = pgrep firefox 
-provides process id 
3) kill <process id> = to shut the running process 
4) top = provide the dynamic window of running process in terminal 
				 ( monitor linux process) 
5) 
```