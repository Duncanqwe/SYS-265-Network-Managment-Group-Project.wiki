**Installing and Setting up Sensu Agents**
* Agents are supported on Ubuntu/Debian, RHEL/CentOS, Windows, and Docker.
## Linux
1. Add the Sensu repository
* `curl -s https://packagecloud.io/install/repositories/sensu/stable/script.rpm.sh | sudo bash`

2. Install the sensu-go-agent package
* `sudo yum install sensu-go-agent`

3. Configure Sensu Agent and Start it
* Configure with sensu-agent start or an `/etc/sensu/agent.yml` file (recommended) 

4. Copy the config template from the docs
* Linux: sudo curl -L https://docs.sensu.io/sensu-go/latest/files/agent.yml -o /etc/sensu/agent.yml
* The agent.yml film can be located at:
  * Linux: /etc/sensu/agent.yml
* Change the "name", "namespace", "backend-url", "user", and "password" fields to represent your information.
* NOTE: the "backend_url" field needs the "ws://" format or it will fail.

5. Start sensu-agent using a service manager
* service sensu-agent start
* for a complete configuration and list of flags go [here](https://docs.sensu.io/sensu-go/latest/observability-pipeline/observe-schedule/agent/#configuration-via-flags)

6. Keepalive Events
* To confirm that the agent is registered with Sensu and is sending keepalive events, open the entity page in the web ui or run sensuctl entity list

## Windows

### Download

1. Download the Sensu agent for Windows amd64
* `Invoke-WebRequest https://s3-us-west-2.amazonaws.com/sensu.io/sensu-go/6.2.5/sensu-go-agent_6.2.5.4040_en-US.x64.msi  -OutFile "$env:userprofile\sensu-go-agent_6.2.5.4040_en-US.x64.msi"`

2. Or for Windows 386
* `Invoke-WebRequest https://s3-us-west-2.amazonaws.com/sensu.io/sensu-go/6.2.5/sensu-go-agent_6.2.5.4040_en-US.x86.msi  -OutFile "$env:userprofile\sensu-go-agent_6.2.5.4040_en-US.x86.msi"`

3.Install the Sensu agent
* `msiexec.exe /i $env:userprofile\sensu-go-agent_6.2.5.4040_en-US.x64.msi /qn`

4. Or via Chocolatey
* `choco install sensu-agent`

### Configure and start

1. Example agent
* Copy the example agent config file from %ALLUSERSPROFILE%\sensu\config\agent.yml.example
* (default: C:\ProgramData\sensu\config\agent.yml.example) to C:\ProgramData\sensu\config\agent.yml)
* `cp C:\ProgramData\sensu\config\agent.yml.example C:\ProgramData\sensu\config\agent.yml`\

2.Change to the sensu\sensu-agent\bin directory where you installed Sensu
* `cd 'C:\Program Files\sensu\sensu-agent\bin'`

3. Run the sensu-agent executable
* `./sensu-agent.exe`

4.Install and start the agent
* `./sensu-agent service install`
