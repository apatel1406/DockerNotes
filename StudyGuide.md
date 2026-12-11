# CEG 3120 – Final Exam Study Guide

> **Purpose:** Comprehensive review of Weeks 1–14 and Projects 1–7. Includes important terminology, commands, examples, configuration files, and troubleshooting.

---

# Table of Contents

1. [Linux Terminal Basics](#1-linux-terminal-basics)
2. [Users, Groups, and Permissions](#2-users-groups-and-permissions)
3. [SSH Keys and Connections](#3-ssh-keys-and-connections)
4. [Git and GitHub](#4-git-and-github)
5. [Containers and Docker](#5-containers-and-docker)
6. [Networking Fundamentals](#6-networking-fundamentals)
7. [Cloud Computing and AWS](#7-cloud-computing-and-aws)
8. [CloudFormation](#8-cloudformation)
9. [Web Servers and Linux Services](#9-web-servers-and-linux-services)
10. [Proxies and Load Balancers](#10-proxies-and-load-balancers)
11. [Monitoring and Docker Compose](#11-monitoring-and-docker-compose)
12. [Continuous Integration – GitHub Actions](#12-continuous-integration--github-actions)
13. [Continuous Deployment and Webhooks](#13-continuous-deployment-and-webhooks)
14. [Projects 1–7 Review](#14-projects-17-review)
15. [Important Command Cheat Sheet](#15-important-command-cheat-sheet)

---

# 1. Linux Terminal Basics

## Navigation Commands

| Command | Purpose |
|---|---|
| `pwd` | Show current directory |
| `ls` | List files and directories |
| `ls -l` | Detailed file listing |
| `ls -la` | Show all files, including hidden files |
| `cd directory` | Enter a directory |
| `cd ..` | Go up one directory |
| `cd ~` | Go to home directory |
| `cd /` | Go to root directory |
| `clear` | Clear terminal |

## File and Directory Commands

| Command | Purpose |
|---|---|
| `touch file.txt` | Create an empty file |
| `mkdir folder` | Create a directory |
| `mkdir -p a/b/c` | Create nested directories |
| `cp file.txt backup.txt` | Copy a file |
| `cp -r folder backup` | Copy a directory |
| `mv old.txt new.txt` | Rename or move a file |
| `rm file.txt` | Delete a file |
| `rm -r folder` | Delete a directory |
| `cat file.txt` | Display file contents |
| `less file.txt` | View a file page by page |
| `nano file.txt` | Edit a file |
| `head file.txt` | Display first 10 lines |
| `tail file.txt` | Display last 10 lines |
| `tail -f file.log` | Follow a log in real time |

## Important Terminal Operators

| Operator | Purpose |
|---|---|
| `>` | Redirect output and overwrite file |
| `>>` | Redirect output and append to file |
| `|` | Pipe output into another command |
| `&&` | Run next command only if previous succeeds |
| `;` | Run commands sequentially |
| `*` | Wildcard representing multiple characters |
| `sudo` | Run command with administrator privileges |

Examples:

```bash
ls -la
```

```bash
echo "Hello World" > file.txt
```

```bash
cat file.txt | grep Hello
```

```bash
mkdir project && cd project
```

## Finding Files and Searching

```bash
find . -name "file.txt"
```

Find a file in the current directory and its subdirectories.

```bash
grep "error" file.txt
```

Search for the word `error` in a file.

```bash
grep -r "error" .
```

Search recursively through files in the current directory.

---

# 2. Users, Groups, and Permissions

## Users

Linux supports multiple users, each with their own account and permissions.

Important commands:

| Command | Purpose |
|---|---|
| `whoami` | Display current user |
| `id` | Display user and group IDs |
| `who` | Show logged-in users |
| `sudo adduser username` | Create a user |
| `sudo userdel username` | Delete a user |
| `sudo passwd username` | Change a user's password |
| `su username` | Switch users |

## Groups

Groups allow multiple users to share permissions.

```bash
sudo groupadd developers
```

Create a group.

```bash
sudo usermod -aG developers username
```

Add a user to a group.

```bash
groups username
```

Display the groups a user belongs to.

**Important:** The `-aG` options append a group without removing the user's existing supplementary groups.

## File Permissions

Linux permissions are divided into three categories:

| Permission | Meaning | Numeric Value |
|---|---|---:|
| Read (`r`) | View file contents | 4 |
| Write (`w`) | Modify file contents | 2 |
| Execute (`x`) | Execute a file or access a directory | 1 |

Three permission categories:

- Owner: User who owns the file.
- Group: Users belonging to the file's group.
- Others: Everyone else.

Example:

```text
-rwxr-xr--
```

| Category | Permissions | Value |
|---|---|---:|
| Owner | rwx | 7 |
| Group | r-x | 5 |
| Others | r-- | 4 |

Therefore, the permission is `754`.

## chmod

Change file permissions.

```bash
chmod 755 script.sh
```

Owner: read, write, execute.

Group: read, execute.

Others: read, execute.

Other examples:

```bash
chmod 644 file.txt
chmod 700 private.sh
chmod 777 file.txt
```

**Important:** `777` gives everyone read, write, and execute permissions. Avoid using it unless absolutely necessary.

## chown

Change file ownership.

```bash
sudo chown username file.txt
```

Change the owner.

```bash
sudo chown username:groupname file.txt
```

Change the owner and group.

```bash
sudo chown -R username:groupname folder/
```

Change ownership recursively.

---

# 3. SSH Keys and Connections

SSH stands for Secure Shell.

It provides an encrypted connection to another computer over a network.

Commonly used to connect to AWS EC2 instances and GitHub.

## Public Key vs. Private Key

| Public Key | Private Key |
|---|---|
| Can be shared | Must remain secret |
| Stored on the remote server | Stored on your computer |
| Used to verify authentication | Used to authenticate |
| Commonly ends in `.pub` | Commonly ends in `.pem` or has no extension |

**Remember:** Never share your private SSH key.

## Generate SSH Keys

```bash
ssh-keygen -t ed25519 -C "your_email@example.com"
```

Creates an SSH key pair.

Default locations:

```text
~/.ssh/id_ed25519
~/.ssh/id_ed25519.pub
```

## Important SSH Files

### 1. `~/.ssh/config`

Stores SSH connection configurations.

Example:

```sshconfig
Host myserver
    HostName 192.168.1.100
    User ubuntu
    IdentityFile ~/.ssh/id_ed25519
```

Connect using:

```bash
ssh myserver
```

### 2. `~/.ssh/authorized_keys`

Located on the remote server.

Contains public keys allowed to connect to that account.

### 3. `~/.ssh/known_hosts`

Stores fingerprints of servers you have previously connected to.

Helps identify servers and detect unexpected changes in server identity.

## SSH Permissions

SSH requires appropriate file permissions.

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id_ed25519
chmod 644 ~/.ssh/id_ed25519.pub
```

For an AWS `.pem` key:

```bash
chmod 400 mykey.pem
```

## Connect to a Server

```bash
ssh username@IP_ADDRESS
```

Example:

```bash
ssh ubuntu@192.168.1.100
```

Using a private key:

```bash
ssh -i mykey.pem ubuntu@PUBLIC_IP
```

## SSH Service Management

Check SSH service:

```bash
sudo systemctl status ssh
```

Start SSH:

```bash
sudo systemctl start ssh
```

Stop SSH:

```bash
sudo systemctl stop ssh
```

Restart SSH:

```bash
sudo systemctl restart ssh
```

Enable SSH at startup:

```bash
sudo systemctl enable ssh
```

Disable SSH at startup:

```bash
sudo systemctl disable ssh
```

**Important:** On Ubuntu, the service is commonly named `ssh`. On other Linux distributions, it may be called `sshd`.

## SSH Troubleshooting

```bash
ssh -v username@IP_ADDRESS
```

Shows detailed connection debugging information.

Common problems:

- Incorrect username.
- Incorrect IP address.
- Incorrect private key.
- Wrong key permissions.
- SSH service not running.
- Firewall blocking port 22.
- AWS Security Group not allowing SSH.

---

# 4. Git and GitHub

Git is a version control system.

GitHub is an online platform that hosts Git repositories.

## Basic Git Workflow

```text
Working Directory
       |
       v
   git add
       |
       v
 Staging Area
       |
       v
  git commit
       |
       v
 Local Repository
       |
       v
   git push
       |
       v
 GitHub Repository
```

## Clone

Download an existing repository.

```bash
git clone https://github.com/USERNAME/REPOSITORY.git
```

Move into the repository:

```bash
cd REPOSITORY
```

## Init

Create a new Git repository.

```bash
git init
```

## Status

Check the current Git status.

```bash
git status
```

Shows modified, staged, and untracked files.

## Add

Add files to the staging area.

```bash
git add file.txt
```

Add all changes:

```bash
git add .
```

## Commit

Save staged changes to the local repository.

```bash
git commit -m "Initial commit"
```

A commit records a snapshot of changes.

## Push

Upload local commits to GitHub.

```bash
git push
```

For a new branch:

```bash
git push -u origin main
```

## Pull

Download and integrate changes from a remote repository.

```bash
git pull
```

Equivalent to:

```bash
git fetch
git merge
```

## Fetch

Download remote changes without automatically merging them.

```bash
git fetch
```

## Merge

Combine changes from another branch into the current branch.

```bash
git merge branch-name
```

## Branch

Branches allow developers to work on separate versions of a project.

List branches:

```bash
git branch
```

Create a branch:

```bash
git branch feature
```

Switch branches:

```bash
git switch feature
```

Create and switch to a new branch:

```bash
git switch -c feature
```

Delete a branch:

```bash
git branch -d feature
```

## Checkout

Older command used to switch branches or restore files.

```bash
git checkout main
```

Create and switch:

```bash
git checkout -b feature
```

## Remove Files

Remove a file from Git and your working directory:

```bash
git rm file.txt
```

Remove a file from Git tracking but keep it on your computer:

```bash
git rm --cached file.txt
```

**Difference:**

- `git rm`: Removes the file from the working directory and Git.
- `git rm --cached`: Removes it from Git tracking but keeps the local file.

## Merge Conflicts

A merge conflict happens when Git cannot automatically combine changes.

Common reasons:

- Two people modify the same line.
- One person deletes a file while another edits it.
- Conflicting changes occur in the same section.

Conflict example:

```text
<<<<<<< HEAD
My version
=======
Other person's version
>>>>>>> feature
```

How to resolve:

1. Open the conflicting file.
2. Decide which changes to keep.
3. Remove conflict markers.
4. Save the file.
5. Stage the resolved file.
6. Commit the resolution.

```bash
git add file.txt
git commit -m "Resolve merge conflict"
```

## Pull Requests

A Pull Request (PR) proposes merging changes from one branch into another.

Typical workflow:

1. Create a branch.
2. Make changes.
3. Commit changes.
4. Push the branch to GitHub.
5. Create a Pull Request.
6. Review changes.
7. Merge the Pull Request.

**Important:** A Pull Request is a GitHub feature, not a Git command.

## .gitignore

A `.gitignore` file tells Git which files and directories to ignore.

Example:

```gitignore
.env
*.log
*.tmp
node_modules/
__pycache__/
.DS_Store
```

Important:

- `.env` commonly contains secrets.
- `*.log` ignores all log files.
- `folder/` ignores a directory.

Already tracked files are not automatically ignored. Use:

```bash
git rm --cached filename
```

## Git Tags

Tags mark specific points in a repository's history.

Create a tag:

```bash
git tag v1.0.0
```

List tags:

```bash
git tag
```

Push a tag:

```bash
git push origin v1.0.0
```

Push all tags:

```bash
git push origin --tags
```

Delete a local tag:

```bash
git tag -d v1.0.0
```

## Markdown Essentials

Markdown is a lightweight formatting language.

```markdown
# Heading 1
## Heading 2
### Heading 3

**Bold text**

*Italic text*

- Bullet point
- Another bullet

1. First
2. Second

[Link text](https://github.com)

`inline code`

```bash
ls -la
```

| Column 1 | Column 2 |
|---|---|
| Item 1 | Item 2 |
```

---

# 5. Containers and Docker

## What Is a Container?

A container packages an application and its dependencies into an isolated environment.

Containers allow applications to run consistently across different systems.

### Container Isolation

Containers isolate:

- Processes
- Filesystems
- Networking
- Resources

Containers share the host operating system's kernel.

### Containers vs. Virtual Machines

| Containers | Virtual Machines |
|---|---|
| Share host OS kernel | Have their own guest OS |
| Usually lightweight | Usually heavier |
| Start quickly | Usually take longer to start |
| Use container images | Use virtual machine images |

## Docker Terminology

| Term | Meaning |
|---|---|
| Image | Template used to create containers |
| Container | Running or stopped instance of an image |
| Dockerfile | Instructions for building an image |
| Docker Hub | Online image repository |
| Volume | Persistent Docker-managed storage |
| Bind Mount | Connects a host directory/file to a container |
| Port Mapping | Connects a host port to a container port |

## Docker Commands

### Pull

Download an image.

```bash
docker pull nginx
```

### Push

Upload an image to a registry.

```bash
docker push USERNAME/IMAGE:TAG
```

### Images

List downloaded images.

```bash
docker images
```

### PS

List running containers.

```bash
docker ps
```

List all containers, including stopped:

```bash
docker ps -a
```

### Run

Create and start a container.

```bash
docker run nginx
```

Run interactively:

```bash
docker run -it ubuntu bash
```

Run in the background:

```bash
docker run -d nginx
```

Run with port mapping:

```bash
docker run -d -p 8080:80 nginx
```

**Important:**

```text
-p HOST_PORT:CONTAINER_PORT
```

Example:

```bash
docker run -d -p 8080:80 nginx
```

- Host port: 8080
- Container port: 80

Access using:

```text
http://localhost:8080
```

### Bind Mount

Connect a host directory to a container directory.

```bash
docker run -d -p 8080:80 -v /home/user/website:/usr/share/nginx/html nginx
```

The host directory is mounted inside the container.

Changes to the host files can be reflected in the container.

### Attach

Attach your terminal to a running container's main process.

```bash
docker attach CONTAINER_ID
```

Detach without stopping the container:

```text
Ctrl + P, then Ctrl + Q
```

### Exec

Execute a command inside a running container.

```bash
docker exec -it CONTAINER_ID bash
```

For containers without Bash:

```bash
docker exec -it CONTAINER_ID sh
```

**Difference:**

- `attach`: Connects to the container's main process.
- `exec`: Starts another process inside the running container.

### Start

Start an existing stopped container.

```bash
docker start CONTAINER_ID
```

### Stop

Gracefully stop a container.

```bash
docker stop CONTAINER_ID
```

### Kill

Immediately terminate a container.

```bash
docker kill CONTAINER_ID
```

**Difference:** `stop` allows time for graceful shutdown. `kill` immediately sends a termination signal.

### Remove

Remove a stopped container.

```bash
docker rm CONTAINER_ID
```

Remove an image:

```bash
docker rmi IMAGE_NAME
```

### Build

Build an image from a Dockerfile.

```bash
docker build -t myapp:v1 .
```

- `-t`: Assigns a name and tag.
- `.`: Build context is the current directory.

### Import and Export

Export a container's filesystem as a TAR archive:

```bash
docker export CONTAINER_ID -o container.tar
```

Import a TAR archive as a filesystem image:

```bash
docker import container.tar myimage:v1
```

**Important:** `docker export` and `docker import` do not preserve the image's original layers, metadata, or container configuration.

### Inspect

Display detailed information about an image or container.

```bash
docker inspect CONTAINER_ID
```

### Logs

View container logs.

```bash
docker logs CONTAINER_ID
```

Follow logs continuously:

```bash
docker logs -f CONTAINER_ID
```

### Login

Log in to Docker Hub.

```bash
docker login
```

## Dockerfile

A Dockerfile contains instructions used to build an image.

Example:

```dockerfile
FROM httpd:2.4

COPY ./web-contents/ /usr/local/apache2/htdocs/

EXPOSE 80
```

### Important Dockerfile Instructions

| Instruction | Purpose |
|---|---|
| `FROM` | Specifies the base image |
| `COPY` | Copies files from host/build context into image |
| `WORKDIR` | Sets the working directory |
| `RUN` | Executes commands while building the image |
| `CMD` | Specifies the default command when the container starts |
| `EXPOSE` | Documents the port the application uses |

### FROM

```dockerfile
FROM ubuntu:latest
```

Specifies the base image.

### COPY

```dockerfile
COPY index.html /var/www/html/
```

Copies a file into the image.

### WORKDIR

```dockerfile
WORKDIR /app
```

Sets the working directory for subsequent instructions.

### RUN

```dockerfile
RUN apt-get update
```

Executes a command during image building.

### CMD

```dockerfile
CMD ["apache2ctl", "-D", "FOREGROUND"]
```

Specifies the default command when the container starts.

**Remember:**

- `RUN` executes during the image build.
- `CMD` executes when the container starts.

## Build and Run Example

Dockerfile:

```dockerfile
FROM httpd:2.4
COPY ./web-contents/ /usr/local/apache2/htdocs/
```

Build:

```bash
docker build -t mywebsite:v1 .
```

Run:

```bash
docker run -d -p 8080:80 mywebsite:v1
```

Open:

```text
http://localhost:8080
```

---

# 6. Networking Fundamentals

## IPv4 Addresses

An IPv4 address is a 32-bit address used to identify a device on a network.

Example:

```text
192.168.1.10
```

IPv4 addresses contain four octets.

Each octet ranges from 0–255.

## Private IPv4 Address Ranges

| Range | CIDR |
|---|---|
| 10.0.0.0 – 10.255.255.255 | 10.0.0.0/8 |
| 172.16.0.0 – 172.31.255.255 | 172.16.0.0/12 |
| 192.168.0.0 – 192.168.255.255 | 192.168.0.0/16 |

Private addresses are not directly routable over the public internet.

## Subnets and CIDR

CIDR stands for Classless Inter-Domain Routing.

Example:

```text
192.168.1.0/24
```

The `/24` means the first 24 bits identify the network.

The remaining 8 bits identify hosts.

### Common CIDR Blocks

| CIDR | Total Addresses | Traditional Usable Hosts |
|---|---:|---:|
| /16 | 65,536 | 65,534 |
| /24 | 256 | 254 |
| /25 | 128 | 126 |
| /26 | 64 | 62 |
| /27 | 32 | 30 |
| /28 | 16 | 14 |
| /30 | 4 | 2 |
| /32 | 1 | 1 |

**AWS note:** AWS reserves five IPv4 addresses in each subnet, so usable AWS subnet addresses differ from traditional host counts.

## Routes

A route determines where network traffic should go.

A route table contains:

- Destination network.
- Target or next hop.

Example:

```text
Destination: 0.0.0.0/0
Target: Internet Gateway
```

This means traffic destined for addresses not otherwise matched is sent toward the Internet Gateway.

## Default Gateway

A default gateway is the device that forwards traffic outside the local network.

## NAT

NAT stands for Network Address Translation.

It translates private IP addresses into public IP addresses or vice versa.

Common purpose:

- Allows private machines to access the internet.
- Hides internal private IP addressing.
- Helps conserve public IPv4 addresses.

## Firewalls

A firewall controls network traffic based on rules.

### Stateful vs. Stateless

| Stateful Firewall | Stateless Firewall |
|---|---|
| Tracks active connections | Does not track connection state |
| Understands established connections | Evaluates each packet independently |
| Automatically handles return traffic for allowed connections | Return traffic usually needs separate rules |

### Whitelist vs. Blacklist

- Whitelist: Allow only specifically approved traffic.
- Blacklist: Block specifically identified traffic and allow other traffic.

### Network-Wide vs. Per-Machine Firewalls

Network-wide firewall:

- Protects an entire network or subnet.
- Example: AWS Network ACL.

Per-machine firewall:

- Runs directly on an individual machine.
- Example: Linux `iptables`.

## iptables

Linux firewall management tool.

List firewall rules:

```bash
sudo iptables -L -n -v
```

View rules with line numbers:

```bash
sudo iptables -L --line-numbers
```

---

# 7. Cloud Computing and AWS

## Types of Cloud Services

### IaaS – Infrastructure as a Service

Provides virtualized computing resources.

Examples:

- AWS EC2
- Virtual machines
- Storage
- Networking

The customer manages the operating system and applications.

### PaaS – Platform as a Service

Provides a platform to deploy applications without managing all underlying infrastructure.

Example:

- AWS Elastic Beanstalk

### SaaS – Software as a Service

Provides ready-to-use software over the internet.

Examples:

- Gmail
- Microsoft 365
- Salesforce

### Comparison

| Type | What You Manage |
|---|---|
| IaaS | OS, applications, and data |
| PaaS | Applications and data |
| SaaS | Primarily your data and application settings |

## AWS Regions

A region is a geographical area containing AWS infrastructure.

Examples:

- US East (N. Virginia)
- US East (Ohio)
- US West (Oregon)

Important:

- Regions are geographically separate.
- Resources may need to be created separately in different regions.
- AMI IDs are region-specific.
- Available instance types can differ by region.
- Availability Zones exist within regions.

## VPC

VPC stands for Virtual Private Cloud.

A VPC is a logically isolated network in AWS.

It allows you to define:

- IP address ranges.
- Subnets.
- Route tables.
- Internet connectivity.
- Security controls.

Example:

```text
VPC: 192.168.0.0/23
```

## Subnets

A subnet divides a VPC into smaller networks.

### Public Subnet

A subnet is considered public when its route table provides a route to an Internet Gateway.

Typically used for:

- Public web servers.
- Load balancers.
- NAT Gateways.

### Private Subnet

A subnet is considered private when it does not have a direct route to an Internet Gateway.

Typically used for:

- Database servers.
- Internal application servers.
- Backend hosts.

**Important:** A public IP alone does not make a subnet public. Routing and security rules must also permit connectivity.

## Route Tables

Route tables determine where traffic goes.

Example:

| Destination | Target |
|---|---|
| 192.168.0.0/23 | Local |
| 0.0.0.0/0 | Internet Gateway |

The `local` route allows communication within the VPC.

## Internet Gateway (IGW)

An Internet Gateway allows communication between a VPC and the public internet.

A public subnet generally needs:

1. An Internet Gateway attached to the VPC.
2. A route to the Internet Gateway.
3. A public IP address for the instance.
4. Appropriate Security Group and NACL rules.

## Security Groups vs. Network ACLs

| Security Group | Network ACL |
|---|---|
| Operates at instance/network interface level | Operates at subnet level |
| Stateful | Stateless |
| Allow rules only | Allow and deny rules |
| Return traffic automatically allowed | Return traffic needs explicit rules |
| Applies to associated network interfaces | Applies to subnet traffic |

### Example Security Group Rules

| Type | Protocol | Port | Source |
|---|---|---:|---|
| SSH | TCP | 22 | Your IP |
| HTTP | TCP | 80 | 0.0.0.0/0 |
| HTTPS | TCP | 443 | 0.0.0.0/0 |

## Elastic IP vs. Public IP

| Public IP | Elastic IP |
|---|---|
| Can change after stopping and starting an instance | Static public IPv4 address |
| Assigned automatically when configured | Allocated to your AWS account |
| Not guaranteed to remain the same | Can be reassociated with another resource |

## NAT Gateway

A NAT Gateway allows instances in private subnets to initiate outbound internet connections.

Example:

```text
Private EC2 Instance
        |
        v
Private Route Table
        |
        v
NAT Gateway
        |
        v
Internet Gateway
        |
        v
Internet
```

Important:

- NAT Gateway is placed in a public subnet.
- It uses an Elastic IP for public internet access.
- Private instances use it for outbound internet connectivity.
- It does not allow unsolicited inbound internet connections to private instances.

## EC2 Instance Types

EC2 provides virtual servers.

Instance types determine:

- CPU.
- Memory.
- Networking performance.
- Storage capabilities.

Common families:

| Family | Purpose |
|---|---|
| T | General purpose, burstable |
| M | General purpose |
| C | Compute optimized |
| R | Memory optimized |
| I | Storage optimized |
| G | GPU workloads |

## AMIs

AMI stands for Amazon Machine Image.

An AMI is a template used to launch EC2 instances.

Contains information such as:

- Operating system.
- Software configuration.
- Storage configuration.

**Important:** AMI IDs are region-specific.

## EBS Volumes

EBS stands for Elastic Block Store.

EBS provides persistent block storage for EC2.

Important:

- Can persist independently of an instance's running state.
- Can be attached to EC2 instances.
- Used for operating systems and application data.

---

# 8. CloudFormation

## What Is CloudFormation?

AWS CloudFormation is an Infrastructure as Code (IaC) service.

It allows AWS infrastructure to be created and managed using templates.

Instead of manually creating resources, you define them in YAML or JSON.

## YAML Example

```yaml
AWSTemplateFormatVersion: '2010-09-09'

Description: Example EC2 Stack

Resources:
  MyInstance:
    Type: AWS::EC2::Instance
    Properties:
      ImageId: ami-xxxxxxxx
      InstanceType: t2.micro
```

**Important:** The AMI ID above is a placeholder. Use an actual AMI ID available in the selected region.

## Main CloudFormation Sections

| Section | Purpose |
|---|---|
| AWSTemplateFormatVersion | Template format version |
| Description | Explains the template |
| Parameters | Inputs provided when creating a stack |
| Mappings | Static lookup tables |
| Conditions | Conditional resource creation |
| Resources | AWS resources to create |
| Outputs | Values displayed after deployment |

## Resources

The `Resources` section is required.

Example:

```yaml
Resources:
  MyVPC:
    Type: AWS::EC2::VPC
    Properties:
      CidrBlock: 192.168.0.0/23
      EnableDnsSupport: true
      EnableDnsHostnames: true
```

## Ref

`!Ref` references another resource or parameter.

Example:

```yaml
VpcId: !Ref MyVPC
```

Returns the referenced resource's ID in this example.

## GetAtt

`!GetAtt` retrieves an attribute from a resource.

Example:

```yaml
PublicIp: !GetAtt MyInstance.PublicIp
```

Retrieves the instance's public IP address.

## Sub

`!Sub` substitutes variables into a string.

Example:

```yaml
Name: !Sub "${AWS::StackName}-Server"
```

## DependsOn

Specifies that one resource must be created before another.

Example:

```yaml
DependsOn: MyInternetGateway
```

## Common AWS CloudFormation Resources

| Resource | CloudFormation Type |
|---|---|
| VPC | `AWS::EC2::VPC` |
| Subnet | `AWS::EC2::Subnet` |
| Internet Gateway | `AWS::EC2::InternetGateway` |
| VPC Gateway Attachment | `AWS::EC2::VPCGatewayAttachment` |
| Route Table | `AWS::EC2::RouteTable` |
| Route | `AWS::EC2::Route` |
| Security Group | `AWS::EC2::SecurityGroup` |
| Network ACL | `AWS::EC2::NetworkAcl` |
| EC2 Instance | `AWS::EC2::Instance` |
| EBS Volume | `AWS::EC2::Volume` |
| Elastic IP | `AWS::EC2::EIP` |
| NAT Gateway | `AWS::EC2::NatGateway` |
| Load Balancer | `AWS::ElasticLoadBalancingV2::LoadBalancer` |
| Target Group | `AWS::ElasticLoadBalancingV2::TargetGroup` |
| Listener | `AWS::ElasticLoadBalancingV2::Listener` |

## CloudFormation Stacks

A stack is a collection of AWS resources managed together.

Common operations:

- Create stack.
- Update stack.
- Delete stack.
- Roll back stack.

## AWS CLI Stack Commands

Create a stack:

```bash
aws cloudformation create-stack \
  --stack-name MyStack \
  --template-body file://template.yaml
```

Check stack status:

```bash
aws cloudformation describe-stacks --stack-name MyStack
```

List stacks:

```bash
aws cloudformation list-stacks
```

Validate a template:

```bash
aws cloudformation validate-template \
  --template-body file://template.yaml
```

Delete a stack:

```bash
aws cloudformation delete-stack --stack-name MyStack
```

## Debugging CloudFormation

Common issues:

- Invalid YAML indentation.
- Incorrect resource type.
- Incorrect property name.
- Missing required properties.
- Invalid AMI ID.
- Wrong region.
- Missing permissions.
- Resource dependencies.
- Invalid CIDR blocks.

**Important:** CloudFormation is sensitive to YAML indentation.

---

# 9. Web Servers and Linux Services

## Apache vs. Nginx

| Apache | Nginx |
|---|---|
| Popular web server | Popular web server |
| Supports multiple processing models | Event-driven architecture |
| Can use `.htaccess` | Does not use `.htaccess` |
| Commonly used for dynamic and static websites | Commonly used for static content and reverse proxying |

Both can serve web content over HTTP and HTTPS.

## Apache Installation

Ubuntu:

```bash
sudo apt update
sudo apt install apache2 -y
```

Check service:

```bash
sudo systemctl status apache2
```

Start:

```bash
sudo systemctl start apache2
```

Stop:

```bash
sudo systemctl stop apache2
```

Restart:

```bash
sudo systemctl restart apache2
```

Enable at startup:

```bash
sudo systemctl enable apache2
```

Disable at startup:

```bash
sudo systemctl disable apache2
```

## Nginx Installation

```bash
sudo apt update
sudo apt install nginx -y
```

Check:

```bash
sudo systemctl status nginx
```

## systemctl

`systemctl` manages system services through systemd.

| Command | Purpose |
|---|---|
| `systemctl status SERVICE` | Check service status |
| `systemctl start SERVICE` | Start service |
| `systemctl stop SERVICE` | Stop service |
| `systemctl restart SERVICE` | Restart service |
| `systemctl reload SERVICE` | Reload service configuration |
| `systemctl enable SERVICE` | Start at boot |
| `systemctl disable SERVICE` | Prevent startup at boot |

## System Logs

Linux stores logs that help diagnose problems.

### journalctl

View system logs:

```bash
sudo journalctl
```

View logs for a service:

```bash
sudo journalctl -u apache2
```

Follow logs:

```bash
sudo journalctl -u apache2 -f
```

View recent logs:

```bash
sudo journalctl -n 50
```

View logs since boot:

```bash
sudo journalctl -b
```

### Apache Logs

Ubuntu locations:

```text
/var/log/apache2/access.log
/var/log/apache2/error.log
```

View access logs:

```bash
sudo tail -f /var/log/apache2/access.log
```

View error logs:

```bash
sudo tail -f /var/log/apache2/error.log
```

### SSH Logs

```bash
sudo journalctl -u ssh
```

Follow SSH logs:

```bash
sudo journalctl -u ssh -f
```

---

# 10. Proxies and Load Balancers

## Proxy Servers

A proxy acts as an intermediary between clients and servers.

### Forward Proxy

A forward proxy represents the client.

```text
Client
  |
  v
Forward Proxy
  |
  v
Internet Server
```

Common purposes:

- Filtering internet access.
- Hiding client IP addresses from destination servers.
- Enforcing organizational policies.
- Caching content.

### Reverse Proxy

A reverse proxy represents the server.

```text
Client
  |
  v
Reverse Proxy
  |
  +------> Server 1
  |
  +------> Server 2
```

Common purposes:

- Load balancing.
- SSL/TLS termination.
- Routing requests.
- Hiding backend server details.

## Load Balancers

A load balancer distributes incoming traffic across multiple backend servers.

Purpose:

- Distribute workloads.
- Improve availability.
- Prevent one server from receiving all traffic.
- Support fault tolerance.
- Improve scalability.

### Important Terminology

| Term | Meaning |
|---|---|
| Listener | Checks for incoming connections on a port/protocol |
| Target Group | Collection of backend targets |
| Target | Backend server or resource |
| Health Check | Checks whether a target is healthy |
| Backend Pool | Group of servers receiving traffic |
| Distribution Algorithm | Determines which backend receives traffic |

## Layer 4 vs. Layer 7

### Layer 4 – Transport Layer

Operates using transport-level information.

Examples:

- TCP.
- UDP.
- Source and destination IP addresses.
- Port numbers.

Does not need to inspect HTTP application content.

### Layer 7 – Application Layer

Understands application-level information.

Examples:

- HTTP.
- HTTPS.
- URLs.
- HTTP headers.
- Hostnames.

Can route traffic based on:

- URL paths.
- Hostnames.
- HTTP headers.

### Comparison

| Layer 4 | Layer 7 |
|---|---|
| Transport layer | Application layer |
| TCP/UDP information | HTTP/HTTPS information |
| IP and ports | URLs and headers |
| Does not inspect HTTP paths | Can route by HTTP paths |

## Fault Tolerance

Fault tolerance means a system can continue operating when a component fails.

Examples:

- Multiple backend servers.
- Load balancing.
- Health checks.
- Multiple Availability Zones.
- Automatic replacement of failed instances.

**Important:** High availability reduces downtime. Fault tolerance focuses on continuing operation despite failures.

---

# 11. Monitoring and Docker Compose

## Monitoring

Monitoring tracks the health and performance of systems.

Common metrics:

- CPU utilization.
- Memory usage.
- Disk usage.
- Network traffic.
- Application response time.
- Service availability.

## Grafana

Grafana is a monitoring and visualization platform.

It displays information using dashboards and graphs.

Common uses:

- Visualizing system metrics.
- Monitoring infrastructure.
- Creating dashboards.
- Tracking performance.

## Docker Compose

Docker Compose allows multiple containers to be defined and managed using one YAML file.

File name:

```text
compose.yaml
```

or:

```text
docker-compose.yml
```

## Docker Compose Example

```yaml
services:
  web:
    image: nginx
    ports:
      - "8080:80"

  app:
    build: ./app
    ports:
      - "3000:3000"
```

## Important Docker Compose Sections

### services

Defines the containers that make up the application.

```yaml
services:
  web:
```

### image

Specifies an existing Docker image.

```yaml
image: nginx
```

### build

Specifies where Docker should find the Dockerfile.

```yaml
build: ./app
```

### ports

Maps host ports to container ports.

```yaml
ports:
  - "8080:80"
```

Format:

```text
HOST_PORT:CONTAINER_PORT
```

### volumes

Mounts storage into a container.

Bind mount:

```yaml
volumes:
  - ./website:/usr/share/nginx/html
```

Docker-managed volume:

```yaml
volumes:
  - website-data:/data

volumes:
  website-data:
```

## Bind Mount vs. Docker Volume

| Bind Mount | Docker Volume |
|---|---|
| Uses a specific host path | Managed by Docker |
| Host directory is directly accessible | Stored in Docker-managed storage |
| Useful for development | Useful for persistent application data |

## Docker Compose Commands

Start services:

```bash
docker compose up
```

Start in background:

```bash
docker compose up -d
```

Build and start:

```bash
docker compose up --build -d
```

Stop and remove containers/networks:

```bash
docker compose down
```

List services:

```bash
docker compose ps
```

View logs:

```bash
docker compose logs
```

Follow logs:

```bash
docker compose logs -f
```

---

# 12. Continuous Integration – GitHub Actions

## What Is Continuous Integration?

Continuous Integration (CI) automatically builds and tests code when changes occur.

Common purposes:

- Build applications.
- Run automated tests.
- Build Docker images.
- Push images to registries.
- Detect errors early.

## GitHub Actions Terminology

| Term | Meaning |
|---|---|
| Workflow | Automated process |
| Event | Trigger that starts a workflow |
| Runner | Machine that executes the workflow |
| Job | Group of steps |
| Step | Individual task within a job |
| Action | Reusable unit of automation |
| `uses` | Specifies an action to run |
| `with` | Provides inputs to an action |
| `run` | Executes a shell command |
| Secrets | Securely stored sensitive values |

## Workflow Location

GitHub Actions workflow files belong in:

```text
.github/workflows/
```

Example:

```text
.github/
  workflows/
    ci.yml
```

## Workflow Example

```yaml
name: CI

on:
  push:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v6

      - name: Display message
        run: echo "Hello from GitHub Actions"
```

## Important Workflow Sections

### name

```yaml
name: CI
```

Names the workflow.

### on

Defines the event that triggers the workflow.

Example:

```yaml
on:
  push:
    branches:
      - main
```

Runs when code is pushed to `main`.

Other events:

```yaml
on:
  pull_request:
```

```yaml
on:
  workflow_dispatch:
```

Manually starts the workflow.

```yaml
on:
  workflow_run:
    workflows: ["CI"]
    types:
      - completed
```

Runs after a specified workflow completes.

### jobs

Defines the jobs in the workflow.

```yaml
jobs:
  build:
```

### runs-on

Defines which runner executes the job.

```yaml
runs-on: ubuntu-latest
```

### steps

Defines the tasks inside a job.

```yaml
steps:
  - name: Checkout
    uses: actions/checkout@v6
```

### uses vs. run

`uses` runs a reusable GitHub Action.

```yaml
uses: actions/checkout@v6
```

`run` executes a shell command.

```yaml
run: echo "Hello"
```

### with

Provides configuration to an action.

Example:

```yaml
- name: Checkout
  uses: actions/checkout@v6
  with:
    fetch-depth: 0
```

## GitHub Secrets

Secrets store sensitive information.

Examples:

- Docker Hub username.
- Docker Hub access token.
- Webhook secrets.

Access secrets:

```yaml
${{ secrets.DOCKER_USERNAME }}
```

```yaml
${{ secrets.DOCKER_TOKEN }}
```

Never hardcode passwords or access tokens in workflow files.

## Semantic Versioning

Semantic versioning uses:

```text
MAJOR.MINOR.PATCH
```

Example:

```text
v1.2.3
```

| Component | Meaning |
|---|---|
| MAJOR | Breaking/incompatible changes |
| MINOR | New backward-compatible functionality |
| PATCH | Backward-compatible bug fixes |

Examples:

- `v1.0.0`: Initial release.
- `v1.1.0`: New feature.
- `v1.1.1`: Bug fix.
- `v2.0.0`: Breaking change.

## GitHub Tags

Create a version tag:

```bash
git tag v1.0.0
```

Push tag:

```bash
git push origin v1.0.0
```

GitHub Actions can trigger when a tag is pushed.

Example:

```yaml
name: Docker CI

on:
  push:
    tags:
      - 'v*'

jobs:
  docker:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v6

      - name: Login to Docker Hub
        uses: docker/login-action@v4
        with:
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_TOKEN }}

      - name: Build and Push
        uses: docker/build-push-action@v6
        with:
          context: ./Project6
          push: true
          tags: USERNAME/IMAGE:${{ github.ref_name }}
```

**Important:** `github.ref_name` provides the name of the Git reference. For a tag-triggered workflow, it provides the tag name.

## CI Process

```text
Developer
   |
   v
Git Commit
   |
   v
Push Git Tag
   |
   v
GitHub Actions Triggered
   |
   v
Runner Starts
   |
   v
Checkout Repository
   |
   v
Login to Docker Hub
   |
   v
Build Docker Image
   |
   v
Push Image to Docker Hub
```

---

# 13. Continuous Deployment and Webhooks

## Continuous Deployment (CD)

Continuous Deployment automates delivering and deploying software changes.

In this course, the general process is:

1. GitHub Actions builds a Docker image.
2. Image is pushed to Docker Hub.
3. A webhook event is sent.
4. A server receives the webhook.
5. The webhook listener processes the request.
6. The server runs a deployment script.
7. The running container is updated.

## Webhooks

A webhook allows one application to notify another application when an event occurs.

Example:

```text
GitHub
   |
   | HTTP POST Payload
   v
Webhook Listener
   |
   v
Deployment Script
   |
   v
Docker Container Updated
```

### Payload Sender

The payload sender generates and sends the HTTP request.

Examples:

- GitHub.
- Docker Hub.

### Listener

The listener receives incoming webhook requests.

Examples:

- Webhook service.
- Custom HTTP application.

## Webhook Terminology

| Term | Meaning |
|---|---|
| Payload | Data sent in an HTTP request |
| Sender | Application sending the webhook |
| Listener | Application receiving the webhook |
| Endpoint | URL receiving the request |
| HTTP POST | Request method commonly used for webhooks |
| Secret | Value used to verify the webhook |
| HMAC | Message authentication code based on a secret |
| Header | Metadata included in an HTTP request |
| Delivery | One webhook request sent to the listener |

## Webhook Configuration Considerations

Important things to configure:

- Correct destination URL.
- Correct HTTP method.
- Correct trigger event.
- Correct secret.
- Correct headers.
- Valid payload.
- Firewall permissions.
- Listener service running.
- Deployment script permissions.

## HMAC Signature

HMAC stands for Hash-based Message Authentication Code.

It helps verify that a webhook request was generated by someone who knows the shared secret.

Example GitHub header:

```text
X-Hub-Signature-256
```

The receiver validates the signature using the shared secret and the request body.

**Important:** A webhook secret should not be exposed publicly.

## Webhook Listener

A webhook listener waits for incoming HTTP requests.

Example installation concept using a downloaded webhook executable:

```bash
webhook -hooks hooks.json -verbose
```

- `-hooks`: Specifies the hooks configuration file.
- `-verbose`: Displays detailed logging information.

## hooks.json Example

```json
[
  {
    "id": "refresh-container",
    "execute-command": "/home/ubuntu/deployment/refresh.sh",
    "command-working-directory": "/home/ubuntu/deployment",
    "response-message": "Deployment triggered"
  }
]
```

This defines a hook named `refresh-container`.

**Note:** Actual hook configurations may also include trigger rules and authentication checks, depending on the listener configuration.

## Refresh Script Example

`refresh.sh`:

```bash
#!/bin/bash

docker pull USERNAME/IMAGE:latest

docker stop mycontainer || true

docker rm mycontainer || true

docker run -d \
  --name mycontainer \
  -p 80:80 \
  USERNAME/IMAGE:latest
```

Make the script executable:

```bash
chmod +x refresh.sh
```

## Running Webhook as a Service

A systemd service allows a program to run in the background and start automatically.

Example service file:

```ini
[Unit]
Description=Webhook Listener
After=network.target

[Service]
User=ubuntu
WorkingDirectory=/home/ubuntu/deployment
ExecStart=/usr/local/bin/webhook -hooks /home/ubuntu/deployment/hooks.json -verbose
Restart=always

[Install]
WantedBy=multi-user.target
```

Save as:

```text
webhook.service
```

Copy into systemd:

```bash
sudo cp webhook.service /etc/systemd/system/webhook.service
```

Reload systemd:

```bash
sudo systemctl daemon-reload
```

Enable the service:

```bash
sudo systemctl enable webhook
```

Start the service:

```bash
sudo systemctl start webhook
```

Check status:

```bash
sudo systemctl status webhook
```

Restart:

```bash
sudo systemctl restart webhook
```

Stop:

```bash
sudo systemctl stop webhook
```

## Webhook Logs

View service logs:

```bash
sudo journalctl -u webhook
```

Follow logs:

```bash
sudo journalctl -u webhook -f
```

View recent logs:

```bash
sudo journalctl -u webhook -n 50
```

## Webhook Troubleshooting

| Problem | Possible Cause |
|---|---|
| Hook not found | Incorrect hook ID or endpoint |
| Listener not running | Service failed or was not started |
| Connection refused | Listener not listening on the port |
| Timeout | Firewall or network issue |
| Permission denied | Script lacks execution permissions |
| Could not load hooks | Invalid JSON or incorrect hooks file path |
| Deployment fails | Docker command or image problem |
| Invalid signature | Incorrect webhook secret or signature validation |

Important commands:

```bash
sudo systemctl status webhook
```

```bash
sudo journalctl -u webhook -f
```

```bash
sudo systemctl restart webhook
```

```bash
sudo ss -tulnp
```

Check listening ports.

```bash
cat hooks.json
```

View webhook configuration.

```bash
ls -l refresh.sh
```

Check script permissions.

---

# 14. Projects 1–7 Review

This section connects the course concepts to the actual projects.

## Project 1 – Git, Docker, and SSH

Main topics:

- Git and GitHub basics.
- Docker commands.
- SSH connections.
- GitHub SSH authentication.
- AWS SSH authentication.

Be able to:

- Clone a repository.
- Initialize a repository.
- Stage and commit changes.
- Push and pull changes.
- Build and run containers.
- Connect to remote machines.
- Understand public and private SSH keys.

## Project 2 – Containerization

Main topics:

- Building Docker containers.
- Containerizing an application.
- Installing dependencies.
- Using Dockerfiles.
- Running Git servers in containers.
- Containerizing the prerequisite scraper.

Be able to:

- Identify the base image.
- Copy files into an image.
- Install required dependencies.
- Build an image.
- Run a container.
- Map ports.
- Understand container isolation.

## Project 3 – Manual AWS Infrastructure

Main topics:

- Creating a VPC.
- Creating subnets.
- Configuring NACLs.
- Configuring Security Groups.
- Selecting an AMI.
- Selecting an EC2 instance type.
- Configuring SSH access.
- Assigning an Elastic IP.

Be able to explain:

- Why a VPC is needed.
- Public vs. private subnets.
- What an Internet Gateway does.
- How route tables work.
- Security Group vs. NACL.
- Why an Elastic IP is useful.
- How to connect using SSH.

## Project 4 – CloudFormation

Main topics:

- Infrastructure as Code.
- YAML and JSON.
- CloudFormation templates.
- Resource definitions.
- Debugging templates.

Be able to:

- Create a template.
- Define resources.
- Configure VPCs and networking.
- Use `!Ref`.
- Use `!GetAtt`.
- Create and update stacks.
- Identify YAML formatting problems.

## Project 5 – Load Balancing and NAT

Main topics:

- CloudFormation.
- Public and private subnets.
- NAT Gateway.
- EC2 instances.
- Load balancers.
- Target groups.
- Backend hosts serving content.

Be able to explain:

- Why a NAT Gateway is used.
- Why backend instances are placed in private subnets.
- How traffic reaches the load balancer.
- What a target group does.
- What a health check does.
- Layer 4 vs. Layer 7.
- Fault tolerance.

## Project 6 – Continuous Integration

Main topics:

- GitHub Actions.
- Docker Hub.
- Semantic versioning.
- Git tags.
- Automated Docker builds.

Be able to:

- Create a GitHub Actions workflow.
- Understand workflow triggers.
- Identify jobs and steps.
- Use `uses` and `with`.
- Store Docker Hub credentials as secrets.
- Build a Docker image.
- Push an image to Docker Hub.
- Trigger a workflow using Git tags.

Example:

```bash
git tag v1.0.0
git push origin v1.0.0
```

## Project 7 – Continuous Deployment

Main topics:

- Webhooks.
- Payload sending.
- Webhook listener.
- Deployment scripts.
- systemd services.
- Docker image updates.
- Logging and troubleshooting.

Be able to:

- Configure a webhook endpoint.
- Understand webhook payloads.
- Configure the listener.
- Create `hooks.json`.
- Create an executable deployment script.
- Configure a systemd service.
- Check service status.
- View service logs.
- Troubleshoot failed webhook deliveries.

---

# 15. Important Command Cheat Sheet

## Linux

```bash
pwd
ls -la
cd ..
mkdir folder
touch file.txt
cp file.txt backup.txt
mv file.txt new.txt
rm file.txt
cat file.txt
nano file.txt
```

## Users and Permissions

```bash
whoami
id
groups
sudo adduser username
sudo groupadd groupname
sudo usermod -aG groupname username
chmod 755 file.sh
chown username:groupname file.txt
```

## SSH

```bash
ssh-keygen -t ed25519
ssh username@IP_ADDRESS
ssh -i key.pem ubuntu@IP_ADDRESS
chmod 400 key.pem
sudo systemctl status ssh
sudo systemctl restart ssh
```

## Git

```bash
git clone URL
git init
git status
git add .
git commit -m "message"
git push
git pull
git fetch
git merge branch
git branch
git switch main
git switch -c feature
git rm file.txt
git rm --cached file.txt
git tag v1.0.0
git push origin v1.0.0
```

## Docker

```bash
docker pull nginx
docker push USERNAME/IMAGE
docker images
docker ps
docker ps -a
docker run -d -p 8080:80 nginx
docker exec -it CONTAINER_ID bash
docker attach CONTAINER_ID
docker start CONTAINER_ID
docker stop CONTAINER_ID
docker kill CONTAINER_ID
docker rm CONTAINER_ID
docker build -t myapp:v1 .
docker inspect CONTAINER_ID
docker logs CONTAINER_ID
docker login
```

## Docker Compose

```bash
docker compose up
docker compose up -d
docker compose up --build -d
docker compose down
docker compose ps
docker compose logs
docker compose logs -f
```

## AWS / CloudFormation

```bash
aws cloudformation validate-template --template-body file://template.yaml

aws cloudformation create-stack --stack-name MyStack --template-body file://template.yaml

aws cloudformation describe-stacks --stack-name MyStack

aws cloudformation delete-stack --stack-name MyStack
```

## Services and Logs

```bash
sudo systemctl status apache2
sudo systemctl start apache2
sudo systemctl stop apache2
sudo systemctl restart apache2
sudo systemctl enable apache2

sudo journalctl -u apache2
sudo journalctl -u ssh
sudo journalctl -u webhook
sudo journalctl -u webhook -f
```

## Networking

```bash
ip addr
ip route
ping 8.8.8.8
curl http://localhost
ss -tulnp
sudo iptables -L -n -v
```

---

# 16. Final Exam Quick Review – Important Differences

| Topic | Difference to Remember |
|---|---|
| Public vs. Private SSH Key | Public is shared; private stays secret |
| `authorized_keys` vs. `known_hosts` | Allowed client keys vs. known server identities |
| `chmod` vs. `chown` | Changes permissions vs. ownership |
| `git fetch` vs. `git pull` | Downloads changes vs. downloads and integrates changes |
| `git add` vs. `git commit` | Stages changes vs. saves a snapshot |
| `git rm` vs. `git rm --cached` | Deletes file and tracking vs. removes tracking only |
| Image vs. Container | Template vs. running/stopped instance |
| `docker run` vs. `docker start` | Creates and starts a container vs. starts an existing container |
| `docker stop` vs. `docker kill` | Graceful stop vs. immediate termination |
| `docker attach` vs. `docker exec` | Connects to main process vs. starts another process |
| `docker build` vs. `docker pull` | Builds an image vs. downloads an image |
| `RUN` vs. `CMD` | Runs during image build vs. runs when container starts |
| Bind Mount vs. Docker Volume | Host path vs. Docker-managed storage |
| IaaS vs. PaaS vs. SaaS | Infrastructure vs. platform vs. software |
| Public vs. Private Subnet | Route to IGW vs. no direct IGW route |
| Security Group vs. NACL | Stateful vs. stateless |
| Public IP vs. Elastic IP | May change vs. static allocated IP |
| Internet Gateway vs. NAT Gateway | Internet connectivity for public resources vs. outbound connectivity for private resources |
| AMI vs. EBS | Instance template vs. persistent block storage |
| `!Ref` vs. `!GetAtt` | References a resource/parameter vs. retrieves a resource attribute |
| Apache vs. Nginx | Two different web server implementations |
| Forward vs. Reverse Proxy | Represents client vs. represents server |
| Layer 4 vs. Layer 7 | Transport-level vs. application-level load balancing |
| Fault Tolerance vs. High Availability | Continues through failures vs. minimizes downtime |
| CI vs. CD | Automates building/testing vs. automates delivery/deployment |
| Workflow vs. Job vs. Step | Entire automation vs. group of tasks vs. individual task |
| `uses` vs. `run` | Executes a reusable action vs. runs a shell command |
| Webhook Sender vs. Listener | Sends the event vs. receives the event |
| Payload vs. Endpoint | Data being sent vs. URL receiving it |

---

# 17. Things to Memorize Before the Final

- [ ] SSH uses port 22.
- [ ] HTTP uses port 80.
- [ ] HTTPS uses port 443.
- [ ] DNS commonly uses port 53.
- [ ] Git uses version control.
- [ ] GitHub hosts Git repositories.
- [ ] Docker images create containers.
- [ ] Containers share the host kernel.
- [ ] `docker run` creates and starts a container.
- [ ] `docker exec` executes a command inside a running container.
- [ ] `docker stop` gracefully stops a container.
- [ ] `FROM` defines a Dockerfile base image.
- [ ] `COPY` copies files into an image.
- [ ] `RUN` executes during image building.
- [ ] `CMD` defines the default container startup command.
- [ ] A VPC is an isolated AWS network.
- [ ] A public subnet has a route to an Internet Gateway.
- [ ] A private subnet does not have a direct route to an Internet Gateway.
- [ ] Security Groups are stateful.
- [ ] Network ACLs are stateless.
- [ ] NAT Gateways provide outbound internet connectivity for private subnet resources.
- [ ] Elastic IPs are static public IPv4 addresses.
- [ ] AMI IDs are region-specific.
- [ ] CloudFormation is Infrastructure as Code.
- [ ] `systemctl` manages Linux services.
- [ ] `journalctl` views system logs.
- [ ] Reverse proxies represent backend servers.
- [ ] Load balancers distribute traffic.
- [ ] Layer 4 operates at the transport layer.
- [ ] Layer 7 operates at the application layer.
- [ ] Docker Compose manages multiple containers.
- [ ] GitHub Actions automates workflows.
- [ ] Git tags can trigger GitHub Actions.
- [ ] Semantic versioning follows MAJOR.MINOR.PATCH.
- [ ] Webhooks send HTTP requests when events occur.
- [ ] HMAC helps verify webhook authenticity.
- [ ] systemd can run a webhook listener as a background service.

---

**End of CEG 3120 Final Exam Study Guide**
