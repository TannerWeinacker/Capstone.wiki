For instances with a student tag, allows students to restart, stop, reboot, attach volumes, and detach volumes.   
```
{
 "Version": "2012-10-17",
 "Statement": [
 {
 "Action": [
 "ec2:StartInstances",
 "ec2:StopInstances",
 "ec2:RebootInstances",
 "ec2:AttachVolume",
 "ec2:DetachVolume"
 ],
 "Condition": {
 "StringEquals": {
 "ec2:ResourceTag/Student":"${aws:username}"
 }
 },
 "Resource": [
 "arn:aws:ec2::account:instance/*",
 "arn:aws:ec2::account:volume/*"
 ],
 "Effect": "Allow"
 }]
}
```

**EC2 does not support sepcifying a Region in the ARN tag, for this section leave it blank `::`**