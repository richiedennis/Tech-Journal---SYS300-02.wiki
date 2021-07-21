Edit Common Passwords file
* nano /etc/pam.d/common-password
* Add to line following: 'pampwquality.so retry =3'
  * minlen=8 maxrepeat=3 ucredit=-1 lcredit=-1 dcredit=-1 ocredit=-1 gecoscheck=1 reject_username enforce_for_root

Edit Common Authentication file
* nano /etc/pam.d/common-auth
* Create a new line at the top with the following:
  * auth     required     pam_tally2.so onerr=fail deny=5 unlock_time=600 audit

Edit Hosts Allow file
* nano /etc/hosts.allow
* Add a new line with the following:
  * sshd: 192.168.1.2 192.168.100. (Your IP) [::1]

Edit Hosts Deny file
* nano /etc/hosts.deny
* Create a new line at the top with the following:
  * ALL:ALL
