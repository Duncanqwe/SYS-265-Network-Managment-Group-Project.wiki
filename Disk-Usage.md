### Python Script

* Had to create the disk python program by hand to be able to pull information about disk free space.
* The program also sees what percent of the disk is used and if it is over 75% it will start sending warnings.
* We used checks to run the script (look at sensu check)

### Ruby

* Ruby is another option but we decided against it since windows does not natively support it.
* It allows for a Windows Subsystem for Linux (WSL) that utilizes bash.
* It does require Windows 10.
* Helpful Links for Ruby:
* [Ruby Installtion](https://stackify.com/install-ruby-on-windows-everything-you-need-to-get-going/)
* [Integrating Ruby into a Windows Environment](https://www.digitalocean.com/community/tutorials/how-to-install-ruby-and-set-up-a-local-programming-environment-on-windows-10)