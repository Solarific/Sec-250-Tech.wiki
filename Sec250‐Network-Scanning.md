Deliverable 1: Below, create a table with the options and descriptions of what they do.
nmap -sV -T4 -O -F --version-light 10.0.17.5-7
-sv : Version detection Attempt to discover the version number of services running on remote ports.
-O : Operating system detection
-T4 - Timing template at aggressive
-Version light - Speeds up version detection
-F Fast Scan - Only scan ports named in the nmap-services file which comes with Nmap (or nmap-protocols file for -sO).

Deliverable 2: Fill out the following questions with screenshots for all of the hosts you scanned.
10.0.17.5
<img width="546" height="322" alt="image" src="https://github.com/user-attachments/assets/5059ed46-12da-4351-849e-adc4c0807261" />
10.0.17.6
<img width="558" height="350" alt="image" src="https://github.com/user-attachments/assets/fee9a052-2760-41bf-803c-b74452b90c8e" />
10.0.17.7
<img width="540" height="309" alt="image" src="https://github.com/user-attachments/assets/b0abc287-b184-4bdc-8e86-c014dabab18d" />

What is the IP?
10.0.17.5
10.0.17.6
10.0.17.7

What ports were open?
10.0.17.5 - Ports 22 TCP
10.0.17.6 - Ports 22 TCP
10.0.17.7 - Ports 22 TCP

What services were running on open ports?
SSH OPEN SSH 10.2pl Debian 5
SSH OPEN SSH 10.2pl Debian 3
OPEN TCPWrapped

What is the OS?
All are running: 
<img width="584" height="37" alt="image" src="https://github.com/user-attachments/assets/c1c0c8e6-1c0c-4e3c-b8b8-f541e7a13d51" />

How many filtered ports were there?
10.0.17.5 
<img width="205" height="213" alt="image" src="https://github.com/user-attachments/assets/187db9d0-749a-4d92-8ef0-102e91fffea5" />

10.0.17.6 
<img width="223" height="281" alt="image" src="https://github.com/user-attachments/assets/55e127c4-2ec9-4dfc-957a-6dab97a583ba" />

10.0.17.7 
<img width="221" height="271" alt="image" src="https://github.com/user-attachments/assets/71eac90b-9196-4ba2-ae3f-f6a2abac9cee" />


