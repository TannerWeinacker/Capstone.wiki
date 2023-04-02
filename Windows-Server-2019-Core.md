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


# Creating a Managed Microsoft AD directory in AWS

# Estalbishing a trust relations (Using forest-level trust)

# Configure AWS Managed AD Directory as a domain controller (Read Only)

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