## fail2ban installation steps

link: http://www.servermom.org/install-fail2ban-centos/1809/

## Steps:

Because fail2ban is not available from CentOS, we should start by downloading the EPEL repository and then fail2ban repo shoul be found

`yum install epel-release fail2ban -y`



## HOW TO CONFIGURE FAIL2BAN

copy default configuration file:

`cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local`

edit the configuration file if needed

`vi /etc/fail2ban/jail.local`

Ban time is best set to longer period, for example 600600 seconds is around 7 days (6.95138889)


Now restart Fail2ban so the new configuration can take effect.

CentOS 7: `systemctl restart fail2ban.service`

CentOS 6: `service fail2ban restart`

Enjoy.