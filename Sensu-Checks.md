* In order to perform our disk usage check utility, we made use of Sensu Checks.
* Checks are essentially scheduled commands that are run on the cli interface on each connected device.  
* In the web UI, navigate to your Namespace and select "Checks" under the Configuration dropdown menu. 
* From here, you can create new checks.  The Command field is where you put the command you want run.
* In the subscriptions menu, put the entity name or group name you want the script to apply to.  
* When an check triggers, the output will be filed under the Events tab. 
* More info on Checks and their uses can be found [here.](https://docs.sensu.io/sensu-go/latest/observability-pipeline/observe-schedule/checks/)