### Known Issues

* **Mobility fails to shutdown or startup**<br />
When running rcgms (or rcdatasync) while dsapp is running on another screen, the services report they failed to shutdown or startup.<br />
This is problem with the gms (or datasync) script, as it looks for any python PID in the /opt/novell/datasync path.<br />
dsapp will need to be shutdown, or the services started/shutdown one agent at a time from the /etc/init.d/datasync-* scripts
<br /><br />
* **Upgrade dsapp on SLES 12 removes libpython2.6.so.1.0**<br />
Upgrading dsapp to v240 or v239 on SLES 12 will remove the libpython2.6.so.1.0 library<br />
This problem has been resolved in dsapp v241 or newer RPMs. It can also be corrected by reinstalling the current RPM
<br /><br />
* **Man pages outdated**<br />
The dsapp man pages are outdated with old switches, refer to the dsapp --help for current switches