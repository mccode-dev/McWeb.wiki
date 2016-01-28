Install open ldap "slapd" and ldap-utils: 

    $ apt-get install slapd ldap-utils

When prompted for the ldap admin password, keep in mind that this is required to set up LDAP access. If you happen to lose the password, or if want to reset it, simply use:

    $ dpkg-reconfigure slapd

The ldap database has to be set up and this is done by a Python script inlcuded with the mcstas simulator app. Go to the directory .../McWeb/useradmin/ and run:

    $ python ldap_initdb.py <pw>

where pw is the ldap admin password.

### Adding users

Now, you can add users to the ldap database by first creating a text file (csv) and putting user data in it. This must have the format of <code>username, password, simgroup1, ...</code> and then a newline. The "<code>...</code>" denotes that you can add the user to multiple simgroups. Now run this command:

    $ python ldap_addusers <dn> <pw> <user-file.csv>

They utility will simultaneously add users to the appropriate simulation groups.
