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



## Tags cli
`CreateTags`  
`DeleteTags`  




## Helpful Sources  =
[Tagging Best Practices](https://docs.aws.amazon.com/whitepapers/latest/tagging-best-practices/tagging-best-practices.html) 
[Grant permission to stage resources during creation](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/supported-iam-actions-tagging.html)     
[Tagging for billing](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/cost-alloc-tags.html)  
[Control Access to EC2 using tags](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/control-access-with-tags.html)  
[What is ABAC](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction_attribute-based-access-control.html)  
