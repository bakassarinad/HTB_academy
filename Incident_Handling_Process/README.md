# Incident Handling

Event: event occured in a system or network. 
Observable occurence in IT infrastructure. 
For example:
1. Typing on a keyboard 
2. Receiving an email
An incident is an event with a negative consequence. It shows, for example:
1. System crash
2. Unauthorized access
 
 # Cyber Kill Chain

Question: In which stage of the cyber kill chain is malware developed?

Answer: Weaponize

# Incident Handling Process Overview

 True or False: Incident handling contains two main activities. These are investigating and reporting.

 Answer: False (It's Preparation and Detection & Analysis)

 # Preparation Stage (Part 1)

 Questions:

1. What should we have prepared and always ready to 'grab and go'?

Answer: jump bag

2. True or False: Using baselines, we can discover deviations from the golden image, which aids us in discovering suspicious or unwanted changes to the configuration.

Answer: True

# Preparation Stage (Part 2)

DMARC is an email protection against phishing. It rejects emails that pretend to be originated from inside the organization. 

Network Segmentation providing a breach to be spread across the entire organization. 

Consider of IDS/IPS systems. 

802.1x can be utilized to reduce the risk of BYOD or Conditional Access policies that will allow access to organizations. 

Privilege Identity Management / MFA / Passwords

Mix up words with different language knowledge to provide additional protection. 

Vulnerability Scanning

User Awareness Training

Question:

What can be used to block phishing emails pretending to originate from our mail server?

Answer: DMARC

True or False: "Summer2021!" is a complex password.

Answer: True

# Detection & Analysis Stage (Part 1)

What to include in investigation:
1. Date/Time the incident occured. Who reported it?
2. How was an incident detected?
3. What type was the incident?
4. Assemble the affected systems
5. What action have been taken. Is it ongoing or been stopped?

Question: 

1. True or False: Can a third party vendor be a source of detecting a compromise?

Answer: True

2. Assign the Mimikatz alert (shown in the section) to yourself in TheHive, and go through the description and summary. Provide the username of the person who executed the Mimikatz tool. The answer format is "domain\user_name."

Answer: insight/svc_deployer

# Detection & Analysis Stage (Part 2)

Question:   During an investigation, we discovered a malicious file with an MD5 hash value of 'b40f6b2c167239519fcfb2028ab2524a'. How do we usually call such a hash value in investigations? Answer format: Abbreviation

Answer: IOC

Question: In TheHive, check the alert with rule=92153 related to the VaultCli.dll module. What is the MD5 hash value mentioned in the alert?

Answer: FCDE97D37B7C0CADB3BC71267BEB5405

Question: True/False: As an analyst, you detected lateral movement attempts to systems owned by another department (e.g., finance). As it belongs to another department, you will not perform escalation internally.


# Containment, Eradication, & Recovery Stage

Short-term containment is shut down a system. 
Long-term containment - changing the passwords, firewall rules, IDS/IPS, patches. 

Eradication: eliminating the root cause. 

Recovery: bring system to normal operation. Monitoring after an incident. 

Question: True or False: Patching a system is considered a short term containment.

Answer: False

Question: During recovery, IOCs are still observed intermittently. Should recovery proceed, or should the case be escalated back to the investigation phase? Answer format: Recovery/Investigation

Answer: Investigation

# Post-Incident Activivty Stage

Question:
True or False: We should train junior team members as part of these post-incident activities.

Answer: True

# Analysis of Insight Nexus Breach

1. Question: Download the Wazuh exported logs file (i.e., wazuh_export.zip), and identify all events that indicate potential credential compromise. Check the event ID 4688 and verify the full path of the parent process name that executed a credential dumping tool. Answer format is C:\\Pr........

Answer: C:\\Program Files\\Mozilla Firefox\\firefox.exe

2. Question: Identify events that show persistence mechanisms. Type the value of imagePath for a persistence mechanism that took place on the host DB01.

Answer: C:\\Windows\\PSEXESVC.exe

3. Question: Identify exfiltration activity — file(s) uploaded or outbound traffic. What is the external IP address to which the file diagnostics_data.zip was uploaded?

Answer: 93.184.216.34

4. Question: Which user tried to connect to the file share \\fs01\projects?

Answer: svc_admin

# Skills Assessment

1. Question: Open the alert "[InsightNexus] Admin Login via ManageEngine Web Console." Find the foreign IP address starting with "203" in the comments. Check VirusTotal for the information related to this IP address, and add the details as a comment in this alert. In VirusTotal, what is the name of the file starting with "Mango" in the Files Referring section?

Answer: MangoJava.exe

2. Question: In VirusTotal, go to the details of the IP address starting with "198." What is the name of the city shown in the Whois Lookup?

Answer: Los Angeles

3. Question: If malware downloads files from a C2 (Command and Control) server into the victim network, under what MITRE technique ID does this tool transfer technique fall? Type it as your answer. The format is T1***.

Answer: T1105

4. Question: Open TheHive and check the rule ID 92153 related to the VaultCli.dll module. What is the MITRE technique ID for this activity? The format is T1***.

Answer: T1555

5. Question: Download the "logs-wazuh.zip" file from resources, and identify the suspicious PowerShell command in the logs. Type the suspicious IP address after decoding the command.

Answer: 198.51.100.24

6. Question: In the same file (i.e., logs-wazuh.zip), identify the user who executed the suspicious PowerShell command. The format is domain\user.

Answer: CORP\svc-update