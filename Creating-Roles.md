# Select the Trusted Entity Type of role you would like to create
1. This will determine what the account will be able to perform (We are choosing AWS service)
![image](https://user-images.githubusercontent.com/70591825/233739089-623002e8-c322-48e5-bb06-11eaf4f31cf1.png)  
 
2. Select the Service in which you would like to use this role.  
![image](https://user-images.githubusercontent.com/70591825/233739280-aed33474-bd1b-41ac-bb4b-432c46e9ac96.png)    

![image](https://user-images.githubusercontent.com/70591825/233739314-33d7ba43-224a-427a-9a1c-0c6c6a19d2b8.png)  

3. Select the permissions for this role. In this case we are giving it full EC2 access so the role can be used to manage anything within EC2 and nothing else.

```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Action": "ec2:*",
            "Effect": "Allow",
            "Resource": "*"
        },
        {
            "Effect": "Allow",
            "Action": "elasticloadbalancing:*",
            "Resource": "*"
        },
        {
            "Effect": "Allow",
            "Action": "cloudwatch:*",
            "Resource": "*"
        },
        {
            "Effect": "Allow",
            "Action": "autoscaling:*",
            "Resource": "*"
        },
        {
            "Effect": "Allow",
            "Action": "iam:CreateServiceLinkedRole",
            "Resource": "*",
            "Condition": {
                "StringEquals": {
                    "iam:AWSServiceName": [
                        "autoscaling.amazonaws.com",
                        "ec2scheduled.amazonaws.com",
                        "elasticloadbalancing.amazonaws.com",
                        "spot.amazonaws.com",
                        "spotfleet.amazonaws.com",
                        "transitgateway.amazonaws.com"
                    ]
                }
            }
        }
    ]
}
```

4. Name the role, give it a description, and Select the Trusted Entities
![image](https://user-images.githubusercontent.com/70591825/233739703-8138448f-1f4b-44fd-a55f-351167a54ea2.png)
