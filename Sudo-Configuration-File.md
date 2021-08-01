(Periods inserted to keep text file in matching format throughout)

.#

.# This file MUST be edited with the 'visudo' command as root.

.#

.# Please consider adding local content in /etc/sudoers.d/ instead of

.# directly modifying this file.

.#

.# See the man page for details on how to write a sudoers file.

.#

Defaults        env_reset
Defaults        mail_badpass
Defaults        secure_path="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/snap/bin"

.# Host alias specification
Host_Alias      SYS300 = bravo

.# User alias specification
User_Alias      MAILADMIN = joe, linda
User_Alias      SMAILADMIN = linda
User_Alias      WEBADMIN = joe
User_Alias      POWERUSER = tracy

.# Cmnd alias specification
Cmnd_Alias      MANAGEMAIL = /etc/init.d/postfix restart
Cmnd_Alias      SMANAGEMAIL = /etc/init.d/postfix start, /etc/init.d/postfix stop, /etc/init.d/postfix restart
Cmnd_Alias      MANAGEWEB = /bin/systemctl start apache2, /bin/systemctl stop apache2, /bin/systemctl restart apache2
Cmnd_Alias      WEBSOCKETS = /usr/bin/passwd [A-Za-z]*, /etc/default useradd, /etc/passwd change

.# User privilege specification
root    ALL=(ALL:ALL) ALL

.# Members of the admin group may gain root privileges
%admin ALL=(ALL) ALL

.# Allow members of group sudo to execute any command
%sudo   ALL=(ALL:ALL) ALL

.# See sudoers(5) for more information on "#include" directives:
MAILADMIN       SYS300 = MANAGEMAIL
SMAILADMIN      SYS300 = SMANAGEMAIL
WEBADMIN        SYS300 = MANAGEWEB
POWERUSER       SYS300 = WEBSOCKETS

.#includedir /etc/sudoers.d

