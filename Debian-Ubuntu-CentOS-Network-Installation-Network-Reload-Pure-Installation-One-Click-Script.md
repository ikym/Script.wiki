## Background:

* Applicable to CentOS, Ubuntu, Debian systems booted by GRUB.
* Use the official distribution to remove the pre-installed software from the template.
* At the same time, it can also solve the problem that the kernel version is incompatible with the software.
* As long as you have root privileges, you also have a pure system.

## Note:
1. Fully automatic installation default root password: Cyril
2. Please change your password immediately after installation is complete.
3. Ability to fully reload Debian/Ubuntu/CentOS and other systems.
4. At the same time provide dd installation image function, for example: automatic no rescue dd installation windows system
5. The VNC function is provided by default when CentOS is fully installed, and the progress can be viewed using the VNC Viewer.
6. The VNC port is 1 or 5901 and you can try to connect yourself. (The VNC function will disappear after successful.)
7. Currently CentOS system only supports any version reinstalled as CentOS 6.x and below.
8. Special Note: The OpenVZ framework is not applicable.


***


* Dependency package:

`#binary file    Debian/Ubuntu    RedHat/CentOS`
`iconv         [libc-bin]       [glibc-common]`
`xz            [xz-utils]       [xz]`
`awk           [gawk]           [gawk]`
`sed           [sed]            [sed]`
`file          [file]           [file]`
`grep          [grep]           [grep]`
`openssl       [openssl]        [openssl]`
`cpio          [cpio]           [cpio]`
`gzip          [gzip]           [gzip]`
`cat,cut..     [coreutils]      [coreutils]`

* Make sure the required software is installed:

`#Debian/Ubuntu:`
`apt-get install -y xz-utils openssl gawk file`

`#RedHat/CentOS:`
`yum install -y xz openssl gawk file`

* If an error occurs, please run:

`#Debian/Ubuntu:`
`apt-get update`

`#RedHat/CentOS:`
`yum update`

* Quick use example:

`bash <(wget --no-check-certificate -qO- 'https://github.com/ikym/script/raw/master/InstallNET.sh') -d 8 -v 64 -a`

* Download and description:

`wget --no-check-certificate -qO InstallNET.sh 'https://github.com/ikym/script/raw/master/InstallNET.sh' && chmod a+x InstallNET.sh`

`Usage:`
        `bash InstallNET.sh      -d/--debian [dist-name]`
                                `-u/--ubuntu [dist-name]`
                                `-c/--centos [dist-version]`
                                `-v/--ver [32/i386|64/amd64]`
                                `--ip-addr/--ip-gate/--ip-mask`
                                `-apt/-yum/--mirror`
                                `-dd/--image`
                                `-a/-m`

`# dist-name: Release version code`
`# dist-version: Release version numbere`
`# -apt/-yum/--mirror : Use definition image`
`# -a/-m : Ask if you can enter VNC to operate by yourself. -a is not prompted (usually for fully automatic installation), -m is a reminder.`

* Example of use:

`#Use default image fully automatic installation`
`bash InstallNET.sh -d 8 -v 64 -a`

`#Automatic installation using custom image`
`bash InstallNET.sh -c 6.10 -v 64 -a --mirror 'http://mirror.centos.org/centos'`

`# In the following example, replace X.X.X.X with your own network parameters.`
`# --ip-addr : IP Address/IP Address`
`# --ip-gate :Gateway / Gateway`
`# --ip-mask :Netmask /Subnet Mask`

`#Automatic installation using custom image`
`#bash InstallNET.sh -u 9 -v 64 -a --mirror 'http://mirrors.ustc.edu.cn/debian/'`

`#Use custom image to customize network parameters for automatic installation`
`#bash InstallNET.sh -u 16.04 -v 64 -a --ip-addr x.x.x.x --ip-gate x.x.x.x --ip-mask x.x.x.x --mirror 'http://archive.ubuntu.com/ubuntu'`

`#Use custom network parameters fully automatic dd mode installation`
`#bash InstallNET.sh --ip-addr x.x.x.x --ip-gate x.x.x.x --ip-mask x.x.x.x -dd 'https://moeclub.org/onedrive/IMAGE/Windows/win7emb_x86.tar.gz'`

`#Install the image stored in Google's network disk using the custom network parameter fully automatic dd mode (the way to call the file ID)`
`#bash InstallNET.sh --ip-addr x.x.x.x --ip-gate x.x.x.x --ip-mask x.x.x.x -dd "https://image.moeclub.org/GoogleDrive/1cqVl2wSGx92UTdhOxU9pW3wJgmvZMT_J"`

`#Use custom network parameters fully automatic dd mode to install the image stored in Google's network disk`
`#bash InstallNET.sh --ip-addr x.x.x.x --ip-gate x.x.x.x --ip-mask x.x.x.x -dd "https://image.moeclub.org/GoogleDrive/1cqVl2wSGx92UTdhOxU9pW3wJgmvZMT_J"`

`#China recommended USTC source`
`#--mirror 'http://mirrors.ustc.edu.cn/debian/'`

* Some available mirror addresses:

`# Recommended to use the /GoogleDrive/ link, faster.`
`# Of course, you can also use the image stored in your GoogleDrive, using:`
`https://image.moeclub.org/GoogleDrive/`

`# win7emb_x86.tar.gz:`
  `https://image.moeclub.org/GoogleDrive/1srhylymTjYS-Ky8uLw4R6LCWfAo1F3s7 `
  `https://moeclub.org/onedrive/IMAGE/Windows/win7emb_x86.tar.gz`

`# win8.1emb_x64.tar.gz:`
  `https://image.moeclub.org/GoogleDrive/1cqVl2wSGx92UTdhOxU9pW3wJgmvZMT_J`
  `https://moeclub.org/onedrive/IMAGE/Windows/win8.1emb_x64.tar.gz`

`# win10ltsc_x64.tar.gz:`
  `https://image.moeclub.org/GoogleDrive/1OVA3t-ZI2arkM4E4gKvofcBN9aoVdneh`
  `https://moeclub.org/onedrive/IMAGE/Windows/win10ltsc_x64.tar.gz`

* Some tips:

pay attention:
Dd installation image provided by Cyril
The remote login account is: Administrator
The remote login password is: Cyril
Only modify the host name, you can use it with confidence. (It is recommended to make it yourself.)
When installing system images in dd:
New installation on your machine, if you have VNC, you can see the whole process. In the process of installing the image in dd, the rule bar will not be entered (the progress bar is always displayed as 0%). It will restart automatically after completion.
The partition interface title is generally displayed as: "Starting up the partitioner"
Use the image stored in Google's network disk: [Unrestricted size] Get temporary download link for Google disk file
When fully installing CentOS:
If you see "Starting graphical installation" or a similar expression, it means that it is being installed.
Under normal circumstances, you only need to wait patiently for the installation to complete.
If you need to check the progress, use VNC Viewer (or other VNC connection tool)
IP address in the connection prompt: port to connect. (Port is usually 1 or 5901)

* Statement:

All forms of translation or reprinting must indicate the author and the address of this article.
Cyril is not responsible for any direct or indirect damages resulting from the use of this script.