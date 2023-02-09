<h1 align="Center">Mind Map</h1>
<p align="center">
On this page, we are creating a guideline and multiple SCP policies that will be useful for our organization.
</p>


<h2 align="Center">OU Structure</h2>  
<p align="center">
<img width="1000" src="https://user-images.githubusercontent.com/70591825/217913455-8d5c9b13-dec9-4c47-89fa-32a0cab94cef.png">
</p>


<h2 align="Center">Cloud Admin OU</h2>
<p align="center">
<img width="1000" src="https://user-images.githubusercontent.com/70591825/217913677-d6401717-55bf-409d-bfff-3084241c1322.png">
</p>

<h2 align="Center">AWS Cloud Class OU</h2>  
<p align="center">
<img width="1000" src="https://user-images.githubusercontent.com/70591825/217913725-270d2f20-03b5-4e1d-a831-00963482f41a.png">
</p>

<h2 align="Center">Sandbox OU</h2>
<p align="center">
<img width="1000" src="https://user-images.githubusercontent.com/70591825/217913785-dbeeaf28-cc23-4f8a-b7a9-1c975bc10fc7.png">
</p>

# Thought Process
There are currently three separate OU's, each dedicated to a different purpose. The first is Cyber Admins, a management OU. The second, is AWS Classroom, a classroom OU designed to hold all of the normal user accounts. And the third is a Sandbox, for when new policies are created and need to be tested before going live in the production environment. 
### Cyber Admin OU
The Cyber Admin OU's purpose is to hold the management accounts of cyber.AWS. These accounts will have almost full permission to the entire organization. With restrictions on Billing and leaving the organization, the OU will have access to any resource, providing access to AWS's full suite of services.

### AWS Cloud Class OU
The AWS Cloud Class is the first class we are attempting to create. With our team taking the class in the past, we came across many issues with permission. Whether it be a lack of access or AWSAcademy not providing all features, we aim to make the cloud class more manageable and accessible. The member accounts in this OU will not have access to every resource, but only resources that will be used within the scope of the class. Creating an OU this way will follow a least-privileged security architecture, alongside providing customization if/when the class evolves and changes.

### Sandbox OU
The Sandbox OU is created to allow management a safe environment to test new policies, change SCPs', and work with new services. Instead of testing on the in-production class members, there will be a safe and secure place to do the testing. These accounts will have their own set of SCP policies and they will not follow the exact same standard as any other OU. With the exceptions of billing and leaving the organization.
