Secure Remote Access Architecture for ma*S
Custom SSH Service • Key‑Based Authentication • Restricted SFTP Environment
Project Status: In Development (Security Hardening Phase Pending)

Overview
This project documents a secure, minimal‑exposure remote access setup for macOS.
It provides:
	•	A dedicated SSH daemon running on a custom port
	•	Key‑only authentication (password login disabled)
	•	A restricted SFTP environment with controlled folder access
	•	A macOS‑native, TCC‑compatible method for exposing Desktop/Downloads safely
	•	A foundation for future intrusion detection and automated IP banning
All IPs, ports, and usernames in this documentation are fictional placeholders.

Architecture Summary
Terminal :

┌──────────────────────────────┐
│   Remote Client (SSH/SFTP)   │
│   - ED25519 keypair          │
│   - Custom port              │
└───────────────┬──────────────┘
                │
                ▼
┌────────────────────────────────────────┐
│        Internet / Router NAT           │
│  Port Forward: 48217 → macOS:48217     │
└───────────────────┬────────────────────┘
                    │
                    ▼
┌────────────────────────────────────────┐
│        macOS Host (Hardened)           │
│  - Custom SSH daemon (launchd)         │
│  - Key‑only authentication             │
│  - Dedicated SFTP root (~/sftp)        │
│  - Symlink access to Desktop/Downloads │
└────────────────────────────────────────┘

1. Custom SSH Daemon on a Non‑Standard Port
Instead of exposing the system’s built‑in SSH service, a separate SSH daemon is launched using a custom configuration and port, e.g.:
Terminal :

Port 48217
This instance is managed by a dedicated launchd service, isolating it from the system SSH and reducing the attack surface.

2.Router Port Forwarding
To allow external access:
	•	External port: 48217
	•	Internal port: 48217
	•	Target: Local IP of the macOS host
This exposes only the hardened SSH instance, not the entire system.

3.  Key‑Based Authentication (Recommended: ED25519)
Generate a keypair on the client:
Terminal :

ssh-keygen -t ed25519 -f ~/.ssh/remote-access-key
Deploy the public key to the server:
Terminal :

~/.ssh/authorized_keys
Set secure permissions:
Terminal :

chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
Connect using:
Terminal :

ssh -p 48217 -i ~/.ssh/remote-access-key user@example-public-ip
Password authentication is disabled for maximum security.

4.  SFTP Access Through the Custom SSH Service
SFTP is automatically available through the custom SSH daemon.
However, macOS protects certain directories (Desktop, Documents, Downloads) via TCC, preventing direct SFTP access.

5.  Creating a Restricted SFTP Root
To avoid exposing the entire filesystem, a dedicated SFTP directory is created:
Terminal :

mkdir ~/sftp
chmod 755 ~/sftp
This directory becomes the remote root, ensuring controlled access.

6. 🔗 Safe Access to Desktop & Downloads (macOS‑Compatible)
macOS TCC restrictions prevent direct SFTP access to Desktop/Downloads.
A safe, OS‑compliant workaround is to expose them via symlinks:
Terminal :

ln -s ~/Desktop ~/sftp/Desktop
ln -s ~/Downloads ~/sftp/Downloads
This approach:
	•	Does not bypass macOS security
	•	Does not require Full Disk Access
	•	Keeps the system protected
	•	Still provides remote access to essential folders

7. SFTP Client Configuration (Example: FileZilla)
Recommended settings:
	•	Protocol: SFTP
	•	Host: example public IP (e.g., 203.0.113.42)
	•	Port: 48217
	•	User: macOS account
	•	Authentication: Key file
	•	Key file: remote-access-key
	•	Default remote directory: Terminal :   /Users/username/sftp
	•	   
This prevents the client from attempting to enter protected directories.

8. 🔒 Security Roadmap (In Progress)
Upcoming enhancements:
	•	SSH hardening (MaxAuthTries, LoginGraceTime, etc.)
	•	Brute‑force detection
	•	Automated IP banning (PF firewall overload rules)
	•	Intrusion logging and analysis
	•	Optional monitoring dashboard
These features will be added in future revisions.

✔️ Summary
This project provides a clean, modern, and secure remote access architecture for macOS:
	•	Custom SSH daemon on a non‑standard port
	•	Key‑only authentication
	•	Restricted SFTP environment
	•	Safe access to Desktop/Downloads via symlinks
	•	Minimal attack surface
	•	Fully compatible with macOS security (TCC)
It is ideal for remote file management, development workflows, and secure personal infrastructure.

License: Fr2xe
