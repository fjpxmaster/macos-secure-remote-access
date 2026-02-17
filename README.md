Secure Remote SSH + SFTP Access on macOS

Project‑phase documentation — beginner‑friendly, and safe.
This project demonstrates how to expose a macOS machine securely over the internet using a custom SSH service, key‑based authentication, and a restricted SFTP environment.
The goal is to enable remote file access while keeping the system minimally exposed and fully protected.
All IP addresses, ports, usernames, and paths in this document are fictional placeholders.:)

1. Running a dedicated SSH service on a custom port
Instead of using the built‑in macOS SSH service, this setup launches a separate SSH daemon on a custom port, for example:
Terminal:

Port 48217
A custom sshd_config file is created, and a launchd service starts this isolated SSH instance.
This keeps the system’s default SSH untouched and exposes only the hardened instance to the internet.

2. Router port forwarding
To make the service reachable externally, configure your router:
	•	External port → 48217
	•	Internal port → 48217
	•	Target → local IP of the macOS machine
This allows remote clients to reach the custom SSH daemon.

3. Key‑based authentication (password login disabled)
Generate an ED25519 keypair on the client:
Terminal:

ssh-keygen -t ed25519 -f ~/.ssh/remote-access-key
Copy the public key to the server:
Terminal:

~/.ssh/authorized_keys
Set permissions:
Terminal:

chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
Connect using:
Terminal:

ssh -p 48217 -i ~/.ssh/remote-access-key user@example-public-ip
This eliminates password‑based attacks entirely.

4. SFTP access using the same SSH key
SFTP works automatically through the custom SSH service.
However, macOS protects certain folders (Desktop, Documents, Downloads) with TCC security, so SFTP cannot access them directly.

5. Creating a dedicated SFTP directory (safe and minimal)
To avoid exposing the entire filesystem, create a dedicated folder:
Terminal:

mkdir ~/sftp
chmod 755 ~/sftp
This becomes the SFTP “root”, ensuring the remote client only sees what you explicitly allow.

6. Accessing Desktop and Downloads via symlinks
Because TCC blocks direct access, symbolic links provide a safe workaround:
Terminal:

ln -s ~/Desktop ~/sftp/Desktop
ln -s ~/Downloads ~/sftp/Downloads
This method:
	•	does not bypass macOS security
	•	does not require Full Disk Access
	•	keeps the system protected
	•	still allows remote access to the two most useful folders

7. SFTP client configuration (example: FileZilla)
Recommended settings:
	•	Protocol: SFTP
	•	Host: example public IP (e.g., 203.0.113.42)
	•	Port: 48217
	•	User: macOS account
	•	Authentication: Key file
	•	Key file: the private key generated earlier
	•	Default remote directory: Terminal:   /Users/username/sftp
	•	   
This prevents the client from attempting to enter protected directories.

8. Security enhancements (in progress)
This project is still in development.
Upcoming features include:
	•	SSH hardening
	•	brute‑force detection
	•	automatic IP banning
	•	firewall rate‑limiting
	•	intrusion logging and analysis
These will be added in future revisions.

Summary
This setup provides:
	•	secure remote SSH access
	•	key‑based authentication
	•	isolated SSH daemon
	•	restricted SFTP environment
	•	safe access to Desktop and Downloads
	•	no Full Disk Access required
	•	minimal attack surface
It is a clean, modern, macOS‑friendly approach to remote access.
