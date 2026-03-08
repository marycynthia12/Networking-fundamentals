Question 1 

The OSI Model
The OSI (Open Systems Interconnection) Model is a way of explaining how data moves from one device to another on a network.
Instead of everything happening at once, the OSI model breaks the communication into seven different layers, where each layer has a specific job.
We can think of it like 

Application: I decide to send a package

Presentation: The package is wrapped properly

Session: The Communication between I the sender and courier

Transport: The Package is divided into manageable or smaller shipments

Network: Courier chooses the best route

Data Link: Package moves between local delivery centers

Physical: Truck, airplane, or bike physically transports it.
All these steps work together to make sure the package arrives safely.

The 7 OSI Layers (with Simple Examples)

Layer: 7 Application layer: This layer interacts with the user and applications.
Example: Typing a website address into my browser to load a webpage.

Layer: 6 Presentation layer: Formats and secures the data.
Example: Encryption used when visiting a secure website (HTTPS). The presentation layer encrypts my data to keep it safe When i visit a secure website with Https

Layer: 5 Session: Starts and manages communication sessions.
Example: Makes sure I stay logged into a website, keeps me logged in while I browse different pages.

Layer: 4 Transport: Makes sure data is delivered correctly.
Example: Ensuring the file i download completes successfully. When downloading a file, TCP checks that all pieces arrive correctly and re-sends any missing data.

Layer: 3 Network: Handles IP addresses and routing.
Example: Routers deciding how data travels across the internet. My router sends my request across the internet to the correct website server using the website’s IP address.

Layer: 2 Data link: Transfers data between devices on the same network.
Example: Communication between devices on a Wi-Fi network. My laptop sends data to the Wi-Fi router using its MAC address.

Layer: 1 Physical: Sends the actual signals through cables or wireless signals.
Example: My laptop connects to my home Wi-Fi router so it can access the internet.

Question 2

Example Subnet Calculation: 
First, I identified the IP address and subnet mask I'm working with.
Given network:
192.168.1.0/24

IP Address: 192.168.1.0

Subnet Mask: 255.255.255.0

CIDR Notation: /24

 Note: The network has 256 total IP addresses (0–255).
 
We want to divide it into 4 smaller subnets. To do this, we borrow 2 bits from the host portion, which gives us a new subnet mask: /26

255.255.255.192

Then I Go to calculator.net subnet calculator

I Input the network information. IP Address: 192.168.1.0 Subnet Mask: 255.255.255.0

Then adjust the CIDR prefix to create the number of subnets needed.

Since we want 4 subnets, we borrow 2 bits. New Prefix: /26

New Subnet Mask: 255.255.255.192

The subnet calculator produced a list of smaller networks.

Subnetting Results
Original Network: 192.168.1.0/24
Number of Subnets Required: 4
New Subnet Mask: 255.255.255.192 (/26)

Subnet 1
Network Address: 192.168.1.0
Usable Host Range: 192.168.1.1 – 192.168.1.62
Broadcast Address: 192.168.1.63

Subnet 2
Network Address: 192.168.1.64
Usable Host Range: 192.168.1.65 – 192.168.1.126
Broadcast Address: 192.168.1.127

Subnet 3
Network Address: 192.168.1.128
Usable Host Range: 192.168.1.129 – 192.168.1.190
Broadcast Address: 192.168.1.191

Subnet 4
Network Address: 192.168.1.192
Usable Host Range: 192.168.1.193 – 192.168.1.254
Broadcast Address: 192.168.1.255

Note: Each subnet can support 62 usable devices.

Question 3

How TCP/IP Works in Real Life (Loading a Web Page)
When we type a website into our browser, such as:
www.example.com

Several networking processes happen in the background to load the webpage.

Step 1: Application Layer: 
The web browser sends a request using HTTP or HTTPS asking the server for the webpage.

Step 2: Transport Layer:
The TCP protocol breaks the data into smaller pieces called packets and ensures they arrive correctly and in the right order.

Step 3: Internet Layer: 
The IP protocol adds the sender and receiver's IP addresses so the data knows where to go on the internet.
Routers help forward the packets to the correct destination.

Step 4: Network Access Layer: 
Finally, the data travels through physical connections such as:
Wi-Fi
Ethernet cables
Fiber optic networks

Once the data reaches my device, the packets are reassembled and the webpage appears on my screen.
