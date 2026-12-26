---
title: "Linux Workshop 26Dec"
description: A quick writeup for my Linux Workshop 
date: 2026-12-25T19:42:22-05:00
image: 
tags:
    - Linux
categories:
    - Personal-Research
comments: false
---

Welp turns out I am speaker of a Linux Introduction Workshop. Since the audience are mainly beginners, I will focus on the most important few concepts that you will use and reuse your whole life. I hope that you will find this blog useful, but remember to keep learning as the blog post just scratches the surface of what Linux can do!
## File System Navigation
1. List directories
```sh
ls 
```
Output:
```
Dockerfile  extract_netbox_csv.py  wic3005-Enterprise-Network-Design
```
We use `-l` to get more information about the files and directories, eg when it is created and permissions.
```sh
ls -l
total 44
-rw-rw-r-- 1 kali kali  8099 Dec 24 04:07 Dockerfile
-rw-r--r-- 1 kali kali 29820 Dec 24 01:51 extract_netbox_csv.py
drwxrwxr-x 9 kali kali  4096 Dec 20 05:41 wic3005-Enterprise-Network-Design
```
Use `-a` to reveal hidden directories!
```sh
ls -a 
.  ..  Dockerfile  extract_netbox_csv.py  .gitignore  wic3005-Enterprise-Network-Design
```
2. Primer on permissions: We can easily decode file permissions from the output of `-l`. 
	1. User permissions can be divided into 3, read, write and execute. The function of each is pretty clear. Eg. A user may be able to read a file and execute a file but the user cannot write to it.
	2. There are 3 "categories" of user access, owner, group and world. Owner is the owner of the file. Group is the a logical container of users. (In this case, it is a user-group.) World refers to all users in the system.
```
<filetype><permissions> <hardlinknumber> <user owner> <group owner>  <filesize> <timestamp> <file>
-rw-rw-r-- 1 kali kali  8099 Dec 24 04:07 Dockerfile
-rw-r--r-- 1 kali kali 29820 Dec 24 01:51 extract_netbox_csv.py
-rw-rw-r-- 1 kali kali     0 Dec 24 08:47 .gitignore
-rwxrwxr-x 1 kali kali     4 Dec 24 08:53 test.sh
```
- `-`: File type. Can be directory `d` or normal file `-`
- `Dockerfile`: Owner can read and write to it, user group can read and write to it and other users can read.
- `test.sh`: Owners and users belonging to the owner group can read, write and execute the file. Other users can only read and execute the file.
3. You can research more on `chmod` which is used to change file permissions and `chown` which is used to change file/directory ownership.
4. To change directories,
```sh
cd <destination>
cd /tmp
cd .. # Go up one directory
cd ~ # Go to home
cd ~bob # Go to home of bob usually /home/bob/
```
5. To create new directory,
```sh
mkdir <name>
```
6. To copy a file,
```sh
cp <source> <destination>
```
7. To move a file,
```sh
mv <source> <destination>
```
8. To delete a file,
```sh
rm <filename>
```
9. To learn more about a command, use `man`
```sh
man <command>
man cp
```
## File Manipulation
1. To show the contents of a file,
```sh
cat file.txt
```
2. Moving on, we focus on file editing.  I would be using the text editor `vim`. To create a new file/ edit an existing file, use
```sh
vim <filename>
vim hello.txt
```
3. To insert text, press key `i`. You would enter editing mode.
4. To escape editing mode, press `Control+C`
5. To write to vim, type `:w`
6. To close vim, type `:q`
7. Grep is a very very useful way to filter strings in a file
```sh
grep password file.txt
```
Output:
```
password:veryImp0rt1ntP@@S
```
## Networking
1. To list IP addresses,
```sh
ip a
```
Output:
```
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host noprefixroute 
       valid_lft forever preferred_lft forever
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 00:0c:29:61:82:3b brd ff:ff:ff:ff:ff:ff
    inet 192.168.235.129/24 brd 192.168.235.255 scope global dynamic noprefixroute eth0
       valid_lft 1570sec preferred_lft 1570se
```
- This machine has two interfaces.
- First interface is loopback and has IPv4 address `127.0.0.1`
- Second interface is ethernet 0 and has IPv4 address `192.168.235.129`. 
2. To list listening ports,
```sh
ss -tlnp # only works on Ubuntu I believe
```
- Alternative `netstat`
Output:
```
State                 Recv-Q                Send-Q                               Local Address:Port                               Peer Address:Port               Process                                          
LISTEN                0                     5                                          0.0.0.0:8000                                    0.0.0.0:*                   users:(("python3",pid=5983,fd=3))
```
- Process `5983` is listening for connections from anywhere at port 8000.
## System Administration
1. To list running processes,
```sh
ps aux
```
Output:
```
USER         PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
<SNIP>
root        5368  0.0  0.0      0     0 ?        I    20:03   0:00 [kworker/6:0-events]
kali        5498  0.3  0.1  10856  7064 pts/1    Ss   20:03   0:00 /usr/bin/zsh
kali        5983  0.0  0.3  32356 19796 pts/1    S+   20:03   0:00 python3 -m http.server
root        6312  0.0  0.0      0     0 ?        I    20:04   0:00 [kworker/4:0-mm_percpu_wq]
kali        6511  0.0  0.0   9548  4576 pts/0    R+   20:05   0:00 ps aux
```
- Someone opened a simple HTTP server using python. It has process ID 5983. We can see that this process is created by `kali` user.
2. Root is a default user and has the highest privilege in any system. To execute command as root, we can use `sudo`
```sh
sudo <command>

echo "I was here" > /root/flag.txt # Fail
sudo echo "I was here" > /root/flag.txt # Success
```
- We have to be part of the `sudoers` group or explicitly allowed to do so in `/etc/sudoers`
3. To list our sudo privileges,
```sh
sudo -l
```
Output:
```
[sudo] password for normaluser: 
Matching Defaults entries for normaluser on kali:
	env_reset, mail_badpass, secure_path=/usr/local/sbin\:/usr/local/bin\:/usr/sbin\:/usr/bin\:/sbin\:/bin,
	use_pty

User normaluser may run the following commands on kali:
	(ALL : ALL) ALL
```
- The important section (for now) is the last part `(ALL : ALL) ALL`. This means that we can run all commands as ANY user and group on the machine. This includes root!
4. To create scheduled tasks, we can use cron jobs or systemd. These are left as exercise for the reader.
5. We can interact with HTTP server in the command line too. Very useful for quick debugging.
```sh
curl <url>
curl https://google.com
```
6. To search the file system for a certain file, use `find`
```sh
find /home/ -name password.txt # Find files that has the name password.txt
find /home/ -user john # Find files owned by user john
```
7. To get information of the current user (uid, gid, groups etc),
```
id
```
Output:
```
uid=1009(jack) gid=1009(jack) groups=1009(jack)
```