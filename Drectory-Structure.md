ACTUAL STRUCTURE

workspace/

   staging/

      hosts                # inventory file for staging environment like ansible

      hostdata/            # server descriptions [created while provisiong server from DO/other]

      group_vars/

         digitalocean.yaml # digital ocean api token

         <more>            # ..
