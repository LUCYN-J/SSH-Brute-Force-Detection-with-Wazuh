# SSH-Brute-Force-Detection-with-Wazuh
This project demonstrates how SSH brute force attacks can be detected and mitigated using Wazuh, an open-source SIEM and XDR platform commonly used in SOC environments.  The focus of this project is detection logic, log analysis, and incident response, rather than UI dashboards.
Objectives

Monitor SSH authentication logs

Detect repeated failed login attempts

Generate security alerts for brute force behavior

Apply mitigation concepts such as active response (IP blocking)

Document the detection process clearly for learning and reuse

🛠️ Tools & Technologies

Wazuh (SIEM/XDR)

Linux (Ubuntu)

SSH (OpenSSH)

Docker & Docker Compose

Log analysis & rule-based detection

🧠 Attack Scenario: SSH Brute Force

An attacker attempts to gain unauthorized access by repeatedly trying different usernames/passwords over SSH.

Indicators of Attack:

Multiple failed SSH login attempts

Same source IP

Short time interval between attempts
Log Evidence (Sample)

Below is an example of SSH authentication logs indicating brute force behavior:
Feb 02 10:41:12 ubuntu sshd[1023]: Failed password for invalid user admin from 192.168.1.50 port 42412 ssh2
Feb 02 10:41:15 ubuntu sshd[1023]: Failed password for invalid user admin from 192.168.1.50 port 42412 ssh2
Feb 02 10:41:18 ubuntu sshd[1023]: Failed password for invalid user admin from 192.168.1.50 port 42412 ssh2
Detection Logic

Wazuh analyzes SSH logs and triggers alerts when:

Multiple authentication failures occur

The attempts originate from the same IP

The threshold is exceeded within a defined time window

This behavior aligns with common brute force attack patterns seen in SOC operations.

🛑 Response Strategy

Possible response actions include:

Alerting the SOC analyst

Blocking the source IP using active response

Escalating the incident for further investigation

📈 Learning Outcomes

Understanding attacker behavior at the log level

Building detection logic based on real-world patterns

Thinking like a SOC analyst rather than relying on dashboards

Troubleshooting real deployment challenges

🧩 Project Status

This project prioritizes detection and analysis.
Dashboard visualization can be added in a future phase.

🔄 Future Improvements

Enable automated active response

Add Wazuh dashboard visualizations

Expand detection to other services (FTP, web login brute force)

Include MITRE ATT&CK mapping

🤝 Contributions & Feedback

Feedback, improvements, and collaboration are welcome.
This project is part of continuous learning and mentoring in cybersecurity.
