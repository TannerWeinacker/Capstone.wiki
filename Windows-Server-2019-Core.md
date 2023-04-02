# Commands to set up a site-to-site VPN
1. Install Remote Access and Routing  
`Install-WindowsFeature RemoteAccess, Routing -IncludeManagementTools`  

2. Configure the VPN Server  
`Install-RemoteAccess -VpnType S2S -AddressRange <IP Address Range> -EnableIPv4`  

3. Configure the VPN client  
`Add-VpnS2SInterface -Protocol IKEv2 -AuthenticationMethod PSKOnly -EncryptionMethod AES256 -LocalIPAddress <Local IP Address> -RemoteIPAddress <Remote IP Address> -SharedSecret <Shared Secret>`    

4. Enable NAT on the VPN interface  
`Set-VpnS2SInterface -Name "<Interface Name>" -NATEnabled $true`  

5. Enable routing  
`Set-VpnS2SInterface -Name "<Interface Name>" -RoutingProtocolType Static`  

6. Verify the VPN is running  
`Get-VpnS2SInterface`  

# Creating an AD Connect in AWS
## Why do we want to use AD Connect
We will want to use AD connector since we are trying to accomplish the following:  
"if you only need to allow your on-premises users to log in to AWS applications and services with their Active Directory credentials. You can also use AD Connector to join Amazon EC2 instances to your existing Active Directory domain."   

## Setup on AWS

1. Go to the Directory Service in AWS  
![image](https://user-images.githubusercontent.com/70591825/229372718-6caa0e4f-184b-47cc-a0c2-6a1ba0121e44.png)  

2. Set up a AD Connector  
![image](https://user-images.githubusercontent.com/70591825/229372916-959f41de-b831-4c39-aa7f-12dd5c741389.png)  

![image](https://user-images.githubusercontent.com/70591825/229372897-87b048d2-e6ed-4b73-8f14-daf9dc003362.png)    

3. Select a small or large directory size. In this example we are going to select Large  
![image](https://user-images.githubusercontent.com/70591825/229372938-9d32ab4e-ed52-42d7-a30a-769fec99f057.png)  

4. Select the VPC with Subnet Preference  
![image](https://user-images.githubusercontent.com/70591825/229372972-7a7fde3b-67e3-4d39-af5b-b5a7f656af45.png)   
Subnet Preferences (You will need to select two different subnets)    
![image](https://user-images.githubusercontent.com/70591825/229373001-e5b35dc1-2c5c-4571-a901-88fd6884d485.png)  

5. Enter the information for your Domain Controller  
![image](https://user-images.githubusercontent.com/70591825/229373063-4dec7e32-f483-4a54-82d2-8b048eee221e.png)  
This will only connect if the Domain can be seen by the VPC. That is why you will want to create a VPN connection before you start this.  


# Estalbishing a trust relations (Using forest-level trust)
https://learn.microsoft.com/en-us/answers/questions/61615/setup-of-trust-relationship-between-2-domains

# Configure DNS

# What is Direct Access
[[ Direct Access ]]

# What is Always On VPN
[[ Always On VPN ]]


# References/Sources 
[Remote Access Source](https://learn.microsoft.com/en-us/windows-server/remote/remote-access/ras/manage-remote-clients/install/step-2-configure-the-remote-access-server)  
[Step 1](https://learn.microsoft.com/en-us/windows-server/remote/remote-access/ras/manage-remote-clients/install/step-1-configure-the-remote-access-infrastructure)
[Step 2](https://learn.microsoft.com/en-us/windows-server/remote/remote-access/ras/manage-remote-clients/install/step-2-configure-the-remote-access-server)
[Step 3](https://learn.microsoft.com/en-us/windows-server/remote/remote-access/directaccess/single-server-advanced/da-adv-configure-s3-verify)