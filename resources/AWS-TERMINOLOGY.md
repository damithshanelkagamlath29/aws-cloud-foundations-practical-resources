# Terminology Reference

An A to Z list of key terms used in the six labs. The last column shows which lab(s) use the term. Where a term appears in several labs, the meaning from the first lab listed is shown.

| Term | Meaning | Lab(s) |
|------|---------|--------|
| /etc/fstab | The file that lists disks to mount at start-up | 4 |
| AMI | A template for the server's operating system | 2, 3, 6 |
| Application Load Balancer | Distributes web (HTTP/HTTPS) requests at the request level | 6 |
| Attach | Connect a volume to an instance | 4 |
| Auto Scaling group | A fleet of instances kept between a minimum and maximum | 6 |
| Availability Zone | A separate data-centre location inside a Region | 2, 4 |
| CIDR block | An IP range written like 10.0.0.0/16 | 2 |
| CloudWatch | The service that collects metrics | 3 |
| CloudWatch alarm | A watcher that changes state when a metric crosses a limit | 6 |
| DB instance | One managed database server | 5 |
| DB instance class | The size of the database server (db.t3.micro) | 5 |
| DB subnet group | The subnets RDS may use, in at least two zones | 5 |
| Desired capacity | The number of instances the group aims to run | 6 |
| Device name | The label for a disk (/dev/sdb) | 4 |
| EBS | Elastic Block Store, virtual disks for EC2 | 4 |
| EBS volume | A virtual disk attached to an instance | 3 |
| Effect / Action / Resource | Allow or Deny / the operation / what it applies to | 1 |
| Endpoint | The network name used to connect to the database | 5 |
| Engine | The database software (MySQL here) | 5 |
| Federation | Using existing company identities to access AWS | 1 |
| File system | How files are organised on a disk (ext3 in the lab) | 4 |
| gp2 | General Purpose SSD volume type used in the lab | 4 |
| Group | A set of users that share permissions | 1 |
| Health check | A test that tells whether a target is working | 6 |
| High availability | Designing so a system keeps working if one part fails | 2 |
| IAM | The AWS service for managing identities and permissions | 1 |
| Inline policy | A policy that belongs to one user or group only | 1 |
| Instance | One virtual server | 3 |
| Instance type | The hardware size, such as t2.micro or t2.small | 3 |
| Internet gateway | Connects the VPC to the internet | 2 |
| Key pair | Keys used to log in securely to an instance | 3 |
| Launch template | A recipe for new instances | 6 |
| Least privilege | Giving only the minimum access needed | 1 |
| Listener | Checks for requests on a port (HTTP:80) and forwards them | 6 |
| Managed policy | A reusable policy attached to many users or groups | 1 |
| Master username | The first administrator account (main) | 5 |
| Mount point | The folder where a disk is made available | 4 |
| Multi-AZ | A primary plus a standby copy in another zone | 5 |
| NAT gateway | Lets private resources start outbound internet connections | 2 |
| Policy | A document that allows or denies actions on resources | 1 |
| Port 3306 | The standard MySQL port | 5 |
| RDS | Relational Database Service, a managed database service | 5 |
| Role | An identity with permissions that can be assumed by anyone who needs it | 1 |
| Route table | Rules that decide where network traffic goes | 2 |
| Scale out / in | Add / remove instances | 6 |
| Security group | A virtual firewall attached to instances | 2, 3, 5 |
| Service Quotas | Shows the limits of your account in a Region | 3 |
| Session Manager | A browser-based terminal connection to an instance | 4 |
| Sign-in URL | The account-specific address IAM users use to sign in | 1 |
| Snapshot | A point-in-time backup of a volume | 4 |
| Standby | The copy that can take over if the primary fails | 5 |
| Status checks | Automatic AWS health tests on a running instance | 3 |
| Stop protection | Prevents accidental stopping of the instance | 3 |
| Subnet | A section of the VPC inside one Availability Zone | 2 |
| Tag | A key and value label (Name = Web Server) | 3 |
| Target group | The servers the load balancer sends traffic to | 6 |
| Target tracking | A policy that keeps a metric near a target value | 6 |
| Termination protection | Prevents accidental deletion of the instance | 3 |
| User | An identity for one person or application (user-1, user-2, user-3) | 1 |
| User data | A script that runs at the first launch | 2, 3 |
| Volume | One virtual disk | 4 |
| VPC | Your private virtual network in AWS | 2 |

Author: G.R.Damith Shanelka Gamlath
