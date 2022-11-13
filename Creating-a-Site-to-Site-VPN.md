# GUI
After a VPC has been created, you can now create a site-to-site VPN. If you have not created a VPC, please do so before continuing.
## Create a Customer Gateway
A customer gateway is going to provide information to AWS about your on-prem network
1. At the VPC console go to the navigation pane, choose Customer Gateways, and then Create Customer gateway
![image](https://user-images.githubusercontent.com/70591825/201549107-35faf856-dfda-427b-aa92-99372950d12a.png)  
![image](https://user-images.githubusercontent.com/70591825/201549118-a6b92e08-68bd-480a-a724-9f12f43e684a.png)    
2. Fill out the detail required for the customer gateway (Name, BGP ASN, IP address or Certificate ARN)  
![image](https://user-images.githubusercontent.com/70591825/201549160-02b2c62f-b84b-417c-8043-589a7d18ddab.png)    
3. Verify Customer Gateway has been created  
![image](https://user-images.githubusercontent.com/70591825/201549190-c52278c5-df02-4f8d-8472-32720e37de53.png)  

## Create a Transit Gateway or Virtual Private gateway 
The target gateway is going to establish a VPN connection between the VPC and the on-prem network.    
### Creating a Virtual Private Gateway  
1. At the VPV console go to the navigation pane, chose Virtual Private gateways, and then create a VPG  
![image](https://user-images.githubusercontent.com/70591825/201549240-63483055-68fd-4bb0-9662-de8de863e749.png)    
![image](https://user-images.githubusercontent.com/70591825/201549243-69b76352-0c24-41d5-a54a-8971b42f2774.png)  
2. Fill out the details required (MName and ASN)  
![image](https://user-images.githubusercontent.com/70591825/201549272-f10d4b66-37ec-4553-b6d4-863f6a88a026.png)
3. Verify it is created  
![image](https://user-images.githubusercontent.com/70591825/201549288-21e67149-334b-4215-a5d3-33d83ab8732c.png)
4. Attach it to your VPC  
![image](https://user-images.githubusercontent.com/70591825/201549382-93258220-39f8-4ff6-9b70-8a062595a6f6.png)    
![image](https://user-images.githubusercontent.com/70591825/201549389-2fd2acda-1e41-452b-81f7-da5c6484f59c.png)    

## Configure Routing
This step will enable instances in the VPC to reach your customer gateway  
1. Go to the public route table, select Route Propagation, and edit route propagation  
![image](https://user-images.githubusercontent.com/70591825/201549583-f4f38d08-36bd-4588-b7c3-300ba5ff701d.png)  
2. Select the created customer gateway and click save
![image](https://user-images.githubusercontent.com/70591825/201549605-3507fe8f-c681-4f08-98a6-c75adcdd2ece.png)  
3. Verify  
![image](https://user-images.githubusercontent.com/70591825/201549618-f9b1a220-66d2-4c3b-b8dc-159a1362ad95.png)  




