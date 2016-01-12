* Go to Site administration -> Plugins -> Authentication and enable the LDAP server plugin
* Fill in
 * Host URL as <pre>ldap://localhost</pre>
 * Version 3
 * LDAP encoding utf-8
 * Page Size 250
 * No bind settings - but select <pre>Yes</pre> to **NOT** store passwords in the Moodle DB
 * Context as <pre>ou=users,dc=domainname,dc=basedomain</pre>
 * User attribute as <pre>uid</pre>
 * Data mapping
  * First name <pre>cn</pre>
  * Surname <pre>sn</pre>
  * Email address <pre>mail</pre>
  