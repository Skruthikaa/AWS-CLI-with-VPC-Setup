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


