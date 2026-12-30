# Building and Securing a Small Office Network Using Cisco Packet Tracer

This project focuses on designing, implementing, and securing a small office network for **NetCore Solutions** using Cisco Packet Tracer. The network connects three departments (Admin, Sales, and Human Resources) using routers and switches, with IP addressing and Access Control Lists (ACLs) configured to support communication while protecting sensitive company information.

## Table of Contents

- [Project Overview](#project-overview)
- [Network Topology](#network-topology)
- [Tools and Technologies](#tools-and-technologies)
- [Configuration Steps](#configuration-steps)
- [Results and Findings](#results-and-findings)
- [Author](#author)

## Project Overview

The purpose of this project was to design and configure a functional and secure Local Area Network (LAN) for **NetCore Solutions**, a company with three departments:

- **Admin:** Handles internal company operations and sensitive information.
- **Sales:** Responsible for customer-related activities.
- **Human Resources (HR):** Handles recruitment and employee-related activities.

Before the project, the company did not have a properly organized network, making communication and information sharing between departments difficult.

To address these challenges, I designed a star-based network topology using Cisco Packet Tracer. Each department was assigned a separate IP address range, and a router was configured to enable communication between the departmental networks.

I also implemented a named Extended Access Control List (ACL) to restrict traffic from the HR network to the Admin network while allowing other required communication.

**Project Objectives:**

- Design a functional network topology.
- Connect the Admin, Sales, and HR departments.
- Configure IP addresses, subnet masks, and default gateways.
- Enable communication between departmental networks.
- Implement a named Extended ACL.
- Restrict unauthorized access from HR to Admin.
- Test and verify network connectivity and security.

## Network Topology

The project uses a **star-based network topology** consisting of a central router connected to three departmental switches.

Each switch connects the computers within its respective department. The router handles communication between the different departmental networks.

**Network Devices:**

- 1 Router
- 3 Network switches
- Computers for Admin, Sales, and HR departments
- 1 Server
- Ethernet network cables

### IP Addressing Scheme

Each department was assigned a separate `/24` network.

| Department | Network Address | Default Gateway |
|---|---|---|
| Admin | `192.168.10.0/24` | `192.168.10.1` |
| Sales | `192.168.20.0/24` | `192.168.20.1` |
| HR | `192.168.30.0/24` | `192.168.30.1` |

**Example PC Configurations:**

| Device | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|
| Admin PC | `192.168.10.2` | `255.255.255.0` | `192.168.10.1` |
| Sales PC | `192.168.20.2` | `255.255.255.0` | `192.168.20.1` |
| HR PC | `192.168.30.3` | `255.255.255.0` | `192.168.30.1` |

*Note: The Admin PC address above reflects the destination used in the documented Sales-to-Admin ping test.*

## Tools and Technologies

The following tools and technologies were used:

- **Cisco Packet Tracer:** Network design, simulation, and configuration.
- **Cisco Router:** Routing between departmental networks.
- **Network Switches:** Connecting computers within each department.
- **Windows PCs:** End devices used for network communication and testing.
- **IPv4 Addressing:** Assigning IP addresses to network devices.
- **Subnet Mask:** Identifying network boundaries.
- **Access Control Lists (ACLs):** Controlling network traffic and restricting unauthorized access.
- **Command Prompt:** Performing network connectivity tests.
- **Ping:** Verifying communication between devices.

## Configuration Steps

### 1. Network Topology Design

- Opened Cisco Packet Tracer.
- Created a star-based network topology.
- Added one router and three switches.
- Added computers for the Admin, Sales, and HR departments.
- Added a server.
- Connected the devices using Ethernet cables.

### 2. IP Address Configuration

Configured the computers with static IPv4 addresses.

For each computer:

- Opened the **Desktop** section.
- Selected **IP Configuration**.
- Entered the IP address.
- Entered the subnet mask `255.255.255.0`.
- Configured the appropriate default gateway.

### 3. Router Configuration

Configured the router to connect the departmental networks.

The basic router configuration included:

```bash
enable
configure terminal
hostname Netcore

interface GigabitEthernet0/0
ip address 192.168.10.1 255.255.255.0
no shutdown
exit

interface GigabitEthernet0/1
ip address 192.168.20.1 255.255.255.0
no shutdown
exit

interface GigabitEthernet0/2
ip address 192.168.30.1 255.255.255.0
no shutdown
exit

end
```

### 4. Network Connectivity Testing

After configuring the router and assigning IP addresses, I used the `ping` command to test communication between computers.

Example: Testing connectivity from the Sales PC to the Admin PC.

```bash
ping 192.168.10.2
```

The test returned successful replies, confirming that the Sales computer could communicate with the Admin computer before implementing the security restrictions.

### 5. Access Control List (ACL) Configuration

To improve network security, I configured an Extended ACL to prevent the HR department from accessing the Admin network.

The intended security policy was:

- Block traffic from HR (`192.168.30.0/24`) to Admin (`192.168.10.0/24`).
- Allow HR to communicate with Sales (`192.168.20.0/24`).
- Permit other required traffic.

The ACL configuration documented in the project was:

```bash
enable
configure terminal

ip access-list extended HR_ACL

deny ip 192.168.30.0 0.0.0.255 192.168.10.0 0.0.0.255

permit ip 192.168.30.0 0.0.0.255 192.168.20.0 0.0.0.255

permit ip any any

exit

interface GigabitEthernet0/2
ip access-group HR_ACL in

exit
end
```

### 6. ACL Testing and Verification

After implementing the ACL, the network security policy was checked using connectivity tests.

The expected results were:

| Test | Expected Result |
|---|---|
| Sales to Admin | Successful |
| HR to Admin | Blocked |
| HR to Sales | Successful |

The failed ping from HR to Admin demonstrated that the access restriction was working as intended.

## Results and Findings

The project successfully demonstrated the design and configuration of a small office network using Cisco Packet Tracer.

**Key Results:**

- Designed a star-based network connecting three departments.
- Configured separate IPv4 networks for Admin, Sales, and HR.
- Configured router interfaces to provide communication between departmental networks.
- Successfully tested connectivity between Sales and Admin before applying the ACL.
- Implemented an Extended ACL to restrict HR access to the Admin network.
- Demonstrated the use of access control to protect sensitive company information.
- Practised network troubleshooting involving IP addressing, cabling, and switch connections.

**Security Findings:**

The ACL configuration was designed to prevent unauthorized communication from the HR network to the Admin network while allowing the required HR-to-Sales communication.

**Challenges Encountered and Solutions:**

| Challenge | Solution |
|---|---|
| Incorrect IP address assignment | Checked and corrected IP addresses, subnet masks, and default gateways. |
| Devices failing to communicate | Checked network cables and switch connections. |
| Unrestricted access between departments | Implemented ACL rules to control network traffic. |

**Conclusion:**

This project improved my practical understanding of networking concepts, particularly IP addressing, subnetting, router configuration, network connectivity, ACL implementation, and troubleshooting.

It also demonstrated how network segmentation and access control can improve communication, network organization, and security within a small business environment.

## Author

**Bismark Mpere**

- **Field:** Networking and Cybersecurity
- **Location:** St. John's, Canada
- **Education:** College of the North Atlantic / Self-taught
- **Career Goal:** Become a Network Engineer and earn the CCNA certification.
- **GitHub:** [Add your GitHub profile URL](https://github.com/)
- **LinkedIn:** [Add your LinkedIn profile URL](https://www.linkedin.com/)
- **Email:** [Add your email address](mailto:your-email@example.com)

---

**Thank you for exploring my project!**

I am continuously developing my networking and cybersecurity skills through practical projects, hands-on learning, and home lab experiments.
