# Cisco

## CCNA 1: Introduction to Networks


## CCNA 2: Switching, Routing and Wireless Essentials

**1.3.6 - Configure SSH**
```
S1# show ip ssh                                # verify SSH support
S1(config)# ip domain-name cisco.com           # configure the IP domain
S1(config)# crypto key generate                # generate RSA key pairs
S1(config)# username admin secret ccna         # configure user authentication
S1(config)# line vty 0 15                      # configure the vty lines
S1(config-line)# transport input ssh
S1(config-line)# login local
S1(config-line)# exit
S1(config)# ip ssh version 2                   # enable SSH version 2
```

## CCNA 3: Enterprise Networking, Security, and Automation

