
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
https://www.notesalexp.org/

# Fedora #
Fedora 29, 30, 31 release supports, also Rawhide.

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

`sudo zypper in vacuum-im`

### unstable ###
openSUSE_13.1, openSUSE_13.2, openSUSE_Leap_42.1, openSUSE_Leap_42.2, openSUSE_Tumbleweed

1. `sudo zypper ar -f http://download.opensuse.org/repositories/home:/EGDFree:/vacuum-im:/git/openSUSE_Tumbleweed/ vacuum`
1. `sudo zypper up -r vacuum`

### unstable Qt5 ###
openSUSE_Leap_42.2, openSUSE_Tumbleweed

1. `sudo zypper ar -f http://download.opensuse.org/repositories/home:/EGDFree:/vacuum-im:/git:/qt5/openSUSE_Tumbleweed/ vacuum_qt5`
1. `sudo zypper up -r vacuum_qt5`

# Ubuntu #
### release ###

`sudo add-apt-repository ppa:vacuum-im/release`  
`sudo apt-get update`  
`sudo apt-get install vacuum`

### unstable ###

Follow [instructions from OBS page](https://software.opensuse.org//download.html?project=network%3Amessaging%3Avacuum-im%3Aunstable&package=vacuum-im).
