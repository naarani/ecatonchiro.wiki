# Create a token inside DigitalOcean

1. [Create an account or simply login](https://m.do.co/c/12141590c48e). _P.S. This link set a referral._

1. Select API menu

1. Select GENERATE NEW TOKEN

1. Insert a name then save and copy the token to the clipboard 

# Save the token inside the var yaml file

the token should be save in _workspace/staging/group_vars/digitalocean.yaml_

syntax:

    digitaloceanName: _insert name here_
    digitaloceanToken: _insert token here_

# Run Selene V digitalocean example

### build Selene V

use gradle

### change/check provisionig options 

the example file is 'examples/digitalocean/provisionServer.yaml'

         - name: provision server

           provisionDigitalOcean: --nr 2 --region fra1 --distro fra1/centos-7-x64 --hardware 2gb"

_nr_ is the number of server requested

_region_ is the region (frankfurt 1 is the default)

_distro_ should be changed from time to time checking images available from digitalocean

_hardware_ refers to droplet dimension from digitalocean available options

### execute 

    java -jar selenev --wk workspace/staging examples/digitalocean/provisionServer.yaml


