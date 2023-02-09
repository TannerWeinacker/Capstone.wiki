# Features for AWS Organizations
## All Features & Consolidated Billing features
**All Features**  
> A feature set that includes Consolidating Billing features, integration with supported AWS services, and organization management policies.   

>> All Accounts must accept the enabling of all features before the process can be completed

>> When accounts are invited after all features are enabled, they will be notified in the invite what features are enabled in the organization

>> Organizations verifies that every member account has a [[service-linked]] role name `AWSServiceRoleForOrganizations`    

>> The management account can apply SCPs that can prevent member accounts from leaving the organization  

>> The management account is not affected by any SCP **SCP only affects member accounts**  

>> **You cannot switch and organization with all features enabled back to consolidated billing features only**  


**Consolidated Billing**
> All organizations support this subset of features, which provides basic management tools that you can use to centrally manage the accounts in your organization

## Consolidated Billing features

## Integration with Supported AWS services
## Organization manangement Policies


# How to enable All Features
### Minumum permission
- `organizations:EnableAllFeatures`
- `organizations:DescribeOrganizations` - Only required when using the Organizations Console

# AWS Management Console
1. Go to the Organizations console as an IAM user (With proper permissions) or the root user
2. Go to the Settings page and choose **Begin Process**
3. On the [Enable All Features](https://us-east-1.console.aws.amazon.com/organizations/v2/home/settings) page, acknowledge that there is no going back to Consolidated billing and the process will begin. **The process will only be complete once all of the member accounts have approved the request**
4. The Enabled all features page will show the status of the request or if your organization has approved the request it will show: 
![image](https://user-images.githubusercontent.com/70591825/217891493-175bff11-5872-4da5-9f3c-f9064d912c69.png)

# AWS CLI & AWS SDKs