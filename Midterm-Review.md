Midterm Review 

TOPOLOGIES: 

![image](https://user-images.githubusercontent.com/113249152/223313743-886f083a-39cf-4fdf-a36d-7ad34e431062.png)
Star: each device on the network 



![image](https://user-images.githubusercontent.com/113249152/223313856-1af0ecee-ad73-4309-8b88-9312db9838cd.png)
Mesh: network setup where each

Bus: All The Workstations, servers


(Advantages) It is easy to connect a device to the network. 
It is cheaper than other network options. 
The failure of one station does not affect the rest of the network. 
No hubs or switches are required.
Extensions can be made to the network.
(Disadvantages)

![image](https://user-images.githubusercontent.com/113249152/223319787-f752672e-6f49-452d-8ed5-00addd685f60.png)
Ring:data packet on the network 



**Layers of OSI Model**


![image](https://user-images.githubusercontent.com/113249152/223315884-65bf95d5-d0ad-436c-8d83-a02b32d0f93c.png)
Overview:

Routers operate at level 3 and make decisions based on the IP address
Switches operate at level 2, IP, MAC, addresses

Application Layer: The application layer allows users to send each other files through a network. The file transfer can occur over the internet between different networks or within the same network. The application layer also is the layer that allows users to access files, such as from cloud-based storage or from a database.. Programs such as word

Data Link Layer: The data link layer is responsible for multiplexing data streams, data frame detection, medium access, and error control. It ensures reliable point-to-point and point-to-multipoint connections in a communication network.. is considered the media 

Physical Layer:  is the lowest layer of the OSI model and provides hardware security. This layer is responsible for the actual physical connection between the devices by identifying the equipment involved in the data transfer. Layer 1 defines the hardware equipment, cabling, wiring, frequencies and pulses.. provides the electrical 

Network Layer: The network layer is responsible for packet forwarding including routing through intermediate routers, since it knows the address of neighboring network nodes, and it also manages quality of service (QoS), and recognizes and forwards local host domain messages to the Transport layer (layer 4). The data link layer (layer 2) is responsible for media access control, flow control and error checking.. adds a header that 

The network layer provides the functional and procedural means of transferring variable-length data sequences from a source to a destination host via one or more networks, while maintaining the quality of service functions.

**Reserved Private Network IP's**
10.0.0.0/8
192.168.0.0/24
172.16.0.0/20


**Length of Addresses**
IPV4:32 bits
IPV6:128 bits
MAC: 48 bits

**CIDR CONVERSION RATES**


![image](https://user-images.githubusercontent.com/113249152/223320641-fcab206d-814f-4f61-abe3-7ab23ae0754b.png)



**Subnetting**

To use the host's formula, let's first look at a simple example. Say you plan to use the IP address space 192.168.0.0. Currently, you have a small network subnet with 20 hosts. This network will grow to 300 hosts within the next year, however, and you plan to have multiple locations of a similar size in the future and need to enable them to communicate using this address space.

With a single network subnet and only 20 hosts, the simplest thing to do would be to use 255.255.255.0 as your subnet mask. This would mean you would have 192.168.0.1 through 192.168.0.254 for your hosts. The address 192.168.0.0 is reserved as the network subnet identifier, and 192.168.0.255 is reserved for the network broadcast address.

Step 2. Convert to binary
Before you decide to use this subnet mask, however, let's apply the host's formula to it. To use the host's formula in this scenario, you take the subnet mask 255.255.255.0 and [convert it to binary](https://www.techtarget.com/searchnetworking/tip/Binary-to-decimal-conversion). This would give you: 111111111 11111111 11111111 00000000.

As you can see, there are eight 0s in the subnet mask. To use this with the host's formula, you would calculate 28 - 2. This comes to 256 minus the 2 reserved addresses, or 254. So, with the subnet mask specified, you will get 254 usable hosts. This would suit your 20-user network now but won't support your future network expansion to 300 hosts.

Step 3. Calculate the total number of hosts per subnet
You should plan ahead and choose the best subnet mask the first time. This prevents you from having to go back later and change all the IP addresses on this network. Adding 1s to the subnet mask means you get fewer hosts per network subnet but more network subnets. If you remove 1s from the subnet mask, you get more hosts per network but fewer networks. The latter is what we need to do.

To do this, let's take away one of the 1s to make our subnet mask:

11111111 11111111 11111110 0000000

In decimal number, or dotted quad representation, this is 255.255.254.0.

This means you have nine 0s in the host portion of the subnet mask. To apply the host's formula with this subnet mask, we'd calculate 29 - 2. The number of usable host IP addresses is 512 minus 2, or 510. This would definitely suit a 20-user network now and future network and host expectations of 300 hosts.

Considering that information, we know the most efficient subnet mask for the network is 255.255.254.0. The valid host address range for each subnet must be written as two ranges, due to the limitations of writing the addresses as dotted quads. The first IP subnet would be 192.168.0.1 through 192.168.0.255 and 192.168.1.0 through 192.168.1.254. Note that 192.168.0.0 identifies the subnet, and 192.168.1.255 is the network broadcast address.

That is how you arrive at the total of 510 usable hosts.


![image](https://user-images.githubusercontent.com/113249152/223462711-6d669f65-3dac-4307-b6e4-62c2841e7b8b.png)


**Subnetting Calculator Snip**


![image](https://user-images.githubusercontent.com/113249152/223463284-b7d848a5-89e5-4513-814e-58a0c91ff6da.png)


**Subnetting Snip 2**


![image](https://user-images.githubusercontent.com/113249152/223463546-c0966b68-0f94-4697-a7f9-08cfaf18f203.png)


**LAST BIT OF RANDOM NET FACTS**

arp is used to translate between ip and mac address

host sends an arp request to all machines in its broadcast domain

Subnet ID bits come from the HOST ID of a IP

IF you want to create 5 subnets, 3 HOST ID bits will be needed

NAT translates from one IP space to another

Host ID is the unique bit at the end of an IP, for example: 192.168.1.4, 192.168.1.5,192.168.1.6 ||The host ID would be .4,.5,.6 as they indentify the unique device. 

**Host ID and Network ID**

Classes

![image](https://user-images.githubusercontent.com/113249152/223471706-b066d8b0-ecd0-48bc-87d6-7d2e4d90eb77.png)


Network ID Based on Classes

![image](https://user-images.githubusercontent.com/113249152/223471876-4af15e75-9236-4076-bbe2-fdbd04e79b0b.png)

`
<html>
<head>
	<title>IPv4 Subnet Mask Converter</title>
	<script>
		function convertToSubnetMask() {
			// Get the user's input
			var ipAddress = document.getElementById("ip-address").value;
			
			// Convert the IP address to a subnet mask
			var subnetMask = "";
			var octets = ipAddress.split(".");
			for (var i = 0; i < octets.length; i++) {
				var binaryOctet = parseInt(octets[i], 10).toString(2);
				subnetMask += ("00000000" + binaryOctet).slice(-8);
			}
			subnetMask = subnetMask.replace(/0+$/g, "");
			subnetMask = subnetMask.replace(/1/g, "255");
			subnetMask = subnetMask.match(/.{1,8}/g).join(".");
			
			// Display the subnet mask to the user
			document.getElementById("subnet-mask").innerHTML = subnetMask;
		}
	</script>
</head>
<body>
	<h1>IPv4 Subnet Mask Converter</h1>
	<form>
		<label for="ip-address">Enter an IPv4 address:</label>
		<input type="text" id="ip-address" name="ip-address"><br><br>
		<input type="button" value="Convert" onclick="convertToSubnetMask()"><br><br>
		<label for="subnet-mask">Subnet Mask:</label>
		<span id="subnet-mask"></span>
	</form>
</body>
</html>
`





