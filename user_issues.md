### User Info menu
1. **Monitor user(s) sync options...**<br />
  1. **Monitor user sync state (Mobility)**<br />
Show the users current sync status with constant refreshing<br />
Accepts multiple users separated by commas
  1. **Monitor user sync GW/MC count (Sync-Validate)**<br />
Parse logs for user GW/MC count
  1. **Monitor active users sync state**<br />
Show all users current sync status while they are not in the 'synced' state<br />
<br />
1. **GroupWise checks options...**<br />
  1. **Check user over SOAP**<br />
Displays users GroupWise information via SOAP request
  1. **Check GroupWise folder structure**<br />
Check user folder structure in GroupWise<br />
Report errors if folders are not in the correct location to sync properly
  1. **Count user shared folders**<br />
Check user shared folders, and provides a list of all shared content
  1. **Count all users shared folders**<br />
Totals all 'shared by' and 'shared with' folders of all GMS users<br />
<br />
1. **Remove & reinitialize users options...**<br />
  1. **Force remove user(s)/group(s) db references**<br />
Removes all references from datasync and mobility database<br />
Mobility cleanup removes all orphaned attachments from the database, as well as the filesystem
  1. **Remove user/group (restarts configengine)**<br />
Sets user state to delete in the database, and restarts the configengine. User is removed with GMS builtin method
  1. **Remove disabled users & fix referenceCount**<br />
Cleans up the datasync database by removing all disabled user references<br />
Checks all users and groups to get total of the users. Updates datasync database user reference count
  1. **Reinitialize user**<br />
Force the user to start the reinitialize process 
  1. **Reinitialize all failed users**<br />
Force all failed users to start the reinitialize process
  1. **Reinitialize all users**<br />
Force all users to start the reinitialize process<br />
<br />
1. **User authentication issues**<br />
Parse mobility-agent.log for all authentication key words, and prints the latest one found
1. **Change user application name**<br />
Updates user GroupWise and device application name in the database<br />
Displays the default application names
1. **Change user FDN**<br />
Updates the users full LDAP context<br />
Checks for the current FDN, and prompts for new context
1. **What deleted this (contact, email, folder, calendar)?**<br />
Checks mobility database for user input. Displays found items in table