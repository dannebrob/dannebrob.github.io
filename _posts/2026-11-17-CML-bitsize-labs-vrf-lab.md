---
title: "Vrf lab (CML-bitsize-labs)"
categories: ["vrf"]
source_repo: "CML-bitsize-labs"
source_path: "labs/vrf/vrf-lab.md"
---

Lorem ipsum dolor sit amet, consectetur adipiscing elit. Sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. 
# [HEADER]
You will find all the labs in the Bitsize series on my Github, link to repo: [CML-bitsize-labs](https://github.com/dannebrob/CML-bitsize-labs/tree/main).

## Learning Objectives

Learn more about VRF in my CCNP notebook on github: [CCNP Study Notes](https://github.com/dannebrob/CCNP-study-notes)

## Lab Overview


## Lab Instructions
1. **Setup**: Clone the lab repository and navigate to the [Github repo](https://github.com/dannebrob/CML-bitsize-labs/tree/main/labs/vrf). Review the provided startup configurations for the routers in the lab topology.
2. **Configuration**: Import the cml_import.yaml file into the CML environment. 
Follow the instructions in the Lab Tasks to configure VRF on the appropriate routers. Use the CLI to apply the necessary commands and verify your configuration.
3. **Testing**: Ping all host from your external MGMT pc, 

## Lab Tasks
1. **Identify the Networks**: Review the network topology and identify the routers and switches. 

2. **Configurations**: 
    - **Task 1: Configure VRF for Management**
    - **Task 2: Configure VRF for Teams, DEV-A and DEV-B**
    - **Task 3: Configure OSPF on R001 and R002**
    - **Task 4: Configure VLAN for DEV-A and DEV-B**

4. **Verify Configuration**:
   [words]
   
   ``
   show etherchannel summary          ! Po1 RU, both members P
   ping vrf A 172.16.10.2             ! from PE001
   show ip ospf neighbor              ! neighbour on Po1.10, state FULL
   show ip route vrf A                ! 192.168.2.0/24 learned via OSPF on PE001
  ``
6. **Test Connectivity**: 

## Walkthrough
This is a walkthrough of the lab, where you can find the commands and steps to complete the lab tasks. It is recommended to attempt the lab on your own before referring to the walkthrough.

**Identify the Networks**:

**Configurations**:
Task 1: Configure VRF for Management

To be able to remotely connect to the hosts and from a SSH connection configure the rest of the config we will use a boilderplate of code, with some small adjustments for each router and switch.
The parts we will need to configure is much the same on the two routers and two switches:
Hostname, ip domain, vrf for management, a physical port, VRF default route, secret, admin account, crypto and enable ssh on vty.
It can look something like this:

```
! replace xxx with correct values
!
hostname PExxx
!
no ip domain lookup
ip domain name lab.local
!
vrf definition MGMT
 address-family ipv4
 exit-address-family
!
interface Ethernet0/0
 description MGMT to external connector
 vrf forwarding MGMT
 ip address 10.10.10.xxx 255.255.255.0
 no shutdown
!
ip route vrf MGMT 0.0.0.0 0.0.0.0 10.10.10.xxx
!
enable secret LabEnable123!
username admin privilege 15 secret LabNetops123!
!
crypto key generate rsa modulus 2048
ip ssh version 2
!
line con 0
 logging synchronous
line vty 0 4
 login local
 transport input ssh
 exec-timeout 15 0
```



Task 2: Configure VRF for teams, DEV-A and DEV-B teams

We need two VRFs, one for DEV-A and one for DEV-B departments. This will we configure on the R1 and R2 routers.
In the CLI write: 
```
vrf definition DEV-A
address-family ipv4
exit-address-family

vrf definition DEV-B
address-family ipv4
exit-address-family
```
Then we need to 




**Verify Configuration**: 

## Resources
- [Cisco OSPF Documentation](https://www.cisco.com/c/en/us/support/docs/ip/open-shortest-path-first-ospf/13684-12.html)
- [Cisco OSPF Configuration Guide](https://www.cisco.com/c/en/us/support/docs/ip/open-shortest-path-first-ospf/13684-12.html)
- [Cisco OSPF Summarization Documentation](https://www.cisco.com/c/en/us/support/docs/ip/open-shortest-path-first-ospf/13684-12.html)
