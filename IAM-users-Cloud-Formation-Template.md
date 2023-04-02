```
---
AWSTemplateFormatVersion: 2010-09-09
Resources:
  CloudClassRole:
    Type: 'AWS::IAM::Role'
    Properties:
      AssumeRolePolicyDocument:
        Version: '2012-10-17'
        Statement:
          - Effect: Allow
            Principal:
              Service: ec2.amazonaws.com
            Action: sts:AssumeRole
      ManagedPolicyArns:
        - 'arn:aws:iam::aws:policy/AmazonEC2ReadOnlyAccess'
      Path: '/'
      RoleName: 'CloudClassRole'

  CloudClassUser:
    Type: 'AWS::IAM::User'
    Properties:
      UserName: 'CloudClassUser'
  CloudClassUserPolicy:
    Type: 'AWS::IAM::Policy'
    Properties:
      PolicyName: 'CloudClassUserPolicy'
      PolicyDocument:
        Version: '2012-10-17'
        Statement:
          - Effect: Allow
            Action:
              - 'ec2:DescribeInstances'
              - 'ec2:DescribeSecurityGroups'
              - 'ec2:DescribeSubnets'
              - 'ec2:DescribeVpcs'
            Resource: '*'
      Roles:
        - !Ref CloudClassRole
```

# Breakdown 
`sts:AssumeRole` is an action that will allow a user or resource to assume a specific IAM role in order to temporarily obtain its permissions. 