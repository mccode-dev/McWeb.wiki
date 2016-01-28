
* In McWeb/mcsimrunner_ng/mcweb/settings.py add your hosting hostname or ip address to the list ALLOWED_HOSTS.

* In the file .../McWeb/mcwww/settings.py, change the value of <code>AUTH_LDAP_USER_SEARCH</code> to conform to your ldap dn (the one you identified above). 

* Notice the variable <code>AUTHENTICATION_BACKENDS</code> in the same file (settings.py). This contains two lines, one of which is out-commented. This should be the django model backend, and not the ldap backend. Please make sure the django model backend is disabled. Otherwise, LDAP auth will effectively be overridden by the local login.