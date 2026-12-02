1. What is the difference between chmod and chown?
Answer:

chmod changes the permissions of a file or directory, determining who can read, write or execute it.

chown changes the ownership of a file or directory, determining which user and group own it.

Example:
chmod 755 script.sh


Changes permissions.
sudo chown networkadmin:networkadmin script.sh


Changes ownership.
2. What happens when you execute sudo systemctl restart ssh?
Break it down:
Component	Meaning
sudo	Execute with elevated privileges.
systemctl	Manage systemd services.
restart	Restart the specified service.
ssh	The SSH server service on Kali/Debian.

Answer:

The command stops and starts the SSH service again. This can apply configuration changes and restore a service that is malfunctioning.

Existing SSH connections may be interrupted, and if the configuration is invalid, the service might fail to start.
3. How would you investigate a Linux server running out of disk space?
This is a real-world troubleshooting scenario.

Follow this process:

Step 1: Check filesystem usage.
df -h


Step 2: Identify large directories.
sudo du -xhd1 / 2>/dev/null


Step 3: Investigate log directory size.
sudo du -sh /var/log


Step 4: Find large files.
sudo find /var -type f -size +100M -ls


Step 5: Check for deleted files still held open by processes.
sudo lsof +L1


Step 6: Clean up only after identifying the cause.

For example, review old logs, application cache and unused packages. Never blindly delete system files or active logs.
4. What is the difference between a process and a service?
Answer:

A process is an instance of a running program, while a service is a background function designed to provide functionality to the system or other applications.

For example:
- sshd is a process.
- SSH server is a service.
- systemctl status ssh checks the service's status.
- ps aux helps inspect its running process.
A service commonly runs through one or more processes, but not every process is a service.
5. Why should you avoid running every application as root?
Answer:

Root has extensive administrative privileges over the Linux system.

Running every application as root creates security risks because:
- Malware could gain unrestricted system access.
- Applications could accidentally modify or delete critical system files.
- A compromised application could affect the entire server.
- It violates the principle of least privilege.
Best practice: Run applications with dedicated, unprivileged accounts and grant administrative privileges only when necessary.