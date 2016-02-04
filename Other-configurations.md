### phpLDAPadmin

How to set up phpldapadmin behind a password protected page.
* Install via apt-get
* Configure for local LDAP profile
* Serve via nginx server entry:
<pre>
	location /ldapadmin {
		alias /srv/mcweb/wordpress/ldapadmin;
		auth_basic "Restricted";
		auth_basic_user_file /srv/mcweb/htpasswd;
	}
</pre>
- with proper htpasswd generated htpasswd file in right location
<pre>htpasswd passwordfile username password
</pre>

### changepassword

How to install the change LDAP password widget 'self-service-password'
* Download Debian package from http://ltb-project.org/wiki/documentation/self-service-password/0.9/start and install it
* Package php files will be installed to /usr/share/self-service-password/
* Put/edit config.inc.php from the repo in /usr/share/self-service-password/conf/config.inc.php 
* Put style.css and e-neutrons-logo-blue-small.png from repo in /usr/share/self-service-password/style
* Enable as ordinary php application in Nginx, e.g. by putting a link to the folder in an already served php area...

### frontpage 

Create and serve a frontpage of some kind, linking to the services.