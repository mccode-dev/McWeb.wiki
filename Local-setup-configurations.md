### IP / hostname

Edit the following files, replacing the current ip address with your own:

* Configure the system with a relevant, static IP - see https://wiki.debian.org/NetworkConfiguration#Configuring_the_interface_manually
* /srv/mcweb/McWeb/mcsimrunner_ng/mcweb/settins.py (add your IP to the ALLOWED_HOSTS setting)
* /srv/mcweb/moodle/config.php
* /srv/mcweb/mediawiki/LocalSettings.php
