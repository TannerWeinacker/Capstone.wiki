# Principle Tag for user
![image](https://user-images.githubusercontent.com/70591825/222985784-1f6c8677-4f25-43d7-99dd-a1a6449afbfb.png)

# SCP Policy that will prevent a user from being deleted
```
{
	"Version": "2012-10-17",
	"Statement": [
		{
			"Sid": "DenyIAMAccountDeletion",
			"Effect": "Deny",
			"Action": [
				"iam:DeleteUser",
				"iam:DeleteUserPolicy",
				"iam:DeleteUserAccessKey",
				"iam:DeleteLoginProfile",
				"iam:DeleteSigningCertificate",
				"iam:RemoveUserFromGroup",
				"iam:DeleteSSHPublicKey"
			],
			"Resource": [
				"arn:aws:iam::*:user/${aws:PrincipleTag/rootAccountID}/*"
			],
			"Condition": {
				"StringNotEquals": {
					"aws:PrincipalTag/296704428774": "false"
				}
			}
		}
	]
}
```