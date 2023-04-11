Tech Journals: Last Updated 4/11/2023


[Tech Journal #1]

Kalvin Zachhuber Mr. Ginter Net 150 1-20-2023 Tech Journal Lab 1

In this lab we used a plethora of commands to identify the systems ip, check connectivity within the network and to external sources, and get other network information through the command prompt.

Commands like ipconfig, tracert, and the ping command will all surely be used again. They are common but powerful commands.

Ran into no problems

[Tech Journal #2]

Kalvin Zachhuber Professor Ginter Net 150 1-27-2023 Tech Journal #2

In this lab, I learned how to access packet tracer and navigate it on a basic level. I learned how to use icons to represent switches and other things. Some obstacles I encountered were minor confusion when navigating through packet tracer, but the work itself was manageable. How do you deploy workstations and switches in Packet Tracer? Workstations and Switches can be deployed through the bottom icon menu and sub categories of different wires, workstations, etc. How do connect these devices with cables? By using the different types of cables found in the cable subcategory, different types of copper and other types of cable can be accessed. How do you access the command-line terminal on a Packet Tracer PC? By clicking on the pc, going to its desktop section, and clicking on the command prompt terminal.

[Tech Journal #3]

Kalvin Zachhuber Professor Ginter Net 150 1-27-2023 Tech Journal #3

In this lab, we used wireshark and the command prompt terminal to look at destination and source ip addresses/ mac addresses. As well as monitoring the ethernet connection from my workstation. What is a MAC address and what are its components? A Media Access Control (MAC) address is the unique hardware identifier of a NIC (Network Interface Card). A MAC address consists of two parts. The Block ID is the first six characters of a MAC address. The Device ID is the remaining six characters. The Block ID is unique to the manufacturer. - uwaterloo How to get a MAC address. The easiest way to find a MAC address is to open a command prompt and use the command ipconfig / all What is Wireshark and how to use it. Wireshark is a network monitoring tool that can be used to evaluate individual packets. How to find a protocol in Whireshark. To find a particular protocol in wireshark, you can search for a certain type of protocol, such as ICMP and see only results containing those protocols.

[Tech Journal #3.1]

Kalvin Zachhuber Professor Ginter NET 150 2-5-2023 Lab 3-1 Tech Journal

In this lab, I used wireshark and the command prompt to look at the ARP cache when it is pinged by another computer or from a VM. arp -d was an interesting command that cleared the arp cache, -d is most likely a command that will be used often. The largest problem I ran into during this lab was when I attempted to ping a different computer’s VM’s ip from my computer, in which case all my ping packets were lost. This was resolved by pinging the actual computers IP address.

Make sure to document among other things, how to dump your arp cache in linux (see videos from module 2) in linux. Make sure to reflect on this exercise as well.

I cleared my arp cache using the command arp -d, i did have to use the netsh command to clear my windows arp cache however.

[Tech Journal #3.2]

Kalvin Zachhuber Professor Ginter Net - 150 2 - 10 - 2023 Tech Journal 

In this lab we used wireshark in order to monitor the responses back and forth between two computers. The only commands really needed for this lab were ping and ipconfig, ipconfig in order to find the IP’s so I could use the ping command to communicate with my neighbors PC and vice versa. The largest problem I ran into was in attempting to ping the IP of my friends VM; this resulted in total packet loss and no response from the VM. Through this lab I established a better understanding of looking at individual packets as well as going over making a capture.

[Tech Journal #4.1]

Kalvin Zachhuber Professor Ginter Net 150 2-14-2023 Tech Journal 

In this lab I used packet tracer to monitor connections from four different PC’s on the same network. A command I used that I could see being useful is: show mac-address-table ; it displays the mac address and IP of all connected computers. I did not run into any problems.

[Tech Journal #4.2]

Kalvin Zachhuber Professor Ginter NET 150 2-14-2023 Tech Journal 

In this lab, we used an imported packet tracer file and then went into the set PC’s, applied IP’s, gateway addresses, subnet masks, and looked at source and destination mac addresses through the simulation option. There were no particular commands I found new / useful. The ping command was used however. How do you set the gateway address on a workstation in Packet Tracer? You click on the pc / switch you are setting the gateway address for, config, set the gateway to be static, and then input the gateway. How do you set the IP and subnet mask on different interfaces of a multilayer switch? You enter the config of the switch, and set the different IP and Masks underneath the different FA0 ports, FA 0 / 10 FA 0 / 11 for example How do you enter simulation mode in Packet Tracer? By pressing the simulation button in the bottom left ( and possibly entering no show mode but that may have been lab specific.)

How do you set which types of packets you want to see in Simulation Mode? You enter the edit filter button and you can select which filters for which type of packet.

[Tech Journal #4.3]

Kalvin Zachhuber Professor Ginter Net 150 2-14-2023 Tech Journal 4-3

In this lab, we again used packet tracer, however using a switch, router, and server as well as a laptop. We pinged the server from the laptop as well as looked at the details of the actual ping. Most of the commands were commands we have already used, and navigating through the IP setup for the server and things was similar to what we had done in 4-1 and 4-2. I did not run into any complications. Document the use of "Simulation Mode" Simulation mode was used in step two to analyze the source and destination mac address of the input from the laptops web browser. Document how to save configurations on routers Saving configurations on routers is simple, by rewriting a configuration it overrides previous values and takes whatever you have inputted and saves that. Enter useful Packet Tracer Tips/Tricks you pick up One of the more useful tips from Packet Tracer I learned today was the use of the simulation tool as a whole, it makes it very intuitive to filter packets and observe what is really happening in instances like pinging other devices on the server and things like that.

[Tech Journal #5.1]

Kalvin Zachhuber Professor Ginter NET 150 2-21-2023 Lab 5-1 Tech Journal: Routing

In this lab we used packet tracer to set up a three individual yet connected networks using 5 computers, a switch / hub, and router. We used the ping command to communicate between pc’s and networks. The largest problems I ran into during this lab was where to start with the default gateways and IP addresses for the different networks. The IP addresses for the router needed to be different according to the amount of bits (255’s) in the subnet mask, for example, 10.10.100.101 with the subnet of 255.255.0.0 would be on a different network as 10.11.100.101 with the same subnet because only ips with 10.11 will be put on the specific 255.255.0.0 network. Default gateways need to match the IP set for the router so it knows where it is headed essentially.

To connect to a router, we needed to set the default gateways == the IPv4 input at the ethernet F/0, F/1 location. Allowing the networks to connect to the router. Through using different subnets for each network, different networks were able to connect to the single router.

[Tech Journal #6.2]

Kalvin Zachhuber Professor Ginter Net 150 2-28-2023 Lab 6-2 Tech Journal 

In this lab we used packet tracer to assemble a triple network system representing the networks in Joyce, skiff, and foster hall. Each network was connected to two PC’s and were able to ping / connect to any PC on any network. I had difficulty understanding how bit size varied for the different gateways, but understood it after a brief explanation. Each bit increases the max number by 32. RIP was minorly confusing, as it is slightly just computer magic working rather than manual input. After inputting 192.168.0.0, the networks recognized the different gateways and things of that sort. Serial connections made sense as the part was needed for the connections necessary.

[Tech Journal #7.1] 

Kalvin Zachhuber Professor Ginter Net 150 3-10-2023 Lab 7.1 Tech Journal 

In this lab we again used packet tracer to simulate a network. This lab focused on connecting two routers cross continentally and connect all of the companies divisions. This lab focused on subnetting as well as for me learning RIP. This lab gave me trouble originally in getting the divisions cross continentally to be able to ping each other, my mistake was using the wrong networks for both routers, causing them to not be able to support the divisions they were hosting. Making the subnetting table prior to actually building it in packet tracer was very helpful for me and allowed me to get a better understanding of the topic as a whole. I was interested in the addition of a printer and a server.

[Tech Journal #10.1]

Kalvin Zachhuber Professor Ginter Net 150 3-31-2023 Lab 10.1 Tech Journal 

In this lab we used packet tracer and a given packet tracer file to use rip v2 routing. I used the following commands to do the following things: router rip: allowed me to configure the rip area of things, version 2: enabled ripv2 routing, the show ip route command: which brought up the connected networks on the rip for each router, and then the network: networkiphere command to specify which networks were directly connected to the router I was modifying. This lab was rather straightforward and I only had hiccups on small things that were not completely haltering. 

[Tech Journal #10.2] 

Kalvin Zachhuber Professor Ginter Net 150 4-4-2023 Lab 10.2 Tech Journal 

In this lab we used packet tracer to demonstrate how rip routing and static routing interact with one another and how a vlan interacts with a network linked by these routing types. We did not really use any commands but things to know: rip: insert all networks directly linked to that router. static: telling the routers the next hop to make and what network to take to reach that location. I got caught up a few times on small things in this lab like how to properly rip but figured them out with prof ginter help. I had another minor bump getting the test machine to ping pc's past pc1 but by adding some more rip I fixed it. 

[Tech Journal #11.1]

Kalvin Zachhuber Professor Ginter Net 150 4-11-2023 Lab 11.1 Tech Journal

In this lab we used packet tracer to simulate a three floor building with PC's from three different divisions on each floor, and each computer needed to only be able to talk to those within its division. We first made three vlans to put each division on, and then configured the ports to only receive from certain vlans. Then, we made the GIG ports on the switch into TRUNK ports so they could receive / transmit data from multiple VLANS.

[Tech Journal #11.2]

Kalvin Zachhuber Professor Ginter Net 150 4-11-2023 Lab 11.2 Tech Journal 

In this lab, we took our previous 11.1 packet tracer file and configured the router to allow for all of the VLANS to ping each other. We did this by removing the native encapsulation on fastethernet/0 for the router, and telling it the default ip address to go by. 