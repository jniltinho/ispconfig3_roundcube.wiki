## (SOAP, Roundcube) Errors
**Q:** I get an error "Soap Error: DTD Not Supported".    
**A:** Your soap url is set wrong. Please refer to steps 5 of the install instructions.

**Q:** I get an error "Soap Error: you do not have permission to access this function roundcube" when using the plugins.    
**A:** You probably haven't configured the permissions for the remote ISPconfig user yet. Please refer to steps 2 of the install instructions.

**Q:** I get an error "Soap Error : The login failed, username and password was wrong" when using the plugins.    
**A:** You probably haven't configured the permissions for the remote ISPconfig user yet. Please refer to step 2 of the install instructions.

**Q:** I get an error "Soap Error: fetching http headers"    
**A:** This happens when the plugins are trying to reach your interface under http but you have it run it under https. So just change it in the config file.

**Q:** I'm getting an error "Soap Error: No user with username <yourusername> found." when applying settings using the plugins.    
**A:** Your remote user doesn't exist. Please refer to step 2 of the install instructions.

**Q:** I get an error "SERVICE CURRENTLY NOT AVAILABLE! Error No. [524]" when using the plugins.    
**A:** There's a plugin enabled that is not available, please refer to step 8 of the instructions and check if only available plugins are in the array. If neccessary, delete any entries that are not available in your /plugins/ directory.

**Q:** After I installed all plugins, I can't login.    
**A:** The autoselect feature is probably activated and the $rcmail_config['default_host'] is not empty. Please refer to step 6 of the install instructions.

**Q:** The save button can't be clicked   
**A:** The Jquery Plugin is not in the plugins list or it is after the ispconfig plugins. Please refer to step 6 of the install instructions.

**Q:** After I installed all plugins, I get "Invalid Server Name".    
**A:** The autoselect feature is probably activated and is not correctly configured. If you don't need the plugin, do not activate it.

**Q:** The plugins are looking weird (left side huge, right side small).    
**A:** You forgot to activate the jqueryui plugin, it hast to be before the ispconfig3 plugins in the plugin list.

## Subversion (SVN)
**Q:** The SVN command co and up won't work for me.    
**A:** Try using the SVN commands checkout and update instead of co and up respectively.

**Q:** SVN is not creating any folders.    
**A:** Check if the issued SVN command ends with a ".". Refer to step 4 of the install instructions.

## Other
**Q:** After I changed some settings using the plugins, changes don't immediately take effect.    
**A:** ISPConfig3 is using a Cronjob which runs every minute. So every change; password, autoreply, spamfilter, etc. takes effect after 1 min.

**Q:** Can I make a function/plugin request?    
**A:** Feel free to do so. Please leave your comments/request in the forum.

**Q:** Do you guys get paid for all this?    
**A:** Erm... No... just enjoy... Thanks would be nice. (Especially to Horfic since he did all the hard work... I just get to write about it :D)