# Installing LoadMaster and configuring Blue and Green SubVSs

Progress Kemp LoadMaster can be run on multiple virtualization and cloud platforms.

In this article we use the Free LoadMaster package for VirtualBox.

### Prerequisites
* Windows machine
* VirtualBox 6.1

### Installation
1. Download the Free LoadMaster Load Balancer from https://freeloadbalancer.com.
Note: A Kemp ID is needed to download and activate LoadMaster.
2. Extract the files from the package Free-VLM-Oracle-VirtualBox.zip.
3. Import the appliance .ovf file into VirtualBox.
4. Configure the appliance with the following network adapters:
* Bridged Adapter
* Host-only Adapter / VirtualBox Host-Only Ethernet Adapter (private network used for Vagrant VMs)
5. Start the LoadMaster-VLM virtual machine.
5. Access LoadMaster at https://<IP address>. The IP address is shown in the terminal window of the appliance.
6. Follow the instructions in the Installation Guide (included in the zip file) to license and configure the LoadMaster.
* EULA
* License
* Password
Basic Setup > Network Configuration. Set eth1 to 192.168.56.205/24.
Reboot.
7. Access Certificates & Security > Remote Access. Select "Enable API Interface".
8. System Configuration > System Administration > User Management. Click on "Generate New APIKey".

### Creating Virtual Services and SubVSs for PAS for OpenEdge
1. Download the Progress Application Server for OpenEdge template from https://support.kemptechnologies.com/hc/en-us/sections/4707130383117-Progress

2. Access Virtual Services > Manage Templates. Click on Choose File to select the PASOE template (pasoe.tmpl). Click on "Add New Template".

3. Access Virtual Services > Add New. Select Template PASOE-HTTP-Source_IP and enter values for the Production Virtual Service:
* Virtual Address: <IP Address on eth0>
* Port: 8810
* Service Name: Production

4. Click on "Add this Virtual Service".

5. Click on "Real Servers".

6. To work with the loadmaster demo in the repository we are going create SubVSs instead of direct Real Servers. Click on Add SubVS.

7. Click on "Modify" for the newly created SubVS.

8. Enter "Blue" as the SubVS Name and click on Set Nickname.

9. Set the Real Servers configuration to use the following values:
* Real Server Check Method: HTTP Protocol
* Port: 8810. Click on "Set Check Port".
* HTTP Method: GET

10. Click "Back".

11. Click on "Add New" to add a new SubVS.

12. Click on "Modify" for the newly created SubVS.

13. Enter "Green" as the SubVS Name and click on Set Nickname.

14. Set the Real Servers configuration to use the following values:
* Real Server Check Method: HTTP Protocol
* Port: 8810. Click on "Set Check Port".
* HTTP Method: GET

15. Click on "Duplicate VIP". Set "New Port" to 8820. Click on "Duplicate VIP".

16. Change Service Name to "Staging" and click on "Set Nickname".

17. Click "Back".

18. Click on "Modify" for the "Production" Virtual Service.

19. Click on "Disable" for the "Green" SubVS.

20. Click "Back".

21. Click on "Modify" for the "Staging" Virtual Service.

22. Click on "Disable" for the "Blue" SubVS.

23. Click "Back".
