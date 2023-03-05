# Principle Tag for user
![image](https://user-images.githubusercontent.com/70591825/222985784-1f6c8677-4f25-43d7-99dd-a1a6449afbfb.png)

# SCP Policy that will prevent a user from being deleted
![image](https://user-images.githubusercontent.com/70591825/222987581-037e85a7-0bef-4ee7-814d-371a07061e11.png)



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
				"arn:aws:iam::*:user/${aws:PrincipleTag/296704428774}/*"
			],
			"Condition": {
				"StringNotEquals": {
					"aws:PrincipalTag/296704428774": "296704428774"
				}
			}
		}
	]
}
```

- The Resource is looking at if any user has the PrincipleTag with the value "296704428774"
- The Condition is looking to see if the string does not equal the principle tag, they are not able to do any of the actions listed above