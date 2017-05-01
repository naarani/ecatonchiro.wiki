# Create a token inside DigitalOcean

1. [Create an account or simply login](https://m.do.co/c/12141590c48e). _P.S. This link set a referral._

1. Select API menu

1. Select GENERATE NEW TOKEN

1. Insert a name then save and copy the token to the clipboard 

# Save the token inside the var yaml file

the token should be save in _workspace/staging/group_vars/digitalocean.yaml_

syntax:

    digitaloceanToken: _insertTokenHere_

# Run Selene V digitalocean example

1. build Selene V

1. execute 

    java -jar selenev -wk:workspace/staging examples/digitalocean/provisionServer.yaml


