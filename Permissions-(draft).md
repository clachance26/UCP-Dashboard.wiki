After installing the LAMP stack, there should be a new group (that was automatically added) called www-data. There will also be a user by the same name, but ignore this for now.

For Ubuntu 14.04 and Apache 2.4.7, all web-server files have been moved into /var/www/html (previously, they were located under /var/www). You may need to update the below commands to point to the appropriate location.

Terminal Code * =================
sudo chgrp -R www-data /var/www/html
sudo find /var/www/html -type d -exec chmod g=rwxs "{}" \;
sudo find /var/www/html -type f -exec chmod g=rws "{}" \;
=================================

The first line changes the apache directory to be associated with the 'www-data' group. (certain permissions will be granted to any user who is a part of this group and in this directory)
The second line recursively finds all directories, and changes the group permissions to read, write, and execute (with the sticky bit set)
The third line recursively finds all files, and changes group permissions to read and write (again, with the sticky bit set)

After

***See
- http://askubuntu.com/questions/46331/how-to-avoid-using-sudo-when-working-in-var-www for some good tips and security concerns
- http://stackoverflow.com/questions/26475480/proper-permissions-for-var-www quick & dirty
- http://askubuntu.com/questions/162866/correct-permissions-for-var-www-and-wordpress Barry Docherty's answer if you already have everything in place and want to change permissions recursively for files/directories.