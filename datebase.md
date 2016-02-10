### Database menu
Entering the database menu stop the mobility agents<br />
Leaving the database menu starts the mobility agents<br />

1. **Vacuum Databases**<br />
Start postgres vacuum on the datasync and mobility database
1. **Re-Index Databases**<br />
Start postgres index on the datasync and mobility database
1. **Back up Databases**<br />
Dump the datasync and mobility database, to SQL files
1. **Restore Databases**<br />
Restore the databases from a dumped datasync and mobility database
1. **Recreate Global Address Book (GAL)**<br />
Drop the gal and galsync table from the mobility database<br />
Starting mobility will recreate the gal and galsync table
1. **Fix targets/membershipCache**<br />
Run a LDAP search on directory groups, and find all members associated to the groups.<br />
Prompts to fix the membershipCache table with listed information
1. **CUSO Clean-Up Start-Over**<br />
  1. **Clean up and start over (Except Users)**<br />
  Dumps the target and membershipCache table. Drops all database, and recreates them<br />
  Restore the target and membershipCache table into new databases<br />
  Cleans up all attachments
  1. **Clean up and start over (Everything)**<br />
  Drops all database, and recreates them<br />
  Cleans up all attachments
  1. **Uninstall Mobility**<br />
  Removes all mobility, and postgres RPMs<br />
  Removes all mobility, and postgres directories