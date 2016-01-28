
In McWeb/mcsimrunner_ng/mcweb/settings.py add your hosting hostname or ip address to the list ALLOWED_HOSTS.

### LDAP

Install open ldap "slapd" and ldap-utils: 

    $ apt-get install slapd ldap-utils

When prompted for the ldap admin password, keep in mind that this is required to set up LDAP access. If you happen to lose the password, or if want to reset it, simply use:

    $ dpkg-reconfigure slapd

The ldap database has to be set up and this is done by a Python script inlcuded with the mcstas simulator app. Go to the directory .../McWeb/ldifs/ and run:

    $ python ldap_initdb.py <pw>

where pw is the ldap admin password.

### Add users

Now, you can add users to the ldap database by first creating a text file (csv) and putting user data in it. This must have the format of <code>username, password, simgroup1, ...</code> and then a newline. The "<code>...</code>" denotes that you can add the user to multiple simgroups. Now run this command:

    $ python ldap_addusers <dn> <pw> <user-file.csv>

They utility will simultaneously add users to the appropriate simulation groups.

### LDAP auth 

* In the file .../McWeb/mcwww/settings.py, change the value of <code>AUTH_LDAP_USER_SEARCH</code> to conform to your ldap dn (the one you identified above). 

* Notice the variable <code>AUTHENTICATION_BACKENDS</code> in the same file (settings.py). This contains two lines, one of which is out-commented. This should be the django model backend, and not the ldap backend. Please make sure the django model backend is disabled. Otherwise, LDAP auth will effectively be overridden by the local login.