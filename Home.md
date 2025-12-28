# 🐧 Linux Commands Reference Guide

## Table of Contents
- [File System Operations](#-file-system-operations)
- [Navigation & Directory](#-navigation--directory)
- [File Permissions](#-file-permissions)
- [Search & Find](#-search--find)
- [Text Processing](#-text-processing)
- [Archive & Compression](#-archive--compression)
- [Network Operations](#-network-operations)
- [Process Management](#-process-management)
- [System Information](#-system-information)
- [Disk Usage & Management](#-disk-usage--management)
- [Package Management](#-package-management)
- [Environment & Variables](#-environment--variables)

## 📁 File System Operations

| Command | Examples |
|---------|----------|
| **ls** | `ls -la`<br>`ls -lh /home`<br>`ls *.txt` |
| **cp** | `cp file1.txt file2.txt`<br>`cp -r /source/dir /dest/dir`<br>`cp *.jpg /backup/` |
| **mv** | `mv oldfile.txt newfile.txt`<br>`mv file.txt /new/location/`<br>`mv *.log /logs/` |
| **rm** | `rm file.txt`<br>`rm -rf directory/`<br>`rm -i *.tmp` |
| **touch** | `touch newfile.txt`<br>`touch file1 file2 file3`<br>`touch -t 202301011200 file.txt` |
| **ln** | `ln -s /path/to/file symlink`<br>`ln file.txt hardlink.txt`<br>`ln -sf /usr/bin/python3 /usr/bin/python` |

## 🧭 Navigation & Directory

| Command | Examples |
|---------|----------|
| **cd** | `cd /home/user`<br>`cd ..`<br>`cd ~/Documents` |
| **pwd** | `pwd`<br>`pwd -P` |
| **mkdir** | `mkdir newdir`<br>`mkdir -p path/to/nested/dir`<br>`mkdir -m 755 secure_dir` |
| **rmdir** | `rmdir empty_dir`<br>`rmdir -p dir1/dir2/dir3` |
| **tree** | `tree`<br>`tree -L 2`<br>`tree -a -I '.git'` |

## 🔐 File Permissions

| Command | Examples |
|---------|----------|
| **chmod** | `chmod 755 script.sh`<br>`chmod u+x file.sh`<br>`chmod -R 644 /var/www/` |
| **chown** | `chown user:group file.txt`<br>`chown -R www-data:www-data /var/www`<br>`chown root file.txt` |
| **chgrp** | `chgrp staff file.txt`<br>`chgrp -R developers /project` |
| **umask** | `umask 022`<br>`umask -S` |

## 🔍 Search & Find

| Command | Examples |
|---------|----------|
| **find** | `find /home -name "*.txt"`<br>`find . -type f -mtime -7`<br>`find /var -size +100M` |
| **grep** | `grep "pattern" file.txt`<br>`grep -r "error" /var/log/`<br>`grep -i "warning" *.log` |
| **locate** | `locate nginx.conf`<br>`locate -i "*.PDF"` |
| **which** | `which python3`<br>`which -a gcc` |
| **whereis** | `whereis nginx`<br>`whereis -b python` |

## 📝 Text Processing

| Command | Examples |
|---------|----------|
| **cat** | `cat file.txt`<br>`cat file1 file2 > combined.txt`<br>`cat -n script.sh` |
| **less** | `less largefile.log`<br>`less +G file.txt` |
| **head** | `head -10 file.txt`<br>`head -c 100 binary.dat` |
| **tail** | `tail -f /var/log/syslog`<br>`tail -20 error.log`<br>`tail -n +10 file.txt` |
| **sort** | `sort names.txt`<br>`sort -n numbers.txt`<br>`sort -r -k2 data.csv` |
| **uniq** | `sort file.txt \| uniq`<br>`uniq -c sorted.txt` |
| **cut** | `cut -d',' -f1,3 data.csv`<br>`cut -c1-10 file.txt` |
| **awk** | `awk '{print $1}' file.txt`<br>`awk -F',' '{print $2}' data.csv` |
| **sed** | `sed 's/old/new/g' file.txt`<br>`sed -i '1d' file.txt` |

## 📦 Archive & Compression

| Command | Examples |
|---------|----------|
| **tar** | `tar -czf archive.tar.gz folder/`<br>`tar -xzf archive.tar.gz`<br>`tar -tzf archive.tar.gz` |
| **zip** | `zip -r archive.zip folder/`<br>`zip archive.zip file1 file2` |
| **unzip** | `unzip archive.zip`<br>`unzip -l archive.zip`<br>`unzip archive.zip -d /target/` |
| **gzip** | `gzip file.txt`<br>`gzip -d file.txt.gz` |

## 🌐 Network Operations

| Command | Examples |
|---------|----------|
| **ping** | `ping google.com`<br>`ping -c 4 ***********` |
| **wget** | `wget https://example.com/file.zip`<br>`wget -r -np https://site.com/dir/` |
| **curl** | `curl https://api.example.com/data`<br>`curl -X POST -d "data" url.com`<br>`curl -o file.html https://site.com` |
| **ssh** | `ssh user@server.com`<br>`ssh -i key.pem user@host` |
| **scp** | `scp file.txt user@host:/path/`<br>`scp -r folder/ user@host:~` |
| **netstat** | `netstat -tulpn`<br>`netstat -i` |
| **ss** | `ss -tulpn`<br>`ss -s` |

## ⚙️ Process Management

| Command | Examples |
|---------|----------|
| **ps** | `ps aux`<br>`ps -ef \| grep nginx`<br>`ps --forest` |
| **top** | `top`<br>`top -u username` |
| **htop** | `htop`<br>`htop -u user` |
| **kill** | `kill 1234`<br>`kill -9 1234`<br>`kill -TERM 1234` |
| **killall** | `killall firefox`<br>`killall -9 chrome` |
| **jobs** | `jobs`<br>`jobs -l` |
| **nohup** | `nohup ./script.sh &`<br>`nohup python app.py > app.log &` |

## 💻 System Information

| Command | Examples |
|---------|----------|
| **uname** | `uname -a`<br>`uname -r` |
| **whoami** | `whoami` |
| **id** | `id`<br>`id username` |
| **uptime** | `uptime`<br>`uptime -p` |
| **free** | `free -h`<br>`free -m` |
| **lscpu** | `lscpu`<br>`lscpu \| grep "Model name"` |
| **lsblk** | `lsblk`<br>`lsblk -f` |

## 💾 Disk Usage & Management

| Command | Examples |
|---------|----------|
| **df** | `df -h`<br>`df -i` |
| **du** | `du -sh /home/user`<br>`du -ah . \| sort -hr`<br>`du -d 1 /var/` |
| **mount** | `mount /dev/sdb1 /mnt`<br>`mount -t ext4 /dev/sdc1 /backup` |
| **umount** | `umount /mnt`<br>`umount /dev/sdb1` |
| **fdisk** | `fdisk -l`<br>`fdisk /dev/sdb` |

## 📦 Package Management

| Command | Examples |
|---------|----------|
| **apt** | `apt update && apt upgrade`<br>`apt install nginx`<br>`apt search python` |
| **apt-get** | `apt-get update`<br>`apt-get install -y git`<br>`apt-get remove package` |
| **dpkg** | `dpkg -i package.deb`<br>`dpkg -l \| grep nginx`<br>`dpkg -r package` |
| **snap** | `snap install code --classic`<br>`snap list`<br>`snap refresh` |

## 🌍 Environment & Variables

| Command | Examples |
|---------|----------|
| **env** | `env`<br>`env \| grep PATH` |
| **export** | `export PATH=$PATH:/new/path`<br>`export API_KEY="secret123"` |
| **echo** | `echo $HOME`<br>`echo "Hello World"`<br>`echo $PATH \| tr ':' '\n'` |
| **alias** | `alias ll='ls -la'`<br>`alias`<br>`unalias ll` |
| **history** | `history`<br>`history \| grep git`<br>`!42` |

---

## 💡 Pro Tips:
- Use `man command` for detailed documentation
- Press Tab for auto-completion
- Use Ctrl+C to stop running commands
- Combine commands with pipes (|) and redirections (>, >>)
- Use `--help` flag for quick command options

---

*Generated for Linux enthusiasts 🐧 | Remember: with great power comes great responsibility!*