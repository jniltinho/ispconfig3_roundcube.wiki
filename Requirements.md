## General

* Roundcube 0.8+
* ISPConfig 3.0.5+
* ISPConfig 3 remote user
* Git or Subversion
* PHP SOAP extension (on Debian, e.g.,: `apt install php7.4-soap`)

## Remote User Permissions

### Account

* Mail alias functions

### Autoreply

* Client functions
* Mail user functions
* Server functions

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
* Server functions

### Password

* Client functions
* Mail user functions
* Server functions

### Spam

* Client functions
* Mail user functions
* Mail spamfilter user functions
* Mail spamfilter policy functions
* Server functions

### White-/Blacklist

* Client functions
* Mail user functions
* Mail spamfilter user functions
* Mail spamfilter whitelist functions
* Mail spamfilter blacklist functions

## Additional Requirements

### Plugin: Account

* The setting `$config['identities_level']` needs to be 0 or 2 so that the identity drop list can work

### Plugins: Autoreply & Password

* Activated `jquerui` plugin

### Plugin: Autoselect

* The setting `$config['default_host']` needs to be '' (empty)