## # Welcome to the NordVPN_Parser wiki!

Python parser for NordVPN server configs (udp and tcp settings). This script automates download of and formatting of the OpenVPN udp/tcp config scripts provided by NordVPN for dd-wrt routers from a easy to use python commandline and loads it to your DD-WRT routers in a single step.

Use this together with DD-WRT NordVPN scripts provided by https://tobsetobse.github.io/DD-WRT_NordVPN/

### How to use these scripts

The NordVPN_Parser scripts downloads the udp or tcp config files for the servers in NordVPN, parses them and places them in appropriate files and directory automatically. It creates a CA Cert file, TLS Auth Key file and openvpn.conf file which is all that is required to run the VPN service.
 
Python ver 3.7.2