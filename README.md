# **1. Introduction to CLI and AWS CLI**

## **1.1 What is CLI (Command Line Interface)?**

A **Command Line Interface (CLI)** is a text-based interface used to interact with a computer system by typing commands. Unlike graphical interfaces, where users click buttons and menus, CLI requires users to enter specific commands to perform operations.

In a CLI environment:

* Users type commands into a terminal or shell
* The system processes the command
* Output is displayed as text

Common examples of CLI environments include:

* Command Prompt (Windows)
* Terminal (Linux/macOS)

CLI is widely used by developers and system administrators because it provides:

* Faster execution of tasks
* Greater control over the system
* Ability to automate repetitive operations

---

## **1.2 What is AWS CLI (Amazon Web Services Command Line Interface)?**

The **AWS CLI** is a unified tool provided by Amazon Web Services that allows users to manage AWS services directly from the command line.

Using AWS CLI, you can control and automate AWS resources such as:

* Virtual machines (EC2)
* Storage services (S3)
* Networking components (VPC, Subnets, etc.)

Instead of navigating through the AWS Management Console (GUI), users can execute commands to:

* Create resources
* Configure infrastructure
* Monitor services
* Automate deployments

### Key Features of AWS CLI:

* Unified access to all AWS services
* Scriptable and automatable
* Faster than GUI for repetitive tasks
* Supports infrastructure as code practices

---

# **2. Difference Between CLI and GUI**

| Feature        | CLI (Command Line Interface) | GUI (Graphical User Interface)      |
| -------------- | ---------------------------- | ----------------------------------- |
| Interaction    | Text-based commands          | Visual interaction (buttons, menus) |
| Ease of Use    | Requires learning commands   | Easy for beginners                  |
| Speed          | Faster for experienced users | Slower for repetitive tasks         |
| Automation     | Highly automatable (scripts) | Limited automation                  |
| Resource Usage | Low                          | Higher                              |
| Flexibility    | Very high                    | Limited compared to CLI             |

### Summary:

* **CLI** is powerful and efficient for advanced users and automation.
* **GUI** is user-friendly and ideal for beginners or simple tasks.

---

# **3. Why Use CLI Instead of GUI in AWS?**

Using AWS CLI provides several advantages over the graphical interface:

### **3.1 Automation**

CLI allows you to write scripts to automate tasks such as:

* Creating multiple resources at once
* Deploying infrastructure repeatedly
* Scheduling operations

### **3.2 Speed and Efficiency**

Tasks that take multiple clicks in GUI can be executed with a single command in CLI.

### **3.3 Consistency**

Commands can be reused, ensuring consistent configuration across environments.

### **3.4 Remote Management**

You can manage AWS resources from any system without needing browser access.

### **3.5 Infrastructure as Code (IaC)**

CLI integrates well with scripting tools to manage infrastructure programmatically.

---


# **5. When to Use CLI vs GUI**

### Use CLI when:

* You need automation
* You are managing multiple resources
* You want faster execution
* You are working in DevOps or scripting environments

### Use GUI when:

* You are learning AWS
* You need visualization
* You are performing one-time tasks

---

# **4. Tasks Performed Using AWS CLI Instead of GUI**

Using AWS CLI, you can perform almost all operations available in the AWS Console

## **4.1 Networking Setup**

* Create a **VPC (Virtual Private Cloud)**
* Create and attach an **Internet Gateway (IGW)**
* Create **Subnets** (Public & Private)
* Configure **Route Tables**
* Associate subnets with route tables
* Configure **Network ACLs (NACLs)**
* Create and manage **Security Groups (SG)**

---

## **0. Prepare EC2 Instance for AWS CLI**

### **Theory**

To run AWS CLI commands, you need a host (EC2 instance) with permissions. Using an **IAM role** attached to the EC2 instance is the **best practice** because it provides temporary credentials securely.

---

### **Steps**

#### **0.1 Create IAM Role**

1. Go to AWS Console → IAM → Roles → Create Role
2. Select **AWS Service → EC2**
3. Attach policy: `AdminstratorFullAccess` or custom VPC permissions
4. Name: `cli-role`

<img width="1900" height="782" alt="Screenshot 2026-04-22 141627" src="https://github.com/user-attachments/assets/f2043818-2f72-48d3-9e7c-3e0b72b28a44" />

<img width="1919" height="579" alt="Screenshot 2026-04-22 141606" src="https://github.com/user-attachments/assets/8914b908-5dac-4888-9e02-65df958e947e" />

<img width="1902" height="821" alt="Screenshot 2026-04-22 141721" src="https://github.com/user-attachments/assets/6a5e4958-fc15-47ad-ab42-d7a78ce81148" />

---

#### **0.2 Launch EC2 Instance**

* AMI: Ubuntu 22.04 LTS
* Instance Type: t3.medium
* Attach IAM Role: `cli-role`


<img width="1919" height="835" alt="Screenshot 2026-04-22 141405" src="https://github.com/user-attachments/assets/1b8a5623-f46c-408d-92ee-26dcec6cf405" />

<img width="1900" height="507" alt="Screenshot 2026-04-22 141811" src="https://github.com/user-attachments/assets/9ec2757e-6656-4e5d-b1d0-d15fd17f2dcc" />

<img width="1917" height="468" alt="Screenshot 2026-04-22 141824" src="https://github.com/user-attachments/assets/b5cbd448-bd00-4ea6-b57e-14aa52574db3" />


---

#### **0.3 Connect via SSH**

```bash
ssh -i my-key.pem ubuntu@<EC2_PUBLIC_IP>
```

---

#### **0.4 Install AWS CLI**

```bash
sudo apt update -y
sudo apt install -y unzip curl
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install
aws --version
```

>  If using IAM role, no `aws configure` needed.


<img width="1474" height="285" alt="Screenshot 2026-04-22 142250" src="https://github.com/user-attachments/assets/328e775d-86f6-42b7-a1e9-b77d29fc3773" />

---

## **1. Create a VPC**

### **Theory**

A VPC is a **logically isolated network** in AWS where you can launch resources.

### **Command**

```bash
aws ec2 create-vpc --cidr-block 10.0.0.0/16 \
--tag-specifications 'ResourceType=vpc,Tags=[{Key=Name,Value=MyVPC}]' \
--region us-east-1
```

<img width="1475" height="607" alt="Screenshot 2026-04-22 142617" src="https://github.com/user-attachments/assets/82e38e68-bef5-42c9-a3d0-2fb504e80429" />

---

## **2. Create and Attach Internet Gateway (IGW)**

### **Theory**

IGW allows **public subnet instances** to access the internet.

### **Commands**

```bash
# Create IGW
aws ec2 create-internet-gateway \
--tag-specifications 'ResourceType=internet-gateway,Tags=[{Key=Name,Value=MyIGW}]' \
--region us-east-1

# Attach IGW to VPC
aws ec2 attach-internet-gateway --internet-gateway-id <IGW_ID> --vpc-id <VPC_ID> --region us-east-1
```


<img width="1477" height="428" alt="Screenshot 2026-04-22 142815" src="https://github.com/user-attachments/assets/1e60ec57-e7c6-415b-a775-6db21781dd19" />

<img width="1478" height="132" alt="Screenshot 2026-04-22 143222" src="https://github.com/user-attachments/assets/1c7600d8-2b89-4cb2-83c0-fa66fae89a65" />


---

## **3. Create Subnets (Public & Private)**

### **Theory**

* **Public Subnet:** Has internet access
* **Private Subnet:** No direct internet access

### **Commands**

```bash
# Public Subnet
aws ec2 create-subnet --vpc-id <VPC_ID> --cidr-block 10.0.1.0/24 \
--availability-zone us-east-1a \
--tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=Public-Subnet},{Key=Type,Value=Public}]' \
--region us-east-1

# Private Subnet
aws ec2 create-subnet --vpc-id <VPC_ID> --cidr-block 10.0.2.0/24 \
--availability-zone us-east-1b \
--tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=Private-Subnet},{Key=Type,Value=Private}]' \
--region us-east-1
```


<img width="1919" height="958" alt="Screenshot 2026-04-22 145852" src="https://github.com/user-attachments/assets/8df961e7-5871-487f-8c45-4e2aabeb5907" />

<img width="1919" height="976" alt="Screenshot 2026-04-22 145923" src="https://github.com/user-attachments/assets/11fee007-65f7-4a4f-8d8f-3ca77a2347a2" />


---

## **4. Configure Route Tables**

### **Theory**

Route tables control **network traffic** in the VPC.

### **Commands**

```bash
# Create Public Route Table
aws ec2 create-route-table --vpc-id <VPC_ID> \
--tag-specifications 'ResourceType=route-table,Tags=[{Key=Name,Value=Public-RT}]' \
--region us-east-1

# Create Private Route Table
aws ec2 create-route-table --vpc-id <VPC_ID> \
--tag-specifications 'ResourceType=route-table,Tags=[{Key=Name,Value=Private-RT}]' \
--region us-east-1

# Add internet route
aws ec2 create-route --route-table-id <PUBLIC_RT_ID> \
--destination-cidr-block 0.0.0.0/0 --gateway-id <IGW_ID> \
--region us-east-1
```


<img width="1680" height="820" alt="Screenshot 2026-04-22 150347" src="https://github.com/user-attachments/assets/d53290cd-7da2-4654-b6f2-24b9134f1aeb" />

<img width="1919" height="829" alt="Screenshot 2026-04-22 150408" src="https://github.com/user-attachments/assets/6ff86050-18c2-4b71-861c-7d8060705b28" />

<img width="1919" height="264" alt="Screenshot 2026-04-22 150642" src="https://github.com/user-attachments/assets/d627920e-96ae-4c0b-b43f-90129ccaeb2b" />


---

## **5. Associate Subnets with Route Tables**

### **Commands**

```bash
# Public Subnet → Public RT
aws ec2 associate-route-table --subnet-id <PUBLIC_SUBNET_ID> --route-table-id <PUBLIC_RT_ID> --region us-east-1

# Private Subnet → Private RT
aws ec2 associate-route-table --subnet-id <PRIVATE_SUBNET_ID> --route-table-id <PRIVATE_RT_ID> --region us-east-1
```


<img width="1919" height="469" alt="Screenshot 2026-04-22 151057" src="https://github.com/user-attachments/assets/bf3b7b15-2719-4093-992e-59584155f6d7" />


---

## **6. Configure Network ACLs (NACLs)**

### **Theory**

NACLs are **stateless subnet-level firewalls** controlling traffic in and out of subnets.

### **Commands**

```bash
# Create NACL
aws ec2 create-network-acl --vpc-id <VPC_ID> \
--tag-specifications 'ResourceType=network-acl,Tags=[{Key=Name,Value=Main-NACL}]' \
--region us-east-1

# Add Allow All Rules
aws ec2 create-network-acl-entry --network-acl-id <NACL_ID> --rule-number 100 --protocol -1 --rule-action allow --ingress --cidr-block 0.0.0.0/0 --region us-east-1
aws ec2 create-network-acl-entry --network-acl-id <NACL_ID> --rule-number 100 --protocol -1 --rule-action allow --egress --cidr-block 0.0.0.0/0 --region us-east-1

# Associate NACL with Public Subnet
aws ec2 replace-network-acl-association --association-id <PUBLIC_ASSOCIATION_ID> --network-acl-id <NACL_ID> --region us-east-1

# Associate NACL with Private Subnet
aws ec2 replace-network-acl-association --association-id <PRIVATE_ASSOCIATION_ID> --network-acl-id <NACL_ID> --region us-east-1
```

<img width="1906" height="956" alt="Screenshot 2026-04-22 152533" src="https://github.com/user-attachments/assets/d16d8c45-cd92-4496-a843-77dce83f19e0" />

<img width="1919" height="294" alt="Screenshot 2026-04-22 163124" src="https://github.com/user-attachments/assets/7e98487c-f148-44b6-b017-3a0400a6a1fa" />

<img width="1919" height="718" alt="Screenshot 2026-04-22 160245" src="https://github.com/user-attachments/assets/0b20a343-2b00-4bc5-b615-8ceb10f888a8" />

<img width="1919" height="756" alt="Screenshot 2026-04-22 160307" src="https://github.com/user-attachments/assets/ad1b7efa-a471-4d6a-b2a9-fc390c4ce054" />

---

## **7. Create and Manage Security Groups (SG)**

### **Theory**

SGs are **stateful instance-level firewalls**.

### **Commands**

```bash
# Create Security Group
aws ec2 create-security-group --group-name Web-SG --description "Allow HTTP and SSH" --vpc-id <VPC_ID> \
--tag-specifications 'ResourceType=security-group,Tags=[{Key=Name,Value=Web-SG}]' \
--region us-east-1

# Allow SSH
aws ec2 authorize-security-group-ingress --group-id <SG_ID> --protocol tcp --port 22 --cidr 0.0.0.0/0 --region us-east-1

# Allow HTTP
aws ec2 authorize-security-group-ingress --group-id <SG_ID> --protocol tcp --port 80 --cidr 0.0.0.0/0 --region us-east-1
```

<img width="1919" height="346" alt="Screenshot 2026-04-22 152118" src="https://github.com/user-attachments/assets/3a01507c-ab8c-47d1-ad82-a8416d6f51f7" />

<img width="1919" height="937" alt="Screenshot 2026-04-22 152134" src="https://github.com/user-attachments/assets/8358f66e-b728-46d6-86a8-3eb2e567161e" />

<img width="1919" height="709" alt="Screenshot 2026-04-22 160207" src="https://github.com/user-attachments/assets/89ffacc5-b0fd-4b19-aefd-c59c0b6ae625" />

---

## **8. Verification Steps**

1. **Check Subnets**

```bash
aws ec2 describe-subnets --filters "Name=vpc-id,Values=<VPC_ID>" --region us-east-1
```

2. **Check Route Tables**

```bash
aws ec2 describe-route-tables --route-table-ids <RTB_ID> --region us-east-1
```

3. **Check NACL**

```bash
aws ec2 describe-network-acls --network-acl-ids <NACL_ID> --region us-east-1
```

<img width="1908" height="857" alt="Screenshot 2026-04-22 160125" src="https://github.com/user-attachments/assets/7d0cde6e-8158-4be5-9a69-33c1ef61683b" />


---

## **Summary Table**

| Component      | Purpose                       |
| -------------- | ----------------------------- |
| EC2 Instance   | AWS CLI host                  |
| IAM Role       | Secure permissions for CLI    |
| VPC            | Isolated network              |
| Subnets        | Public & Private              |
| IGW            | Public subnet internet access |
| Route Tables   | Traffic routing               |
| NACL           | Subnet-level firewall         |
| Security Group | Instance-level firewall       |

---



