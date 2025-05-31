# Cisco

## CCNA 1: Introduction to Networks


## CCNA 2: Switching, Routing and Wireless Essentials

**1.1.6 - Switch SVI Configuration Example**

```
Step 1 - Configure the Management Interface
S1# configure terminal                                     # enter global configuration mode
S1(config)# interface vlan 99                              # enter interface configuration mode for the SVI
S1(config-if)# ip address 172.17.99.11 255.255.255.0       # configure the management interface IPv4 address
S1(config-if)# ipv6 address 2001:db8:acad:99::11/64        # configure the management interface IPv6 address
S1(config-if)# no shutdown                                 # enable the management interface
S1(config-if)# end                                         # return to the privileged EXEC mode
S1# copy running-config startup-config                     # save the running config to the startup config
```

**1.3.6 - Configure SSH**
```
S1# show ip ssh                                            # verify SSH support
S1(config)# ip domain-name cisco.com                       # configure the IP domain
S1(config)# crypto key generate                            # generate RSA key pairs
S1(config)# username admin secret ccna                     # configure user authentication
S1(config)# line vty 0 15                                  # configure the vty lines
S1(config-line)# transport input ssh
S1(config-line)# login local
S1(config-line)# exit
S1(config)# ip ssh version 2                               # enable SSH version 2
```

## CCNA 3: Enterprise Networking, Security, and Automation

