# Windows Firewall Configuration and Traffic Filtering

### 1. Project Overview
This project demonstrates the configuration and management of Windows Defender Firewall. The objective was to understand how firewalls filter network traffic and how inbound firewall rules can be created to block unwanted connections.

### 2. Objective
- Understand basic firewall concepts.
- Inspect existing firewall configurations.
- Create an inbound rule to block TCP port 23.
- Verify the firewall configuration.
- Understand network traffic filtering.
- Remove temporary rules after testing.

### 3. Tools Used
- Windows Defender Firewall
- Windows PowerShell
- TCP/IP Networking
- GitHub

### 4. Practical Implementation

**Step 1: Firewall Status Check**

Used PowerShell to check whether Windows Firewall was enabled for Domain, Private and Public profiles.

**Step 2: Existing Rules Inspection**

Listed enabled firewall rules and examined their direction, action and network profiles.

**Step 3: Firewall Rule Creation**

Created an inbound firewall rule to block TCP port 23, commonly associated with Telnet.

**Step 4: Rule Verification**

Verified the firewall rule and checked its port configuration using PowerShell.

**Step 5: Connectivity Testing**

The firewall rule was designed to prevent incoming connections to TCP port 23. Remote connectivity testing can be performed using a second computer on the same network.

**Step 6: Cleanup**

Removed temporary firewall rules and stopped the temporary test service to restore the test configuration.

### 5. Key Concepts Learned
- Firewall configuration
- Inbound and outbound traffic
- TCP ports
- Network traffic filtering
- Windows Defender Firewall
- Firewall rule management
- Telnet security risks

### 6. Screenshots
The screenshots folder contains evidence of the firewall status, existing rules, blocking rule configuration, rule verification and cleanup.

### 7. Conclusion
Through this practical exercise, I learned how to inspect and configure Windows Defender Firewall using PowerShell. I understood how inbound firewall rules control network connections and how blocking unnecessary ports helps improve system security.


Cybersecurity Internship – Task 4
