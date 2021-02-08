Here are some issues we ran into, along with what we did to fix them. 

### "Access Denied" when attempting to install Sensu Service on Windows.
* If you get this error, try running the command through an admin Command Line session, rather than Powershell. 

### Sensu service gets a timeout error on Linux
* To fix this error, go to the path listed under the "Loaded" field in systemctl status
* For us it was `/usr/lib/systemd/system/sensu-agent.service"`
* Edit the file and comment out the "Restart" line. 

### Sensu Permission Denied Linux start error. 
* If you get a permission error when trying to start on Linux, ensure that the user "sensu" has access to the `/var/cache/sensu/sensu-agent/` folder.