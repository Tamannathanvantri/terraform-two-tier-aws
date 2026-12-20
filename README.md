\# Two-Tier Web Architecture on AWS with Terraform



This project builds a two-tier architecture on AWS entirely as code with

Terraform, instead of clicking through the console ("ClickOps"). One

`terraform apply` creates the whole environment, and one

`terraform destroy` removes it.



\## Architecture



\- \*\*VPC\*\* `10.0.0.0/16`

\- \*\*Public subnet\*\* `10.0.1.0/24`: routed to an internet gateway, hosts the web server

\- \*\*Private subnet\*\* `10.0.2.0/24`: no route to the internet, hosts the database server

\- \*\*web\_sg\*\*: allows HTTP (port 80) from anywhere and SSH (port 22) from my IP only

\- \*\*db\_sg\*\*: allows MySQL (port 3306) only from `web\_sg`

\- \*\*Web server\*\* (EC2, t3.micro) in the public subnet

\- \*\*DB server\*\* (EC2, t3.micro) in the private subnet



Terraform creates 11 resources: the VPC, two subnets, an internet gateway,

a route table and its association, two security groups, a key pair, and

two EC2 instances.



\## Files



| File | Purpose |

|------|---------|

| `main.tf` | Terraform and AWS provider configuration |

| `network.tf` | VPC, subnets, internet gateway, route table and association |

| `security.tf` | Security groups (`web\_sg`, `db\_sg`) |

| `compute.tf` | AMI lookup, SSH key pair, web and DB servers |

| `variables.tf` | Input variables: region, VPC CIDR, instance type, my IP |

| `outputs.tf` | Prints the web server public IP and DB server private IP |

| `.gitignore` | Keeps state files, variable values and `.terraform/` out of Git |



\## How to run



1\. Install Terraform and the AWS CLI, then run `aws configure`.

2\. Create an SSH key: `ssh-keygen -t ed25519 -f \~/.ssh/terraform-key`

3\. Create a file named `terraform.tfvars` containing your own IPv4 address:

&#x20;  `my\_ip\_cidr = "YOUR.IPV4.ADDRESS/32"`

4\. Run:

&#x20;  ```

&#x20;  terraform init

&#x20;  terraform plan

&#x20;  terraform apply

&#x20;  ```

5\. Connect to the web server using the IP printed in the outputs:

&#x20;  `ssh -i \~/.ssh/terraform-key ec2-user@<web\_public\_ip>`

6\. Clean up when finished: `terraform destroy`



\## Design notes



\- \*\*Region:\*\* the project uses `ap-southeast-2`. My AWS account is

&#x20; restricted to this region by an AWS-managed organization policy, and

&#x20; `us-east-1` was rejected with an explicit deny. The region is a variable,

&#x20; so it can be changed in one place.

\- \*\*AMI lookup:\*\* the server image is found with a `data` block rather than

&#x20; a hard-coded AMI ID, because AMI IDs are different in every region.

\- \*\*Database access:\*\* the DB security group references `web\_sg` instead

&#x20; of an IP range, so only the web server can reach port 3306. The database

&#x20; also sits in a private subnet with no internet route.

\- \*\*SSH:\*\* port 22 is open only to my own IP, not to the whole internet.

\- \*\*Secrets:\*\* `\*.tfstate` and `\*.tfvars` are listed in `.gitignore`. My IP

&#x20; address, state file and SSH private key are never committed.



\## What I learned



\- \*\*Dependencies:\*\* Terraform works out the build order from references like

&#x20; `aws\_vpc.main.id`. When I destroyed the stack it removed everything in the

&#x20; reverse order, for example `db\_sg` before `web\_sg` because it depends on it.

\- \*\*State:\*\* `terraform.tfstate` is Terraform's record of what it built. A

&#x20; second `apply` said "No changes" because the code, the state and AWS all

&#x20; matched.

\- \*\*Plan before apply:\*\* reading the plan caught changes before they

&#x20; happened. Adding the SSH key showed `must be replaced`, meaning the web

&#x20; server would be destroyed and rebuilt.

\- \*\*Troubleshooting:\*\* a service control policy blocked S3 and VPC creation

&#x20; until I used the account's allowed region. A mistyped region (`ap-south-2`

&#x20; instead of `ap-southeast-2`) caused an "invalid token" error, which showed

&#x20; why values like the region belong in `variables.tf`.



\## Screenshots



!\[Plan top](screenshots/plan-top.png)

!\[Plan summary](screenshots/plan-summary.png)

!\[VPC in the console](screenshots/console-vpc.png)

!\[Instances in the console](screenshots/console-instances.png)

