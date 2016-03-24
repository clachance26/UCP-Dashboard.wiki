Grab yourself a copy of the Ubuntu 14.04.4 LTS (Trusty Tahr) 64-bit Server image by clicking the link below:
http://releases.ubuntu.com/14.04/ubuntu-14.04.4-server-amd64.iso

This page assumes that either you are starting with a fresh build, or something on your actual server has gone severely wrong and you need to restart.

The purpose of this page is to provide a generic overview of how to set up the server, but assumes basic knowledge of how to (1) set up a Virtual Machine using either Virtual Box or VMWare (Workstation/Fusion for Windows/OSX, respectively) and (2) you know how to set up "snapshots" so that if you execute a bad command or have security issues, you can immediately reset to a known "state" of the machine.

//////////////////////
TODO: finish writing this wiki + add more pages as needed
//////////////////////
// Hyperlink the Virtual Box / VM Ware above, and hyperlink to a "snapshot" tutorial
// Booting up the first time
// Logging in / setting up account + password
// Packages -- updating and installing lamp-server
// bash-completion, color

// Helpful commands
ls
file
cd (. .. ~ /)
pushd, popd
man <command>
which <command>
su -
su <user>
sudo
cat <file>
less <file>
grep
find
| (the "pipe")

examples of finding text in files or directories, like
ls ~ | grep fileiwant


Important directories
/etc/passwd - all the users
/etc/shadow - password hashes (SENSITIVE - do not relax permissions here)
/etc/home - all the user home directories. Only ROOT can switch between them or modify


TEXT EDITORS
nano (for beginners)
vim (for those who want more)
