# GUI
![image](https://user-images.githubusercontent.com/70591825/201545723-0d1dfc04-415c-4f6c-9a54-52bf0a26e093.png)  
1. Search VPC and select "VPC Isolated Cloud Resources"  
![image](https://user-images.githubusercontent.com/70591825/201545739-80da94de-3384-4c9b-a672-1c3ba9c48d7f.png)  
2. Once at the VPC dashboard, select "Create VPC"  
![image](https://user-images.githubusercontent.com/70591825/201545755-d1b566d4-fa51-4b8d-bbbf-de21a745264f.png)  
- This is the Create VPC landing page  
![image](https://user-images.githubusercontent.com/70591825/201545761-19195853-05aa-47ac-97f9-0ec3814e30d0.png)  
3. Under VPC settings select VPC and more  
### Naming the VPC
![image](https://user-images.githubusercontent.com/70591825/201545781-f9e142aa-0cff-4d01-aa11-2e076c3a9235.png)  
4. Enter a name for the VPC
### IPv4, IPv6 CIDR Block   
![image](https://user-images.githubusercontent.com/70591825/201545789-ecca2a85-7bad-4565-92df-b73be6359b9d.png)  
5. What address range and how big do we want it to be? In this section, this is where it would be defined.   
![image](https://user-images.githubusercontent.com/70591825/201546307-4852315e-ff7b-4808-a0ea-cd24afe08ecd.png) 
- For this example, I chose 10.0.1.0/24
### Availability Zone
![image](https://user-images.githubusercontent.com/70591825/201545960-88803c08-e816-417e-9f58-4ecac997acb4.png)
- For this, I chose to go with one, since we will only need one public and one private network now.   
#### Subnets  
![image](https://user-images.githubusercontent.com/70591825/201546112-9439b3c8-a59c-43ab-88c5-e7b19a1c97ea.png)  
We will be using one Public and one Private   
![image](https://user-images.githubusercontent.com/70591825/201546406-9910d590-8874-4477-af43-ae0cf88f8c0a.png)  
### NAT Gateways and VPC Endpoints
![image](https://user-images.githubusercontent.com/70591825/201546207-3c70cf4e-e4ac-45e7-95ac-0bdd0a81247c.png)  
- For now, we will keep these at default, none, and S3 Gateway. Later we will go in and add a NAT Gateway.  
### DNS Options
![image](https://user-images.githubusercontent.com/70591825/201546221-ba00d31d-dc6a-4c7c-b41f-7de47fb80973.png)
# Creat the VPC
![image](https://user-images.githubusercontent.com/70591825/201546236-d5fddf7c-f39c-4d54-a89c-e4bede4f9fdb.png)  
- Once all the settings are configured, select "Create VPC"  
If set up correctly, there should be success all the way through  
![image](https://user-images.githubusercontent.com/70591825/201546431-bd7c1529-731a-4b2e-9d22-48dd09ea9e2e.png)  

# Creating a routing table
![image](https://user-images.githubusercontent.com/70591825/201546499-9de25dc1-c129-41f0-a27f-b773bffbec9c.png)  
- On the VPC dashboard tab, there will be a Route Tables Option, select that to continue    
![image](https://user-images.githubusercontent.com/70591825/201546522-436094ca-a776-4cb3-ba3e-1b0a3d2d3763.png)      
- After you are there, select "Create route table"  
![image](https://user-images.githubusercontent.com/70591825/201546555-e8b6642c-341a-469c-ad0d-388547236484.png)    
- Give the routing table a name, in this step, I am creating a private route table.   
![image](https://user-images.githubusercontent.com/70591825/201546568-fc66ace1-830c-4bad-be4b-74f746a3bd39.png)    
- Assign it to the proper VPC, for this example, we are using cyber.aws-vpc  
- Once this is done, select "Create route table"  
## Associate the routing table with the proper subnet  
Once the routing table is created, we are able to associate it with the Subnet we want. For this example, we are creating a private route, so we will want to attach it to the private subnet.
1. Select Subenet associations  
![image](https://user-images.githubusercontent.com/70591825/201546670-d31394c0-e19c-4083-852b-2c0af9c9d075.png)   
2. Create a Subnet Association
![image](https://user-images.githubusercontent.com/70591825/201546691-8fd4be08-8123-462e-91b0-be6a942cd26c.png)  
3. Select the private subnet
![image](https://user-images.githubusercontent.com/70591825/201546727-10e7574b-2668-4e58-8bef-e75a53e81035.png)    
4. Save the association and check that it is listed after!
![image](https://user-images.githubusercontent.com/70591825/201546739-3d81c832-6883-4146-8a28-59c9368663bb.png)  
## Create an internet gateway  
![image](https://user-images.githubusercontent.com/70591825/201546877-eb0b78a8-e6a2-416c-911a-fa5b4569f6e4.png)  
- Name the gateway and select Create  
![image](https://user-images.githubusercontent.com/70591825/201546911-52aff535-931f-4e26-af7d-af849e1546aa.png)  
- Under the actions attach the new Internet Gateway to the VPC  
![image](https://user-images.githubusercontent.com/70591825/201546928-2da88634-a230-4271-926e-bcf6e61034b5.png)  

## Edit Routes
We will connect an Internet Gateway to the public subnet for this example.
![image](https://user-images.githubusercontent.com/70591825/201547030-b08d68e3-ec8b-44a4-a05c-904fed0cf1c0.png)  
- Select Add Route
![image](https://user-images.githubusercontent.com/70591825/201547061-326aa0aa-5ecc-4fd0-9174-7fea40df371d.png)  
- Select 0.0.0.0/0 so that all traffic from this subnet can reach the internet gateway.  
![image](https://user-images.githubusercontent.com/70591825/201547084-995a3f36-af15-4de6-90d2-5ddedad10a3c.png)  
- Select the Internet gateway created in the previous step and save the changes.  
![image](https://user-images.githubusercontent.com/70591825/201547157-fe4f5b66-98a8-4d2b-800c-f46eca1386d9.png)  
As you can see the new route has been created.  




