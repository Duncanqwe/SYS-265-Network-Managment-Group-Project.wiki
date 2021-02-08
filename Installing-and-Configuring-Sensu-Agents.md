**Installing and Setting up Sensu Agents**
* Agents are supported on Ubuntu/Debian, RHEL/CentOS, Windows, and Docker._

1. Add the Sensu repository
* `curl -s https://packagecloud.io/install/repositories/sensu/stable/script.rpm.sh | sudo bash`

2. Install the sensu-go-agent package
* `sudo yum install sensu-go-agent`

3. Configure Sensu Agent and Start it
* Configure with sensu-agent start or an /etc/sensu/agent.yml file (recommended) 

4. Copy the config template from the docs
* Linux: sudo curl -L https://docs.sensu.io/sensu-go/latest/files/agent.yml -o /etc/sensu/agent.yml
* Windows: cp C:\ProgramData\sensu\config\agent.yml.example C:\ProgramData\sensu\config\agent.yml
* The agent.yml film can be located at:
  * Linux: /etc/sensu/agent.yml
  * Windows: C:\ProgramData\Sensu\config\agent.yml
* Change the "name", "namespace", "backend-url", "user", and "password" fields to represent your information.
* NOTE: the "backend_url" field needs the "ws://" format or it will fail.

5. Start sensu-agent using a service manager
* service sensu-agent start
* for a complete configuration and list of flags go [here](https://docs.sensu.io/sensu-go/latest/observability-pipeline/observe-schedule/agent/#configuration-via-flags)

6. Keepalive Events
* To confirm that the agent is registered with Sensu and is sending keepalive events, open the entity page in the web ui or run_ sensuctl entity list

7. To run an example event run the following in the events API: 
curl -X POST \  
-H 'Content-Type: application/json' \  
-d '{  
  "check": {  
    "metadata": {  
      "name": "check-mysql-status"  
    },  
    "status": 1,  
    "output": "could not connect to mysql"  
  }  
}' \  
http://127.0.0.1:3031/events
* To make an ok event change the status to 0, or change the output to connected to mysql for a different event