# Table of Contents
- [NetPractice: Discover the Basics of Networking](#netpractice-discover-the-basics-of-networking)
- [📝 Project Goal](#-project-goal)
- [🛠️ Key Networking Concepts](#-key-networking-concepts)
	- [🔍 CIDR Notation Quick Reference](#-cidr-notation-quick-reference)
	- [Resources](#resources)
- [💻 Project Procedure](#-project-procedure)
- [🧠 Hints for Levels](#-hints-for-levels)
	- [Level 1](#level-1)
	- [Level 2](#level-2)
	- [Level 3](#level-3)
	- [Level 4](#level-4)
	- [Level 5](#level-5)
	- [Level 6](#level-6)
	- [Level 7](#level-7)
	- [Level 8](#level-8)
	- [Level 9](#level-9)
	- [Level 10](#level-10)
- [🚫 Evaluation Rules](#-evaluation-rules)

# NetPractice: Discover the Basics of Networking
This project, NetPractice (Version: 4.0 ), is a general practical exercise designed to help you discover the fundamentals of networking. It involves configuring small-scale, simulated networks to ensure they operate correctly.

# 📝 Project Goal
The main objective is to solve networking problems by configuring 10 levels (exercises) in the training interface until the non-functional network diagram works properly. You must understand how TCP/IP addressing functions to successfully complete the project.

# 🛠️ Key Networking Concepts
To configure the networks, you need to understand the following concepts:

Concept | Description | Details
|---|---|---|
| Network/Subnet | Two machines must be on the same<br> network to connect. |  |
| IPv4 Address | A 32-bit address. A valid address range is<br> $0-255$ in each of the four octets. |  |
| Reserved IP Addresses | IP addresses that cannot be assigned to<br> a host for communication: | Network Address (first IP in a subnet),<br> Broadcast Address (last IP in a subnet),<br> Loopback Addresses ($127.0.0.0$ to<br> $127.255.255.255$). |
| Private IP Addresses | Reserved for local networks, devices on<br> the same network only. | Ranges: 192.168.0.0 - 192.168.255.255,<br> 172.16.0.0 - 172.31.255.255, 10.0.0.0 -<br> 10.255.255.255. |
| Subnet Mask | A 32-bit address used to distinguish<br> between the network address and the<br> host address within an IP address. | Example: $255.255.255.128$ is also noted as<br> /25 in CIDR notation. |
| Route | Contains a destination (IP network<br> address with mask) and a next hop (IP<br> address of the next gateway/router<br> interface). | Default Destination is $0.0.0.0/0$. |
| Switch | Connects devices within the same network. |  |
| Router | Connects devices from different networks. | A router can be seen as having multiple<br> interfaces, each belonging to a different<br> network. |                                                 |

## 🔍 CIDR Notation Quick Reference
The CIDR notation is determined by the number of bits representing the network address:

Mask's Last Octet | CIDR Notation | Subnets Available
|---|---|---|
0 | /24 | 1
128 | /25 | 2
192 | /26 | 4
224 | /27 | 8
240 | /28 | 16
248 | /29 | 32
252 | /30 | 64
254 | /31 | 128
255 | /32 | 256

## Resources
* [Packet Traveling - How Packets Move Through a Network](https://www.youtube.com/watch?v=rYodcvhh7b8)
* [You Suck at Subnetting](https://youtube.com/playlist?list=PLIhvC56v63IKrRHh3gvZZBAGvsvOhwrRF&si=MqCak2B7mSix0EwZ)

# 💻 Project Procedure
1. Download and Extract: Download the attached file from the project page and extract the contents.
2. Launch Interface: Open the index.html file in your web browser.
3. Login: Enter your login in the field for the practice version, or leave it empty for the 'correction' version.
4. Configuration: For each level, a non-functional network diagram appears. Adjust the unshaded fields to make the network configuration correct and functional.
5. Verification: Use the [Check again] button to verify your configuration. Logs at the bottom of the page can help you debug.
6. Export Configuration: Upon successfully completing a level, a [Next level] button appears. Before proceeding, you must export your configuration using the [Get my config] button.
7. Submission: Since there are 10 levels, you must submit 10 files (1 file per level) at the root of your Git repository.

# 🧠 Hints for Levels
- The answers of all levels are in netpractice_json/ as json files
- Two devices on the same network must have IPs in the same subnet (e.g., first 3 octets the same for a /24 mask).
- Avoid using the network address or the broadcast address for a host IP.
- The next hop in a router's route is the IP address of the nearest router's interface along the path (Level 5).
- For routes to external networks ("The internet"), you may need a specific destination address rather than the default $0.0.0.0/0$ (Level 6).
- When splitting a larger network (like in Level 8 and 10), use a subnet mask (e.g., /26 or higher) that creates enough subnets to avoid overlaps.

## Level 1
* Simply give A same IP as B, minus a bit `104.97.23.12 -> 104.97.23.11`
* Same thing for C-D `211.191.28.75 -> 211.191.28.74`

## Level 2
* A-B: two devices on the same network can have different subnet masks, but why adding complexity ? stick with the same mask
* C-D: loopback addreses not allowed, as a rule of thumb for the host's last octet do mask's last octet minus 2
`mask:255.255.255.252, ip1: 255.255.255.250, ip2:255.255.255.249`

## Level 3
* Nothing new

## Level 4
* /24 is your friend: a whole octet for the host address!

## Level 5
* See a router as two netwroks: B-R, A-R, apply previous rules
* Only one route? do default destination
* Next hope is the address of **the nearest router's interface**

## Level 6
* The internet needs a specific destination, **default won't work**
* CIDR notation according to the last octet of the mask: 

|                    |     |     |     |     |     |     |     |     |     |
| ------------------ |:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| masks's last octet |  0  | 128 | 192 | 224 | 240 | 248 | 252 | 254 | 255 |
| cidr notation      | /24 | /25 | /26 | /27 | /28 | /29 | /30 | /31 | /32 |
| subnets available  |  1  |  2  |  4  |  8  |  16 |  32 |  64 | 128 | 256 |

## Level 7
* We have three networks, so we use /26 or higher to avoid overlaps

## Level 8
* The internet's destination is 163.96.165.0/26, calculating the range of the netwrok:
	* /26 leaves 6 bits for the network: 1100 0000
	* tldr: 2^6-1= 63 thus, the range is: 49.175.13.0-49.175.13.63
* Going to the destination we pass through three networks, for that we split our netwrok into four netwroks using /28
	* 163.96.165.0 -163.96.165.15
	* 163.96.165.16-163.96.165.31
	* 163.96.165.32-163.96.165.47
	* 163.96.165.48-163.96.165.63
* For some reason, making default as the destination for R1 won't work

## Level 9
* Nothing new, just put in non-private ip addresses of your choice
* The rounting table doesn't have to be full

## Level 10
* We have four netwroks, the internet wants to send packages to 149.68.48.131 and 149.68.48.2 so we mark 149.68.48.0/24 as a destination
* Router R1 to Switch S1 - Covers the range 149.68.48.0 - 149.68.48.127 (mask /25).
* Router R2 to Client H4 - Covers the range 149.68.48.128 - 149.68.48.191 (mask /26).
* Router R2 to Client H3 - We try to cover 149.68.48.192 - 149.68.48.252 (we go with mask /27).
* Router R1 to Router R2 - Covers the range 149.68.48.252 - 149.68.48.255 (mask /30).

# 🚫 Evaluation Rules
- You will be asked to successfully complete 3 random levels in 15 minutes during the defense.
- You are prohibited from using external tools during the evaluation, but a simple calculator (like bc) is tolerated.
- Be prepared for a brief modification of the project during the evaluation to verify your understanding
