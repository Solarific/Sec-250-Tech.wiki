# Deliverable 1: Below, create a table with the options and descriptions of what they do. <br>
nmap -sV -T4 -O -F --version-light 10.0.17.5-7<br>
 - -sv : Version detection Attempt to discover the version number of services running on remote ports.<br>
 - -O : Operating system detection<br>
 - -T4 - Timing template at aggressive<br>
 - -Version light - Speeds up version detection<br>
 - -F Fast Scan - Only scan ports named in the nmap-services file which comes with Nmap (or nmap-protocols file for -sO).<br>

# Deliverable 2: Fill out the following questions with screenshots for all of the hosts you scanned.<br>
 - 10.0.17.5<br>
<img width="546" height="322" alt="image" src="https://github.com/user-attachments/assets/5059ed46-12da-4351-849e-adc4c0807261" /><br>
 - 10.0.17.6<br>
<img width="558" height="350" alt="image" src="https://github.com/user-attachments/assets/fee9a052-2760-41bf-803c-b74452b90c8e" /><br>
 - 10.0.17.7<br>
<img width="540" height="309" alt="image" src="https://github.com/user-attachments/assets/b0abc287-b184-4bdc-8e86-c014dabab18d" /><br>

## What is the IP?<br>
 - 10.0.17.5
 - 10.0.17.6
 - 10.0.17.7

## What ports were open?
 - 10.0.17.5 - Ports 22 TCP
 - 10.0.17.6 - Ports 22 TCP
 - 10.0.17.7 - Ports 22 TCP

## What services were running on open ports?
 - SSH OPEN SSH 10.2pl Debian 5
 - SSH OPEN SSH 10.2pl Debian 3
 - OPEN TCPWrapped

## What is the OS?
All are running: <br>
<img width="584" height="37" alt="image" src="https://github.com/user-attachments/assets/c1c0c8e6-1c0c-4e3c-b8b8-f541e7a13d51" />

## How many filtered ports were there? How many closed ports were there?

 - 10.0.17.5 
<img width="205" height="213" alt="image" src="https://github.com/user-attachments/assets/187db9d0-749a-4d92-8ef0-102e91fffea5" />

 - 10.0.17.6 
<img width="223" height="281" alt="image" src="https://github.com/user-attachments/assets/55e127c4-2ec9-4dfc-957a-6dab97a583ba" />

 - 10.0.17.7 
<img width="221" height="271" alt="image" src="https://github.com/user-attachments/assets/71eac90b-9196-4ba2-ae3f-f6a2abac9cee" />


# Deliverable 3: 
# What additional information could you find out about the services the hosts were running? <br>
<img width="541" height="338" alt="image" src="https://github.com/user-attachments/assets/866fff90-4070-4855-a768-f3a64429bcbb" />
<img width="524" height="489" alt="image" src="https://github.com/user-attachments/assets/79f17f36-1f88-483c-9433-47794f736838" />

## What port number do you see, and can anyone else in the class see it? Be sure to include screenshots.<br>
<img width="376" height="434" alt="image" src="https://github.com/user-attachments/assets/38900e96-7e12-4066-b835-9d641576deda" />
<img width="379" height="437" alt="image" src="https://github.com/user-attachments/assets/71db7ece-12fc-4b55-8689-2f7c20e4da9c" />
<img width="305" height="189" alt="image" src="https://github.com/user-attachments/assets/2a4882b2-109c-404f-a15d-561347a99fae" />

# Deliverable 4:

## Filter for TCP traffic during your Quick Scan Plus. Do you see a full 3-way handshake on any ports? <br>
<img width="627" height="21" alt="image" src="https://github.com/user-attachments/assets/2de5b615-b41f-4fe0-8166-adc24949e647" />

## What does the presence or absence of a handshake tell you about whether a port is open or closed? <br>
If a handshake exist then a port is open and talking back to another client, otherwise silence means the port is closed or blocked

## Can you find the netcat traffic in your capture? What port does it appear on, and what protocol is it using?
 - I'm not really sure to be honest

## If you were a defender reviewing this capture without knowing a scan had occurred, what would alert you that a scan was happening? List at least two indicators.
 - Several packets being sent and pinged from one IP source. 
 - Several packets being sent to ports with SYN with almost no response to any of them with a SYN ACK

## Export a screenshot of the packet capture timeline. What does the traffic volume tell you about how "loud" an NMap scan is?
<img width="626" height="114" alt="image" src="https://github.com/user-attachments/assets/f71da6a2-ec10-4ff8-b40e-25d3b2135809" />
 - Nmap scanning is very loud and notifies everyone on the network of packets being sent


# Deliverable 5: Research & Reflection
## From what you saw, what do you believe are the top 3 security risks on the scanned systems? How would you begin to address these vulnerabilities?
 - All of them are 3 versions behind of the current version of linux. Running on linux 4.0/5 as opposed to the current 7.0. They can be easily upgraded in order to patch vulnerabilities. 
 - Debian ⅗ have been known to have vulnerabilities that have been exposed within them, and should be patched or updated. 
 - All of them have port 22 open, leaving port 22 open and reachable is still a wide attack surface. Fix: Restrict access with firewall rules to specific source IPs or a management VLAN only

## How does network scanning help both attackers and defenders? What does this tell you about regular security audits?
 - Attackers are able to see ports that they may be able to penetrate with malicious intent, on the flip side defenders can realize these ports are open with scanning and set up rules that defend machines. This means that regular security audits are important for risk management. 

## What are the key differences between “Quick scan plus” and “Intense scan plus UDP”, and when would you use each in a real world scenario?
 - Quick scan plus does the most common 100 tcp ports while intense does the top 1000 most common tcp ports AND udp ports.
 - Quick, as the name implies, is a good start for when you need to get a scan fast and maybe time is a constraint. Intense is useful when doing a company wide network audit and want a full read of the land

## Why do you think some ports show as “filtered” instead of “open” or “closed”? What does this tell you about network configuration?
- Open is when a port responds back such as SYN-ACK, closed is when it responds with a RST or FIN, and Filtered means there was no response at all, meaning something is blocking it thus its filtered. 

## Why is it important to only scan networks and systems you have permission to scan? What could be the consequences of doing so unauthorized?
- Generating thousands of packets on a network may affect traffic and network architecture and potentially cause damage by crashing systems or activating an incident response. 

