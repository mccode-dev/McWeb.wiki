* Go to Site administration -> Plugins -> Authentication and enable the LDAP server plugin
* Fill in
 * Host URL as <pre>ldap://localhost</pre>
 * Version 3
 * LDAP encoding utf-8
 * Page Size 250
 * No bind settings - but select <pre>Yes</pre> to **NOT** store passwords in the Moodle DB
 * Contexts as <pre>ou=users,dc=domainname,dc=basedomain</pre>
 * User attribute as <pre>uid</pre>
 * Data mapping
  * First name <pre>cn</pre>
  * Surname <pre>sn</pre>
  * Email address <pre>mail</pre>

  ### Configure Moodle to use the "self service password" for password resets etc.

In Plugins -> Authentication -> Manage Authentication -> Common Settings (below in page)
    - insert e.g. https://www.e-neutrons.org/?page_id=268 as the value in Forgotten password URL