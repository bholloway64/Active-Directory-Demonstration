# Active Directory and Splunk Demonstration

## Objective


The point of this project is to demonstrate a basic Active Directory Domain Services configuration, how to install Splunk on an Ubuntu CLI-based server, set up Splunk Universal Forwarder on domain computers, attempt RDP brute-forcing with THC-Hydra, and use Atomic Red Team to demonstrate testing capabilities. After using THC-Hydra and Atomic Red Team, we will view and analyze the generated telemetry in the Splunk web portal.

### Skills Learned


- Furthered knowledge of networking concepts 
- Advanced understanding of SIEM concepts and practical application (Installing Splunk, Universal Forwarder, and Index creation)
- Working in virtual environments (Oracle VirtualBox)
- Ability to configure Active Directory, set up domain services, create organizational units with users, and join machines to the domain
- Generating telemetry to analyze in SIEM (Splunk)
- Ability to generate and recognize attack signatures and patterns.
- Enhanced knowledge of PowerShell and Linux terminal environment
- Troubleshooting methodology
- Development of critical thinking and problem-solving skills in cybersecurity.

### Languages and Utilities Used


- Splunk
- Sysmon
- THC-Hydra
- Atomic Red Team
- Oracle VirtualBox
- Active Directory
- PowerShell


### Environments


- Windows Server 2022
- Windows 10 Pro (22H2)
- Kali Linux 2025.3
- Ubuntu Server 24.04.3 LTS

## Steps
<img width="543" height="566" alt="usethis" src="https://github.com/user-attachments/assets/8f6e3116-821b-4262-b280-0c512d5344bb" />


*Ref 1: Network Diagram*

Create Windows 10 Pro VM in virtualbox using windows 10 ISO image file.

Create Kali Linux VM using pre-built VM from Kali.org (kali, kali)

Install Windows Server 2022 ISO (Password1)

Create Splunk server using Ubuntu Server 24.04.3 LTS (demo_user, Password1)

<img width="826" height="191" alt="Screenshot 2025-12-05 071338" src="https://github.com/user-attachments/assets/06ed1cbf-9a21-40bc-b109-99d3ae6d4ad8" />


*Ref 2: Upon initial login run 'sudo apt-get update && sudo apt-get upgrade -y' to update and upgrade all of our repositories (Ubuntu)*

### Ubuntu Splunk Setup:

<img width="558" height="399" alt="Screenshot 2025-12-05 072707" src="https://github.com/user-attachments/assets/91d2ef8d-6c52-4d67-b7b3-b6090a1f7195" />


*Ref 3: In VirtualBox create NAT Network (192.168.10.0/24) and change the network settings on each virtual machine*

Set static IP addresses based on network diagram (192.168.10.10)

<img width="781" height="530" alt="Screenshot 2025-12-05 073743" src="https://github.com/user-attachments/assets/f8a0819b-3fe9-4f24-aae0-191f2e48bdef" />


*Ref 4: Use netplan in Ubuntu*

Apply netplan and verify configuration

<img width="965" height="510" alt="Screenshot 2025-12-05 074707" src="https://github.com/user-attachments/assets/a3850400-9568-4699-bd4a-dc6d59798e6f" />


*Ref 5: Verify IP Config*

Download Splunk Enterprise for Linux

<img width="954" height="201" alt="Screenshot 2025-12-05 093123" src="https://github.com/user-attachments/assets/900bf391-4c9d-40b5-80eb-4a726605927c" />


*Ref 6: Install VirtualBox guest installations to enable shared folders and utilities*

In Ubuntu run 'sudo apt-get install virtualbox-guest-additions-iso' to enable shared folder with virtualbox

Also run 'sudo apt-get install virtualbox-guest-utils'

<img width="979" height="626" alt="Screenshot 2025-12-05 093713" src="https://github.com/user-attachments/assets/0a4bab06-729a-4f11-9fb5-bfaaf2774867" />


*Ref:7 Add Splunk installer via shared folder*

Reboot Ubuntu via 'sudo reboot'

<img width="468" height="98" alt="Screenshot 2025-12-05 094747" src="https://github.com/user-attachments/assets/53c0884a-6c33-456e-bf81-bcdd0876d258" />


*Ref: 8 Add user to vboxsf 'sudo adduser demo_user vboxsf'*

<img width="312" height="91" alt="Screenshot 2025-12-05 095230" src="https://github.com/user-attachments/assets/9a86df29-36ba-4ac3-9f8a-df09a542caae" />


*Ref: 9 Create new directory named "share" to mount Splunk shared folder to via 'mkdir share'*

<img width="710" height="61" alt="Screenshot 2025-12-05 095652" src="https://github.com/user-attachments/assets/f83f0f06-f79d-492c-b92f-a5115514dab8" />


*Ref: 10 Mount shared folder onto "share" directory with 'sudo mount -t vboxsf -o uid=1000,gid=1000 splunk_installer share/'*

<img width="827" height="127" alt="Screenshot 2025-12-05 100105" src="https://github.com/user-attachments/assets/a6a619dd-5393-4be1-8a5e-14466d157cf6" />


*Ref: 11 Install Splunk via 'sudo dpkg -i splunk-10.0.2-e2d18b4767e9-linux-amd64.deb' (Using shared folder through VirtualBox)*

<img width="789" height="332" alt="Screenshot 2025-12-05 101625" src="https://github.com/user-attachments/assets/c3a00bd8-2f4b-43c4-ab21-1f8bf39b06b6" />


*Ref: 12 Change to Splunk directory location 'cd /opt/splunk'*

Notice both owner and group are "splunk"

Change to user "splunk" via 'sudo -u splunk bash'

<img width="314" height="50" alt="Screenshot 2025-12-05 102103" src="https://github.com/user-attachments/assets/7d4b6e36-feb8-441d-a43d-83e32f12e4cd" />


*Ref: 13 Change to to /bin directory 'cd bin' to access binaries splunk can use*

Run './splunk start' to install Splunk

Read and accept license agreement

Create administrative username and password (demo_user, Password1)

<img width="650" height="101" alt="Screenshot 2025-12-05 102922" src="https://github.com/user-attachments/assets/8599f25d-5a9f-41bf-99b8-9da4b9f6de60" />


*Ref 14: Exit splunk user 'exit', change into bin directory, run 'sudo ./splunk enable boot-start -user splunk' to ensure splunk runs anytime the vm reboots as the user "splunk"*

### Install sysmon and Splunk Universal Forwarder on Target (Windows 10 Pro) and ADDC server (Windows Server 2022):

<img width="808" height="608" alt="Screenshot 2025-12-05 103911" src="https://github.com/user-attachments/assets/f19110ff-e1a1-4937-a1b9-5829c2504816" />


*Ref 15: For ease of identification rename the target Windows machine "target-pc"*

<img width="781" height="553" alt="Screenshot 2025-12-05 104606" src="https://github.com/user-attachments/assets/b2c66c1a-9dbf-4d5e-8b10-c99217f01471" />


*Ref 16: Statically assign IPv4 network adapter settings based on network diagram (192.168.10.100)*

Next, download the Splunk Universal Forwarder via the browser by going to the Splunk website

<img width="623" height="61" alt="Screenshot 2025-12-05 105840" src="https://github.com/user-attachments/assets/18bde962-a143-448a-9c00-8c9c778e4e90" />


*Ref 17: After downloading, run the .msi to access the setup wizard*

Going through the setup wizard we set the username to demo_user for ease of the lab with the same password "Password1"

<img width="779" height="548" alt="Screenshot 2025-12-05 110444" src="https://github.com/user-attachments/assets/16eb8c72-dfe8-47cb-8662-2bb2c66f4f24" />


*Ref 18: Leave Deployment Server blank and set Receiving Indexer to the IP of the Splunk server (192.168.10.10) with default port 9997*

Next, download Sysmon from Microsoft

<img width="1007" height="643" alt="Screenshot 2025-12-07 103413" src="https://github.com/user-attachments/assets/86a748d6-8f33-4f36-a4cf-c27849377d20" />


*Ref 19: To configure Sysmon download the configuration file by Olaf*

Running PowerShell as administrator change directory to the extracted Sysmon location

<img width="816" height="567" alt="Screenshot 2025-12-07 104558" src="https://github.com/user-attachments/assets/ee6e2e12-85b2-415a-abb5-54fc3fad69d0" />


*Ref 20: Next run '.\Sysmon64.exe -i ..\sysmonconfig.xml' to install sysmon with the configuration file*

<img width="540" height="352" alt="Screenshot 2025-12-07 110707" src="https://github.com/user-attachments/assets/38673239-6258-45ee-a149-68c8521eda55" />


*Ref 21: To configure the Splunk forwarder on what to send to Splunk server, running Notepad as administrator, create an input configuration file instructing the forwarder to send Application, System, Security, and Sysmon events*

<img width="739" height="540" alt="Screenshot 2025-12-07 110816" src="https://github.com/user-attachments/assets/b8e283b6-2b40-4de0-8320-17f82189b8c2" />


*Ref 22: Save the file to \SplunkUniversalForwarder\etc\system\local as "inputs.conf"*

<img width="516" height="527" alt="Screenshot 2025-12-07 111325" src="https://github.com/user-attachments/assets/c8255791-f122-4f9e-b1f3-973b86223fcc" />


*Ref 23: Using the Services app, change to log on as local system account to allow log collection permissions*

Restart Splunk Universal Forwarder service

<img width="993" height="636" alt="Screenshot 2025-12-07 111925" src="https://github.com/user-attachments/assets/c676a781-cef6-43c5-8258-2afeb2828006" />


*Ref 24: In the Splunk web portal create a new index named "endpoint"*

<img width="1000" height="344" alt="Screenshot 2025-12-07 112316" src="https://github.com/user-attachments/assets/6f306415-f904-492f-9709-e7619a563a66" />


*Ref 25: Under Settings^Forwarding and Receiving, hit configure receiving and configure it to listen on default port 9997*

Repeat steps^ for Active Directory machine

### Install and configure Active Directory, Promote to Domain Controller, Join Target(Windows 10 Pro) to the domain:

<img width="488" height="282" alt="Screenshot 2025-12-08 071018" src="https://github.com/user-attachments/assets/42b7a130-b312-4acf-b765-0d59dd6b9bde" />


*Ref 26: In server manager go to Add Roles and Features*

<img width="702" height="458" alt="Screenshot 2025-12-08 071228" src="https://github.com/user-attachments/assets/92c50362-9ca7-43e8-a862-d5523d4b3ad7" />


*Ref 27: Click next until you reach Server Roles then select Active Directory Domain Services*

Click next until install

<img width="411" height="294" alt="Screenshot 2025-12-08 073123" src="https://github.com/user-attachments/assets/3f7980dd-75dd-4e3c-a87c-f1dd9da376bd" />


*Ref 28: In the server manager notifications click promote this server to a domain controller*

<img width="597" height="442" alt="Screenshot 2025-12-08 073330" src="https://github.com/user-attachments/assets/3086a375-192f-4caf-8d45-5618e983be20" />


*Ref 29: Select add new forest and name the domain including a top level domain, in this case .local*

Leave default settings and create a password (Password1)

<img width="550" height="295" alt="Screenshot 2025-12-08 073850" src="https://github.com/user-attachments/assets/45ae949c-3c12-4481-baab-b3bdeac6f638" />


*Ref 30: Click through the default settings until install*

The server will automatically restart

<img width="455" height="329" alt="Screenshot 2025-12-08 075205" src="https://github.com/user-attachments/assets/69d9bf84-cff6-4992-945e-74e289338cd7" />


*Ref 31: Under tools select active directory users and computers*

To simulate a real world environment with organizational units, right click domain and select organizational unit naming it "IT"

<img width="484" height="424" alt="Screenshot 2025-12-08 082737" src="https://github.com/user-attachments/assets/e2dc5853-1ba3-435c-af8b-e9b22d658709" />


*Ref 32: Create a new user within the OU. For this example, we will name it "Jenny Smith", username:jsmit*

Disable change password at next logon for the lab environment ease of use

<img width="808" height="549" alt="Screenshot 2025-12-08 083029" src="https://github.com/user-attachments/assets/23acab82-8b11-42ef-a957-1aabe51ce78b" />


*Ref 33: For practice, create another OU named HR and add a new user*

<img width="841" height="570" alt="Screenshot 2025-12-08 224909" src="https://github.com/user-attachments/assets/2df31344-3dcd-4566-8f52-a73b3d41a1cb" />


*Ref 34: Join the Windows 10 PC to the domain by going to advanced system settings under this pc and change domain*

<img width="499" height="520" alt="Screenshot 2025-12-08 225336" src="https://github.com/user-attachments/assets/3d12a980-0141-4074-92ee-e9abd036b7da" />


*Ref 35: Our Windows 10 machine will throw an error because it does not know how to resolve our domain. To fix this, go to IPv4 adapter settings and change the DNS server IP address to the domain controller*

<img width="666" height="417" alt="Screenshot 2025-12-08 225517" src="https://github.com/user-attachments/assets/b33a1586-b36c-4b73-ba0f-7eca8e8a4858" />


*Ref 36: Verify configuration with command prompt ipconfig /all*

<img width="857" height="580" alt="Screenshot 2025-12-09 071133" src="https://github.com/user-attachments/assets/affe9f67-4023-4156-9896-be739b441877" />


*Ref 37: With the error resolved, join the domain again using the administrator account and password because this account has permission to join machines to the domain*

Restart the machine to apply changes

<img width="519" height="362" alt="Screenshot 2025-12-09 072028" src="https://github.com/user-attachments/assets/f8fa6ec6-3cb4-414e-9fe9-9aa08e9a9b05" />


*Ref 38: Hitting "Other user" log in with previously created user "jsmith"*

We have now successfully set up the Active Directory server with two sample users.

We have also installed Splunk on an Ubuntu server, Splunk Universal Forwarders on the Windows based machines, and Sysmon to enhance logging capability

### Use Kali Linux to perform brute force attack on domain users, view telemetry generated in Splunk:

In the Kali machine select the ethernet icon and select edit connections

<img width="721" height="564" alt="Screenshot 2025-12-09 082345" src="https://github.com/user-attachments/assets/8c506374-e989-4833-ac93-a2b100baabf1" />


*Ref 39: In the settings for wired connection 1, select manual configuration under IPv4 and add the static configuration per diagram specifications (192.168.10.250)*

<img width="242" height="153" alt="Screenshot 2025-12-09 082529" src="https://github.com/user-attachments/assets/976d46b8-7a71-4ad5-9934-703fe1fa0594" />


*Ref 40: To implement changes, under the ethernet icon, disconnect and reconnect wired connection 1*

<img width="451" height="89" alt="Screenshot 2025-12-09 083743" src="https://github.com/user-attachments/assets/acab6a2b-fb4b-4c4a-9f83-f935b6f1513e" />


*Ref 41: To ensure software repositories are up to date run 'sudo apt-get update && sudo apt-get upgrade -y'*

<img width="354" height="205" alt="Screenshot 2025-12-09 084643" src="https://github.com/user-attachments/assets/e3d492f9-f7f9-4327-9ff8-105160183dc5" />


*Ref 42: Create a new directory named "ad-project" by running 'mkdir ad-project'*

<img width="361" height="107" alt="Screenshot 2025-12-09 085133" src="https://github.com/user-attachments/assets/b01a2304-412f-4be8-9cc0-1a6eb6625643" />


*Ref 43: Install hydra by running 'sudo apt-get install -y hydra'*

This a brute force tool used to brute force popular services, in this case Windows Remote Desktop Protocol RDP

Access a pre installed wordlist on Kali by changing directory with 'cd /usr/share/wordlists/'

<img width="545" height="260" alt="Screenshot 2025-12-09 085855" src="https://github.com/user-attachments/assets/9f0a957a-fed2-453e-bb94-bad76752cddd" />


*Ref 44: Unzip the wordlist file using 'sudo gunzip rockyou.txt.gz'*

Copy this file to ad-project with 'cp rockyou.txt ~/Desktop/ad-project/'

Change to the ad-project directory to access the wordlist with 'cd ~/Desktop/ad-project/'

<img width="402" height="235" alt="Screenshot 2025-12-09 091037" src="https://github.com/user-attachments/assets/14ea7322-e8c2-42ef-9081-b862412fa039" />


*Ref 45: We will only use the first 20 lines of the file for this demonstration so output the first 20 lines to a new file with 'head -n 20 rockyou.txt > passwords.txt'*

<img width="635" height="382" alt="Screenshot 2025-12-09 095113" src="https://github.com/user-attachments/assets/b54af341-ee63-4de9-aeab-38aa007333b2" />


*Ref 46: In addition to the 20 passwords, for demonstration purposes, we will add the password for user jsmith at the bottom of the list with 'nano passwords.txt' and add "Password1"*

<img width="442" height="480" alt="Screenshot 2025-12-09 095509" src="https://github.com/user-attachments/assets/ab579628-75f2-43ca-9193-0383ea4803e7" /> <img width="539" height="349" alt="Screenshot 2025-12-09 095727" src="https://github.com/user-attachments/assets/18af2ba9-7d40-4b2a-9d14-f7e7a1d7980e" />


*Ref 47: Enable RDP on the Windows 10 target machine under This PC^Properties^Advanced system settings, hit allow remote connections and specify previously created users "jsmith" and "tsmith"*

<img width="640" height="449" alt="Screenshot 2025-12-11 073213" src="https://github.com/user-attachments/assets/9b1b095a-7128-4e95-ad0a-2b2c8d033341" />


*Ref 48: Now on the Kali machine use hydra by running 'hydra -l jsmith -P passwords.txt 192.168.10.100 rdp'*

<img width="523" height="553" alt="Screenshot 2025-12-11 074915" src="https://github.com/user-attachments/assets/6be6e29b-8764-4c94-a47f-cc467a9655c9" />


*Ref 49: In Splunk we can filter using event code 4625 to see the login attempts by hydra*

Notice how all of the events happen around the same time. This can be an indicator of brute force activity

<img width="96" height="88" alt="Screenshot 2025-12-11 075437" src="https://github.com/user-attachments/assets/daca421e-9989-4118-bdd6-a5004463fc38" /> <img width="403" height="127" alt="Screenshot 2025-12-11 075658" src="https://github.com/user-attachments/assets/c6c382c2-2d64-4818-a133-65b8b4146f5e" />


*Ref 50: Notice the presence of event code 4624, this indicates a successful logon*

Within the event details we can see the source of the logon as 192.168.10.250 which is our Kali machine

### Setup Atomic Red Team on the target, Windows 10 Pro machine:

<img width="844" height="215" alt="Screenshot 2025-12-11 085757" src="https://github.com/user-attachments/assets/77e55f36-6639-4b51-9e85-3a7b9f525417" />


*Ref 51: To prepare the machine for Atomic Red Team in administrative PowerShell run 'Set-ExecutionPolicy Bypass CurrentUser'*

<img width="797" height="619" alt="Screenshot 2025-12-11 090104" src="https://github.com/user-attachments/assets/92150fe8-ee41-4a55-af91-945b9194e23a" /> <img width="293" height="176" alt="Screenshot 2025-12-11 090240" src="https://github.com/user-attachments/assets/80b2e72c-f4cd-4284-b0f9-8b5586730f17" />


*Ref 52: Now we will set an exclusion for the C drive to prevent Microsoft Defender from detecting and removing files from Atomic Red Team*

Under Virus and threat protection settings hit "Add or remove exclusions"

Select the C drive as a folder

<img width="772" height="298" alt="Screenshot 2025-12-11 092724" src="https://github.com/user-attachments/assets/3b63ad63-dcc5-4797-8010-2a1d8648b544" />


*Ref 53: To install Atomic Red Team run 'IEX (IWR  -UseBasicParsing); Install-AtomicRedTeam -getAtomics', use 'https://raw.githubusercontent.com/redcanaryco/invoke-atomicredteam/master/install-atomicredteam.ps1' for the Uri paremeter*

Under the AtomicRedTeam directory notice the folder named Atomics

This holds technique ID's based on the MITRE ATT&CK framework

<img width="1851" height="782" alt="Screenshot 2025-12-11 100528" src="https://github.com/user-attachments/assets/aabbe924-f093-450d-9e39-15ccff1a050e" /> <img width="626" height="393" alt="Screenshot 2025-12-11 100635" src="https://github.com/user-attachments/assets/cd6f5d8c-efb7-458c-9a0e-3c8966234949" />


*Ref 54: You can learn about each technique via MITRE's Att&ck Matrix for Enterprise*

You may need to import the Invoke-AtomicTest module with 'Import-Module "C:\AtomicRedTeam\invoke-atomicredteam\Invoke-AtomicRedTeam.psd1" -Force'

<img width="768" height="318" alt="Screenshot 2025-12-11 101552" src="https://github.com/user-attachments/assets/7b616cc1-5a75-41ba-a768-c0e6cb07d176" />


*Ref 55: For example we can Invoke T1136.001 with 'Invoke-AtomicTest T1136.001'*

Notice that the script created a new user named "NewLocalUser"

<img width="1009" height="548" alt="Screenshot 2025-12-11 102439" src="https://github.com/user-attachments/assets/4ff16ed4-dff6-4a0c-a051-3153431cf65f" />


*Ref 56: If we check Splunk we can view that generated telemetry relating to account creation*

We can also see event code 4720 which relates to account creation

Since this event is detectable, it is possible to build alerts for this activity in the future

















