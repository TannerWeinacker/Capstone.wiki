# Launch Instances
```
- name: Launch EC2 Instances
  hosts: localhost
  connection: local
  gather_facts: no
  vars:
    region: us-east-1
    keypair: my-keypair
    security_group: my-security-group
    instance_type: t2.micro
    image_id: ami-12345678
    count: 2
    subnet_id: subnet-12345678
  tasks:
    - name: Create EC2 instances
      ec2:
        instance_type: "{{ instance_type }}"
        image: "{{ image_id }}"
        key_name: "{{ keypair }}"
        region: "{{ region }}"
        count: "{{ count }}"
        subnet_id: "{{ subnet_id }}"
        group_id: "{{ security_group }}"
      register: ec2

    - name: Add new instances to host group
      add_host:
        hostname: "{{ item.public_ip }}"
        groupname: launched
      with_items: "{{ ec2.instances }}"
```

# Launch Instances necessary variables
```
# Variables
AMI=""
INSTANCE_TYPE="t2.micro"
KEY_NAME=""
SECURITY_GROUP=""
SUBNET_ID=""
TAGS="Key=Name,Value=my-instance"
```
