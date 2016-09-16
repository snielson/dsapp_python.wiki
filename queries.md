### Checks & Queries menu
1. **General Health Check**<br />
Runs through several checks for errors. Displays results and creates log
1. **Nightly Maintenance Check**<br />
Prints if nightly maintenance settings, and last log parse for nightly maintenance
1. **Show Sync Status**<br />
Print all queued events in both groupwise and mobility, grouped by count and state
1. **GW pending events by User (consumerevents)**<br />
Print all groupwise events, grouped by user
1. **Mobility pending events by User (syncevents)**<br />
Print all mobility events, grouped by user
1. **Attachments...**<br />
  1. **View user attachments**<br />
Print table of users attachments name, size, timestamp, and filestore id
  1. **View total attachment size by users**<br />
Print table of users and their total attachment size, grouped by user
  1. **Check Mobility attachments count**<br />
Compares attachments in the database with the attachments on the filesystem
1. **Performance...**<br />
  1. **Show all devices and commands**<br />
Parse logs for all query_strings, and creates a sqlite database<br />
Prints all users, devices, command type, and count
  1. **Check manual syncing devices**<br />
Parse logs for all query_strings, and creates a sqlite database<br />
Prints list of all users and devices that never send a ping request (Not configured to push sync)
