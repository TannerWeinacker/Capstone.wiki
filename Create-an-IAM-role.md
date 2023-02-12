# AWS step-by-step guide on how to create an IAM role through the console
1. Open the **IAM console**  

2. Choose **Roles** and then choose **Create role**  

<p align="center">
<img width="250" src="https://github.com/TannerWeinacker/Capstone/blob/f2419b17c71e673bbebbd1a2d5465f6478ae363f/Select_Role.PNG">
</p>  

3. Choose **AWS account**
<p align="center">
<img width="1000" src="https://github.com/TannerWeinacker/Capstone/blob/f2419b17c71e673bbebbd1a2d5465f6478ae363f/AWS_account.PNG">
</p>  

4. To create a role for your account, choose **This Account**.
<p align="center">
<img width="1000" src="https://github.com/TannerWeinacker/Capstone/blob/f2419b17c71e673bbebbd1a2d5465f6478ae363f/Create_role.PNG">
</p>  

> To create a role for another account, choose **Another AWS account** and ender the **Account ID**  
<p align="center">
<img width="1000" src="https://github.com/TannerWeinacker/Capstone/blob/f2419b17c71e673bbebbd1a2d5465f6478ae363f/Another_account.PNG">
</p>
5. If you are granting permissions to users from an account that you do not control, and the users will assume this role programmatically, select Require external ID. The external ID can be any word or number that is agreed upon between you and the administrator of the third-party account. This option automatically adds a condition to the trust policy that allows the user to assume the role only if the request includes the correct sts:ExternalID. For more information, see [How to use an external ID when granting access to your AWS resources to a third party](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create_for-user_externalid.html).  

7. Choose **Next**  

8. Select the policy to use for the permissions policy or choose Create policy to open a new browser tab and create a new policy from scratch.
<p align="center">
<img width="1000" src="https://github.com/TannerWeinacker/Capstone/blob/f2419b17c71e673bbebbd1a2d5465f6478ae363f/Add_Permissions.PNG">
</p>  

9. Enter a **Role name**
<p align="center">
<img width="1000" src="https://github.com/TannerWeinacker/Capstone/blob/f2419b17c71e673bbebbd1a2d5465f6478ae363f/Role%20Name.PNG">
</p>  

10. (Optional) For Description, enter a description for the new role
11. Choose Edit in Step 1: Select trusted entities or Step 2: Add permissions sections to edit the use cases and permissions for the role
<p align="center">
<img width="1000" src="https://github.com/TannerWeinacker/Capstone/blob/f2419b17c71e673bbebbd1a2d5465f6478ae363f/Trusted_Account_and_Permissions.PNG">
</p>  

12. **Create Role**  
<p align="center">
<img width="250" src="https://github.com/TannerWeinacker/Capstone/blob/f2419b17c71e673bbebbd1a2d5465f6478ae363f/Final_Create_role.PNG">
</p>

# AWS step-by-step guide on how to create an IAM role through the CLI
1. Create a role: [aws iam create-role](https://docs.aws.amazon.com/cli/latest/reference/iam/create-role.html)
2. Attach a managed permissions policy to the role: [aws iam attach-role-policy](https://docs.aws.amazon.com/cli/latest/reference/iam/attach-role-policy.html) or
 Create an inline permissions policy for the role: [aws iam put-role-policy](https://docs.aws.amazon.com/cli/latest/reference/iam/put-role-policy.html)
3. (Optional) Add custom attributes to the role by attaching tags: [aws iam tag-role](https://docs.aws.amazon.com/cli/latest/reference/iam/tag-role.html)
 For more information, see [Managing tags on IAM roles (AWS CLI or AWS API)](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_tags_roles.html#id_tags_roles_procs-cli-api)
4. (Optional) Set the [permissions boundary](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_boundaries.html) for the role: [aws iam put-role-permissions-boundary](https://docs.aws.amazon.com/cli/latest/reference/iam/put-role-permissions-boundary.html)
 A permissions boundary controls the maximum permissions that a role can have. Permissions boundaries are an advanced AWS feature
### Example Code
```
{
  "Version": "2012-10-17",
  "Statement": [
      {
          "Effect": "Allow",
          "Principal": { "AWS": "arn:aws:iam::123456789012:root" },
          "Action": "sts:AssumeRole",
          "Condition": { "Bool": { "aws:MultiFactorAuthPresent": "true" } }
      }
  ]
}
```
### CLI Commands
```
aws iam create-role --role-name Test-UserAccess-Role --assume-role-policy-document file://C:\policies\trustpolicyforacct123456789012.json

aws iam attach-role-policy --role-name Test-UserAccess-Role --policy-arn arn:aws:iam::123456789012:role/PolicyForRole
```












