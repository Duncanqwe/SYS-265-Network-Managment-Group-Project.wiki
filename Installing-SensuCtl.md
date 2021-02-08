**Installing Sensuctl If you would rather a command-line:**

1. _sensuctl_
* command-line tool for managing resources within Sensu.
* It calls Sensu’s HTTP API to create, read, update, and delete resources, events, and entities.

2. _Add the Sensu repository_
* `curl https://packagecloud.io/install/repositories/sensu/stable/script.rpm.sh | sudo bash`

3. _Install the sensu-go-cli package_
* `sudo yum install sensu-go-cli`

4. _To start using sensuctl, run sensuctl configure and log in with your user credentials, namespace, and Sensu backend URL._
 * _Use the following code to configure sensuctl with default values_
* `sensuctl configure -n --username 'YOUR_USERNAME' --password 'YOUR_PASSWORD' --namespace default --url' http://127.0.0.1:8080'`
* _The -n flag triggers non-interactive mode_
* _Run `sensuctl config view` to see your user profile_

5. Change the default admin password
* `sensuctl user change-password --interactive`