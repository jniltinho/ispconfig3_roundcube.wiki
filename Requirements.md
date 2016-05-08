## General

* Roundcube 0.8+
* ISPConfig 3.0.5+
* ISPConfig 3 remote user
* Subversion or Github

## Remote user permissions

### Account

* Mail alias functions

### Autoreply

* Client functions
* Mail user functions

### Autoselect

* Server functions
* Mail user functions

### Fetchmail

* Client functions
* Mail user functions
* Mail fetchmail functions

### Filters

* Client functions
* Server functions
* Mail user functions
* Mail user filter functions

### Forwarding

* Client functions
* Mail user functions

### Password

* Client functions
* Mail user functions

### Spam

* Client functions
* Mail user functions
* Mail spamfilter user functions
* Mail spamfilter policy functions

### White-/Blacklist

* Client functions
* Mail user functions
* Mail spamfilter user functions
* Mail spamfilter whitelist functions
* Mail spamfilter blacklist functions

## Additional plugin requirements

### Account

* The setting `$rcmail_config['identities_level']` needs to be 0 or 2 so that identity drop list can work

### Autoreply

* activated jquerui plugin from Roundcube 0.8 for autoreply plugin

### Autoselect

* The setting `$rcmail_config['default_host']` needs to be '' (empty)