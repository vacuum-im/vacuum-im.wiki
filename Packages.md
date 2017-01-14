
# ALT Linux #
http://prometheus.altlinux.org/en/Sisyphus/srpms/vacuum-im

# Arch Linux #
**Do not add both repositories at the same time!**

Add lines to the end of file /etc/pacman.conf

### release ###

`[network_messaging_vacuum-im_release_Arch_Extra]`  
`SigLevel = Never`  
`Server = http://download.opensuse.org/repositories/network:/messaging:/vacuum-im:/release/Arch_Extra/$arch`  
`pacman -Syu`  
`pacman -S vacuum-im`

### unstable ###

`[network_messaging_vacuum-im_unstable_Arch_Extra]`  
`SigLevel = Never`  
`Server = http://download.opensuse.org/repositories/network:/messaging:/vacuum-im:/unstable/Arch_Extra/$arch`  
`pacman -Syu`  
`pacman -S vacuum-im`

# Debian #
http://www.notesalexp.org/

# Fedora #
Fedora 23, 24, 25 release supports.

### release ###

`cd /etc/yum.repos.d/`  
`wget http://download.opensuse.org/repositories/network:messaging:vacuum-im:release/Fedora_25/network:messaging:vacuum-im:release.repo`  
`yum install vacuum-im`

### unstable ###

`cd /etc/yum.repos.d/`  
`wget http://download.opensuse.org/repositories/network:messaging:vacuum-im:unstable/Fedora_25/network:messaging:vacuum-im:unstable.repo`  
`yum install vacuum-im`

# FreeBSD #

http://www.freshports.org/net-im/vacuum-im

# Gentoo #

http://packages.gentoo.org/package/net-im/vacuum

https://code.google.com/p/rion-overlay/source/browse/net-im/

# openSUSE #
### release ###

openSUSE_12.1, openSUSE_12.2,  openSUSE_12.3, openSUSE_Factory   
`sudo zypper ar -f  http://download.opensuse.org/repositories/network/openSUSE_12.3/ vacuum-im`

Tumbleweed  
`sudo zypper ar -f http://download.opensuse.org/repositories/openSUSE:/Tumbleweed/standard/ vacuum-im`

### unstable ###

http://software.opensuse.org/download.html?project=home%3AEGDFree%3Avacuum-im%3Agit&package=vacuum-im

# Ubuntu #
### release ###

`sudo add-apt-repository ppa:vacuum-im/release`  
`sudo apt-get update`  
`sudo apt-get install vacuum`

### unstable ###

`sudo add-apt-repository ppa:vacuum-im/unstable`  
`sudo apt-get update`  
`sudo apt-get install vacuum`
