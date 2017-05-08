to see a working example of user, when and include commands, check examples/basic/shell.yaml

## include
shell.yaml includes conditionalServerCreation.yaml

- include: ../digitalocean/conditionalServerCreation.yaml


## when
conditionaServerCreation.yaml runs only on valide when sentence (no hosts configures)

- name: provision server
  provisionDigitalOcean: --nr 1 --region fra1 --distro fra1/centos-7-x64 --hardware 512mb
  when: "{{ nohosts }}"

## user command 

- name: create sudoer user
  user: --name workeruser --sudoer --generate_ssh_key --public_ssh_private_key --password {{ workUserPwd }}
