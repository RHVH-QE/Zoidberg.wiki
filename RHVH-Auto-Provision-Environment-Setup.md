# Prerequisites

- private / isolated network is recommended
- Cobbler
- 1 Server (can be real hardware or virtual machine)
- bare-metal test machines, each of them should at least has 2 NICs installed. one connected to public network(internet access), another connected to the private network(which has cobbler and PXE server)

# Setup Cobbler Server

Follow this detailed [official guide](http://cobbler.github.io/manuals/quickstart/)

# Setup Power Management 

if the test machines are managed by [Beaker](https://beaker.engineering.redhat.com/), then make sure the server has the valid `kerberos` ticket, check the output

```
$> klist
```
and also make sure all the test machines reserved by the beaker users that used to generate the `kerberos` ticket on the Server, then check with follow cmd

```
$> bkr whoami
$> bkr bkr system-power --action reboot [beaker_name_of_test_machine]
```
make sure no error ouput and test machines rebooted after command executed

# Setup Auto Provision Helper Application

[Source Code](https://github.com/RHVH-QE/Zoidberg/tree/v42)

this application is designed primarily for full automation test against RHVH build
So for only auto provision RHVH, only following part is needed

- [cobbler - make auto provision-able system](https://github.com/RHVH-QE/Zoidberg/blob/v42/auto_rhvh/cobbler.py)
- [beaker - power on/off](https://github.com/RHVH-QE/Zoidberg/blob/v42/auto_rhvh/beaker.py)
- [kickstart - dynamic generate kickstart file for rhvh auto-installation](https://github.com/RHVH-QE/Zoidberg/blob/v42/auto_rhvh/kickstarts.py)
