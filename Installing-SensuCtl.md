**Installing Sensuctl If you would rather a command-line:**
### Linux
1. sensuctl
* command-line tool for managing resources within Sensu.
* It calls Sensu’s HTTP API to create, read, update, and delete resources, events, and entities.

2. Add the Sensu repository
* `curl https://packagecloud.io/install/repositories/sensu/stable/script.rpm.sh | sudo bash`

3. Install the sensu-go-cli package
* `sudo yum install sensu-go-cli`

4. To start using sensuctl, run sensuctl configure and log in with your user credentials, namespace, and Sensu backend URL.
 * Use the following code to configure sensuctl with default values
* `sensuctl configure -n --username 'YOUR_USERNAME' --password 'YOUR_PASSWORD' --namespace default --url' http://127.0.0.1:8080'`
* The -n flag triggers non-interactive mode
* Run `sensuctl config view` to see your user profile

5. Change the default admin password
* `sensuctl user change-password --interactive`

### Windows
1. Download the installer.
* `Invoke-WebRequest https://s3-us-west-2.amazonaws.com/sensu.io/sensu-go/6.2.5/sensu-go_6.2.5_windows_amd64.zip  -OutFile C:\Users\Administrator\sensu-go_6.2.5_windows_amd64.zip`

2. To start using sensuctl, run sensuctl configure and log in with your user credentials, namespace, and Sensu backend URL.
 * Use the following code to configure sensuctl with default values
* `sensuctl configure -n --username 'YOUR_USERNAME' --password 'YOUR_PASSWORD' --namespace default --url' http://127.0.0.1:8080'`
* The -n flag triggers non-interactive mode
* Run `sensuctl config view` to see your user profile