## Tags
Assign metadata to each resource in the form of a tag. A tag can be used to organize AWS resources by purpose, owner, environment, and other ways alike.  

Each tag consists of a key and an optional value.  
![image](https://user-images.githubusercontent.com/70591825/199871693-1d9ca6da-b17a-425a-8f51-e706e8a825b4.png)  
[Source](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/Using_Tags.html)  

A filter can be applied to search resources based on tags.  
Tags can be applied during creation and after the fact.   

IAM policies allow for tag-based resource-level permissions to implement control over the users and groups that can tag resources on creation.  

Control over which tag keys and values are set on resources is possible

### [[ Tagging support for Amazon EC2 resources ]]

## Tag Restrictions
- Maximum number of tags = 50  
- Each tag can only have one value  
- Tags are case-sensitive
- You cannot terminate, stop, or delete a resource based on its tags; this must be done with resource identifiers

# Attribute-based access control (ABAC)
ABAC allows for better control over which resources a user can modify, use, or delete.  

Including a tag in the `Condition` element of the policy will allow control based on the tag.  

**"If you allow or deny users access to resources based on tags, you must consider explicitly denying users the ability to add those tags to or remove them from the same resources. Otherwise, it's possible for a user to circumvent your restrictions and gain access to a resource by modifying its tags."**

## [[Tag resources for billing]]



## Tags cli  
[`create-tags`](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/ec2/create-tags.html)    
[`delete-tags` ](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/workspaces/delete-tags.html?highlight=delete%20tags)


# Test policies created
[Test](https://policysim.aws.amazon.com/)

# Amazon Resource Names (ARN)

[ARN](https://docs.aws.amazon.com/general/latest/gr/aws-arns-and-namespaces.html) is a to uniquely identify AWS resources. ARN is required to specify a resource unambiguously across all of AWS, such as IAM policies.  

#### ARN Format
`arn:partition:service:region:account-id:resource-id`  
`arn:partition:service:region:account-id:resource-type/resource-id`  
`arn:partition:service:region:account-id:resource-type:resource-id`   

#### **partition**  
This is where the resource is located; a partition is a group of AWS Regions. For example:    
`aws` - AWS Regions  
`aws-us-gov` - AWS GovCloud (US) Regions  
Essentially it is where the resource will be located geographically, if it is not specified as in China or the US, it can be in a region close by not in those countries.  

#### **service**  
**The link in the title brings you to a reference to search for the service names**  
The Service identified the AWS product. Example: s3 for Amazon S3, ec2 for Amazon EC2, and so on and so forth.  
[Reference for Services](https://docs.aws.amazon.com/service-authorization/latest/reference/reference.html)

#### **region**   
The region code. Example: us-east-1  
[List of regions](https://docs.aws.amazon.com/general/latest/gr/rande.html#regional-endpoints)  

#### account-id  
The ID of the AWS account that owns the resource  

#### resource-id  
The resource identifier. This can be the name or the ID of the resource or a resource path.

# [[Policies]]

## Helpful Sources  
[Tagging Best Practices](https://docs.aws.amazon.com/whitepapers/latest/tagging-best-practices/tagging-best-practices.html)   
[Grant permission to stage resources during creation](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/supported-iam-actions-tagging.html)     
[Tagging for billing](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/cost-alloc-tags.html)  
[Control Access to EC2 using tags](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/control-access-with-tags.html)  
[What is ABAC](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction_attribute-based-access-control.html)  
[Example Policies](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ExamplePolicies_EC2.html)  
[Filter based on resources and tags](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/Using_Filtering.html)  
[Policy Structure](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/iam-policy-structure.html#EC2_ARN_Format)  
[Condition Keys for EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/iam-policy-structure.html#amazon-ec2-keys)  
[Actions Defined by EC2](https://docs.aws.amazon.com/service-authorization/latest/reference/list_amazonec2.html#amazonec2-actions-as-permissions)  
[IAM Groups](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_groups.html)  
[Access Analyzer](https://docs.aws.amazon.com/IAM/latest/UserGuide/what-is-access-analyzer.html)  
AWS Config
https://docs.aws.amazon.com/IAM/latest/UserGuide/tutorial_billing.html?icmpid=docs_iam_console#tutorial-billing-step2