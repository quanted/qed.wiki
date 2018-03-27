## red hat subscription details
    cat /etc/redhat-release # version
    # https://access.redhat.com/solutions/253273
    subscription-manager register --username <username> --password <password>
    subscription-manager list --available --all
    subscription-manager attach --pool=<poolID>