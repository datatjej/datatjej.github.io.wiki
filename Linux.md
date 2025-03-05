## Bashrc and Shortcut Paths
* Add paths:
1. Open `.bashrc` with e.g. vim: `vi .bashsrc` 
2. Add: `export <PATH_NAME_IN_CAPITAL_LETTERS>=<complete file path>` (E.g. `export HOME=/mnt/c/Users/user_name/`. When accessing the path later, use a `$` sign, i.e. `cd $HOME`.)
* `printenv <ENV_VAR>` - echo value of enviroment variable (e.g. `printenv JAVA_HOME`).  

## Cron
* `crontab -l` - list all scheduled cron jobs
* `crontab -e` - edit the current crontab, using the editor specified in the environment variable VISUAL or EDITOR

## Desktop shortcuts
* `ctrl + alt + t` - open the terminal
* `ctrl + shift + t` - open a new terminal tab
* `ctrl + page up/down` - switch between terminal tabs
* `OS key ("Windows key")` - see all open application windows

## General System Info
* Check Linux distribution: `hostnamectl`
* Check total physical memory:  `grep MemTotal /proc/meminfo` (or more detailed: `free`)
* Check the IP address and subnet mask: `ifconfig` (IP:  inet addr, subnet: Mask)
* Check Gateway address: `netstat -r`
* Check no of CPUs: `lscpu`
* Check hardware specs: `sudo lshw -short` 

## IP address
* `hostname -I` - returns the IP address(es) assigned to the host.

## Memory and Disk Usage
* Check disk space of file system:  `df -H`
* Check total physical memory (RAM):  `grep MemTotal /proc/meminfo` (or more detailed, in KB: `free`)
* Check size of files and directories: `du -h --max-depth=1`
* Empty the trash:
1. `cd .local/share/Trash/files`
2. `rm -rf *` 

## Manage files (e.g. logs)
* `ll` - alias for `ls -l` (see below)
* `ls` - list name of all non-hidden files and folders
* `ls -a` - list both hidden and non-hidden files
* `ls -l` - long list format:  file permissions, the number of links, owner name, owner group, file size, time of last modification, and the file or directory name
* `ls -n`, `--numeric-uid-gid` - list uid (Linux user id) and gid (Linux group id) for files and folders 
* `less <file>` - read contents of file one page at a time (enter `G` to go to the bottom)
* `zcat <log_in_gz_format> | less` to search in compressed log file, and then `/<start_of_date_string>` (e.g. `/2023-09-06T12:` to find log events happening on Sep 6th at 12 pm).  
* `tail -f <file>` - read last 10 lines of file and wait for additional lines to be appnded (`-f` flag)
* `wc -l <file>` - count the number of lines in a file
* `ls | wc -l` - count the number of files in current folder
* Change file owner: `chown <owner> <file>` (first log in as root)
* Change directory owner recursively `chown -R <owner> <dir>`
* Rename file (without losing contents) - `mv <current_file_name> <new_file_name>`
* Copy file: `cp <file> <location>`
* Empty contents of file: `> <file>` 

## Manage processes and services
* `sudo systemctl list-units --type=service`
* `ps aux | more`
* Get system log from services (incl. failures to start them): `sudo journalctl -u <service>`

## Manage users and groups
* `sudo cat /etc/shadow | grep <user>` - to check if a user has a password set up or not (*, ! or empty string after the user name indicates that no password has been set up)
* `cat /etc/group` - view groups

## Search
* Find all files in a directory containing some string: `grep -R <"some string"> *`
* Find lines NOT containing some string: `grep -v <"some string">`
* Count occurences of char "ö": `tr -cd "ö" < <file> | wc -c`
* Search for string in file opened with vim: `/<some string>`
* Check Ubuntu version of Windows Subsystem for Linux: `lsb_release -d`

## SSH shortcut
*Instructions for how to set up an SSH shortcut that allows you to write e.g. `ssh server12` and nothing else.*
1. Edit `.ssh/config` and add:<br>
`Host <shortcut name>` <br>
`HostName <DNS address>` <br>
`User <user name that goes before @>` <br>
`Port <port number if needed>` <br>
`IdentityFile <path to private ssh key>` 
2. Set up [ssh key](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent) locally.
3. Copy the public key to the remote server: `ssh-copy-id <username>@<dns-address>`

## User management
- Check which users exist: `cat /etc/passwd`
- Check which groups exist: `cat /etc/group`
- Switch user: `su <user>`


## Wifi
* List available wifi connections (and get UUID): `nmlci c`
* Connect to wifi: `nmcli c up uuid <uuid for wifi from previous command> passwd-file <name of password file>`
* Create password file for wifi containing only this line: `wifi.psk:<password string without quotation marks>`

## Line endings
- Change Windows (DOS) line endings to Unix-style line endings: `dos2unix <file>` 

## [SELinux](https://www.redhat.com/en/topics/linux/what-is-selinux)
- If there are errors in `/var/log/messages` (e.g. "<file> does not exist"), it might be that SELinux is blocking it:))) 
