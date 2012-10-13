## Securing the cluster
### Password complexity
Password complexity is essential to securing servers. CentOS uses the /etc/pam.d/authconfig program to edit password requirements. The man page for running/configuring authconfig can be found here: http://linux.die.net/man/8/authconfig . 

One thing that should be changed is --passalgo option which determines what hashing technique to use authenticate passwords. Currently it is using md5 which is known to be a weak password hashing algorithm considering it was never designed for hashing passwords. A much better alternative that --passalgo allows is sha512 which is an algorithm specifically used for hashing passwords and is much stronger.

Authconfig allows us to alter the /etc/pam.d/system-auth file which contains the password rules. The system-auth file uses the pam-cracklib.so library to create password rules which can be found here: http://linux.die.net/man/8/pam_cracklib . I recommend using the following rules:

    minlen=10
    minclass=3
    maxrepeat=3
    reject_username

The first option, which is self explanatory, requires a password length of at least 10 characters. The second option requires that a certain amount of character classes are met. The character classes are uppercase letters, lowercase letters, numbers, and other characters. This setting requires that at least 3 character classes are used in the password. The maxrepeat command restricts the user to not repeating more than 3 characters in a row. The reject_username option forbids using the username in the password in both forwards or backwards formats.

### Firewall protections
One of the easiest ways to secure a server, besides having strong passwords, is by configuring the server's firewall. This can be easily done by editing two files: /etc/hosts.allow and /etc/hosts.deny. A typical configuration for these two files is as follows:

    # /etc/hosts.allow
    sshd: 192.168.1.1, 128.2.*, 128.237.*

    # /etc/hosts.deny
    ALL: ALL

When the server receives a ssh request it first checks hosts.allow to see if the ip address is specifically allowed. In this configuration not only are specific ip address allowed (192.168.1.1 is a spoof in this case), but any ip address starting with either 128.2 or 128.237 is allowed to authenticate. This is useful in an university setting where users are assigned ip addresses with certain prefixes. In this case these two addresses represent CMU's wired and wireless ip addresses.

If an ip address fails to fall under one of the conditions in hosts.allow the server will then check hosts.deny to see if the ip address is not authorized to try to authenticate. In this case ALL: ALL denies all port and all ip addresses. This obviously would not be a good setup for a web server but for a computing cluster where the only incoming connections are through ssh this represents a robust setup.