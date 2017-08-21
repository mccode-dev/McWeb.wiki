1. Install a Debian 9 system - preferably including openssh-server, wget and sudo

2. Transfer the latest version of our [installation bootstrap script](https://github.com/McStasMcXtrace/McWeb/blob/master/scripts/bootstrap.sh) to the machine, e.g. via wget or scp. Place it in e.g. /tmp

3. If you have a mediawiki backup from an previous system (generate it via the [medawiki backup script](https://github.com/McStasMcXtrace/McWeb/blob/master/scripts/mediawiki-backup/backup_all.sh), place that folder also in e.g. /tmp

4. As root, cd to /tmp and run ./bootstrap.sh [mediawiki_backup_folder_DATE]. (The mediawiki backup folder is optional, but recommended!)

This will
 * 4.1 Install mcstas, nginx our Django web simulator, moodle and mediawiki - with all needed dependencies and with a set of default nginx "sites", as shown below.
 * 4.2 The script will prompt you for relevant passwords. (You will have to give a password typically one or three times - in the first case the script takes care of setting the password, in the latter case a Debian package requests a password after which the script ask what it was for further configuration.
 * 4.3 Key accounts/passwords are set up for MySQL access (moodle), PostgreSQL access (mediawiki), LDAP (Django-apps, moodle and mediawiki), plus the definition of a Django administration account.
 * 4.4 After a successful run you will get a summary of passwords and accounts printed to your terminal - looking like this:
<pre>
Essential setup done, here is a summary:

LDAP setup:
domainname: dc=mcstas,dc=org
admin string: cn=admin,dc=mcstas,dc=org
password: zxcvbn

MySQL setup:
username: root
password: qwerty

PosgreSQL/mediawiki setup:
username: wikiuser
password: asdfgh
database: my_wiki

Django setup:
username: djangoadmin
password: qazwsxedc
email-adress: admin@localhost

[ ok ] Starting system uwsgi_mcweb daemon:.
</pre>


5. Let's assume your system is running on the IP address 192.168.33.159 - after installation the following "sites"/url's are set up for you:
 * 5.1 - McWeb/Django simulator site at http://192.168.33.159/
 * 5.2 - Django admin site at http://192.168.33.159/admin/
 * 5.3 - Platform course admin and user upload site at http://192.168.33.159/coursemanage/
 * 5.4 - Platform "userlist" admin site at http://192.168.33.159/login_au/
 * 5.5 - Fully configured Mediawiki site at http://192.168.33.159/wiki/
 * 5.6 - Non-configured Moodle site at http://192.168.33.159/moodle/
 * 5.7 - Non-configured Piwik tracking site at http://192.168.33.159/piwik/

6. Please proceed by finishing off the Moodle installation
 * 6.1 - Go to http://192.168.33.159/moodle/ and follow instructions
 * 6.2 - Set up LDAP (Administration -> Plugins -> Authentication ... and [follow the instructions found here](https://github.com/McStasMcXtrace/McWeb/wiki/MD-LDAP-configuration)
 * 6.3 - Go back to the terminal, cd to /srv/mcweb/moodle and execute the commands
<pre>
root@debian:/srv/mcweb/moodle# sudo -u www-data -s
www-data@debian:/srv/mcweb/moodle$ moosh plugin-list | grep regexp
qbehaviour_regexpadaptivewithhelp,2.1,2.3,2.4,2.5,2.6,2.7,2.8,2.9,3.0,3.1,3.2,3.3,https://moodle.org/plugins/download.php/13919/qbehaviour_regexpadaptivewithhelp_moodle33_2017050100.zip
qbehaviour_regexpadaptivewithhelpnopenalty,2.1,2.3,2.4,2.5,2.6,2.7,2.8,2.9,3.0,3.1,3.2,3.3,https://moodle.org/plugins/download.php/13920/qbehaviour_regexpadaptivewithhelpnopenalty_moodle33_2017050100.zip
qtype_regexp,2.1,2.2,2.3,2.4,2.5,2.6,2.7,2.8,2.9,3.0,3.1,3.2,3.3,https://moodle.org/plugins/download.php/13921/qtype_regexp_moodle33_2017050100.zip
www-data@debian:/srv/mcweb/moodle$ moosh plugin-install qbehaviour_regexpadaptivewithhelpnopenalty 2017050100
Installing
	name:    qbehaviour_regexpadaptivewithhelpnopenalty
	version: 2017050100
Done
www-data@debian:/srv/mcweb/moodle$ moosh plugin-install qbehaviour_regexpadaptivewithhelp 2017050100
Installing
	name:    qbehaviour_regexpadaptivewithhelp
	version: 2017050100
-->qbehaviour_regexpadaptivewithhelpnopenalty
++ Success ++
Done
www-data@debian:/srv/mcweb/moodle$ moosh plugin-install qtype_regexp 2017050100
Installing
	name:    qtype_regexp
	version: 2017050100
-->qbehaviour_regexpadaptivewithhelp
++ Success ++
Done
www-data@debian:/srv/mcweb/moodle$ moosh plugin-install -f qtype_algebra 2016012400
Installing
	name:    qtype_algebra
	version: 2016012400
-->qtype_regexp
++ Success ++
Done

</pre>

  