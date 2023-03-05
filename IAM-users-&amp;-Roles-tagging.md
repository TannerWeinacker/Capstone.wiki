# IAM users & Roles Tagging
Tags can be attached to the IAM resource, passed in requests, or attached to the principal that is making the request. 
- Controlling accesses based on tags are used with the condition element of a policy. 
- Users and Roles can be both a resource and principal

<details><summary>Example</summary>  
you can write a policy that allows a user to list the groups for a user. This operation is allowed only if the user making the request (the principal) has the same project=blue tag as the user they're trying to view. In this example, the user can view the group membership for any user, including themselves, as long as they are working on the same project.
</details>

# What can be controlled using tags

## Resource
Controlling access to users or roles resources based on their tags can be done when using the `aws:ResourceTag/key-name` condition key

## [Request](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_tags.html#access_tags_control-requests)
`aws:RequestTag/key-name` is used to specify what tags can be added, changed, or removed from an IAM user or role
## Principal
`aws:PrincipalTag/key-name` is used to specify what tags must be attached to the IAM user or role before the request is allowed
- You can control what the principal is allowed to do based on the tags attached to that person's identity.

<details><summary>Example</summary>  


```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "VisualEditor0",
            "Effect": "Allow",
            "Action": "iam:ListGroupsForUser",
            "Resource": "arn:aws:iam::111222333444:user/*",
            "Condition": {
                "StringEquals": {"aws:ResourceTag/project": "${aws:PrincipalTag/project}"}
            }
        }]
}
```

This example shows an identity-based policy that allows any user in the account to view the group membership for any user as long as they are in the same project.

</details>  

## Any part of the authorization process
`aws:TagKeys` used to control whether specific tag keys can be used on a resource, in a request, or a principal. 

# [[Cyber.AWS Use case]]

# Potential way to allow users actions for resources based off of PincipleTags
```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "AllowGetObject",
            "Effect": "Allow",
            "Principal": {
				"AWS":[
						"arn:aws:iam::094697565664:user/Casey",
                        "arn:aws:iam::094697565664:user/David",
                        "arn:aws:iam::094697565664:user/Tom",
                        "arn:aws:iam::094697565664:user/Michael",
                        "arn:aws:iam::094697565664:user/Brenda",
                        "arn:aws:iam::094697565664:user/Lisa",
                        "arn:aws:iam::094697565664:user/Norman",
                        "arn:aws:iam::094697565646:user/Steve",
                        "arn:aws:iam::087695765465:user/Douglas",
                        "arn:aws:iam::087695765465:user/Michelle"
]
},
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::2018-Financial-Data/*",
            "Condition": {"StringEquals": 
                             {"aws:PrincipalOrgID": [ "o-yyyyyyyyyy" ]}
                         }
        }
    ]
}
```
[Source](https://aws.amazon.com/blogs/security/control-access-to-aws-resources-by-using-the-aws-organization-of-iam-principals/)

[Source](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_iam-tags.html)