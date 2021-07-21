Edit Common Passwords file
* nano /etc/pam.d/common-password
* Add to line following: 'pampwquality.so retry =3'
  * minlen=8 maxrepeat=3 ucredit=-1 lcredit=-1 dcredit=-1 ocredit=-1 gecoscheck=1 reject_username enforce_for_root

* Config (Configure) - Privileged execution
* Exit, Interface, Encapsulation - Global/Interface configuration
* End - Line configuration
