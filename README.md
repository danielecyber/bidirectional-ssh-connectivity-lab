# Bidirectional SSH Connectivity Lab

## Understanding Linux SSH Client/Server Role Reversal in a Safe Homelab

---

## 1. Overview

This report documents a bidirectional SSH connectivity lab between two Linux systems in a controlled homelab environment.

The goal of this lab was to understand a key operational concept:

> A Linux machine is not permanently a “client” or a “server”.
> Its role depends on the direction of the SSH connection.

The lab covers:

* SSH client/server role reversal;
* the difference between `openssh-client` and `openssh-server`;
* verifying that `sshd` is active;
* checking whether TCP port 22 is listening;
* testing network reachability with `ping`;
* checking firewall rules with UFW;
* understanding SSH host fingerprint verification;
* using safe placeholders in public documentation.

---

## 2. Security and Privacy Note

This report intentionally avoids exposing sensitive information.

No real values are included for:

* private IP addresses;
* public IP addresses;
* usernames;
* hostnames;
* SSH public keys;
* SSH private keys;
* SSH fingerprints;
* screenshots;
* tokens;
* personal account details.

The following placeholders are used throughout the report:

```text
<LINUX_MACHINE_A>
<LINUX_MACHINE_B>
<TARGET_IP>
<REMOTE_USER>
<PRIVATE_KEY>
<PUBLIC_KEY>
<LAB_HOST>
<LINUX_SERVER>
```

Public technical documentation should show the method, not private environment details.

---

## 3. Lab Scenario

The lab simulates two Linux systems:

| Placeholder         | Description                     |
| ------------------- | ------------------------------- |
| `<LINUX_MACHINE_A>` | First Linux machine in the lab  |
| `<LINUX_MACHINE_B>` | Second Linux machine in the lab |
| `<TARGET_IP>`       | Anonymized target IP address    |
| `<REMOTE_USER>`     | Anonymized remote Linux user    |
| Protocol            | SSH                             |
| Port                | TCP/22                          |
| Environment         | Homelab / virtualized network   |

The lab was performed in two directions:

```text
Direction 1: <LINUX_MACHINE_A> → <LINUX_MACHINE_B>
Direction 2: <LINUX_MACHINE_B> → <LINUX_MACHINE_A>
```

This was done to verify that SSH roles change depending on the connection direction.

---

## 4. Core Concept: SSH Role Reversal

SSH follows a client/server model.

### Direction 1

```text
<LINUX_MACHINE_A> → <LINUX_MACHINE_B>
```

In this direction:

```text
<LINUX_MACHINE_A> = SSH client
<LINUX_MACHINE_B> = SSH server
```

The SSH command structure is:

```bash
ssh <REMOTE_USER>@<TARGET_IP>
```

Here, `<TARGET_IP>` represents the IP address of `<LINUX_MACHINE_B>`.

---

### Direction 2

```text
<LINUX_MACHINE_B> → <LINUX_MACHINE_A>
```

In this direction:

```text
<LINUX_MACHINE_B> = SSH client
<LINUX_MACHINE_A> = SSH server
```

The SSH command structure is still:

```bash
ssh <REMOTE_USER>@<TARGET_IP>
```

But now `<TARGET_IP>` represents the IP address of `<LINUX_MACHINE_A>`.

The important lesson is:

> SSH direction determines the role.
> The machine starting the connection is the client.
> The machine receiving the connection must run the SSH server.

---

## 5. SSH Client vs SSH Server

A Linux machine can have an SSH client, an SSH server, or both.

### SSH client package

```text
openssh-client
```

This allows a machine to connect to other SSH servers.

Example:

```bash
ssh <REMOTE_USER>@<TARGET_IP>
```

### SSH server package

```text
openssh-server
```

This allows other machines to connect to the system through SSH.

The server-side daemon is:

```text
sshd
```

The SSH daemon usually listens on:

```text
TCP port 22
```

---

## 6. Installing the SSH Server

If a Linux machine needs to receive SSH connections, the SSH server must be installed.

On Debian/Ubuntu-based systems:

```bash
sudo apt update
sudo apt install openssh-server
```

To enable and start the SSH server immediately:

```bash
sudo systemctl enable --now ssh
```

This makes the machine capable of accepting incoming SSH connections.

---

## 7. Verifying SSH Server Status

To verify whether the SSH server is active:

```bash
systemctl status ssh
```

Expected state:

```text
active (running)
```

This confirms that the SSH service is running.

---

## 8. Verifying Port 22 Listening State

To check whether the SSH daemon is listening on TCP port 22:

```bash
ss -tulpn | grep :22
```

Example output:

```text
tcp   LISTEN   0   4096   0.0.0.0:22   0.0.0.0:*
tcp   LISTEN   0   4096   [::]:22      [::]:*
```

Interpretation:

```text
0.0.0.0:22 = listening on IPv4 interfaces
[::]:22    = listening on IPv6 interfaces
```

If port 22 is listening, the machine is ready to receive SSH connections, assuming firewall rules allow it.

---

## 9. Identifying Local IP Addresses

To display the IP addresses assigned to a Linux machine:

```bash
hostname -I
```

Example output:

```text
10.0.0.25 192.168.122.1 192.168.56.1
```

These are example addresses only.

A Linux homelab may show multiple IP addresses because of:

* physical network interfaces;
* Wi-Fi interfaces;
* Ethernet interfaces;
* virtual bridges;
* libvirt NAT networks;
* host-only networks;
* Docker networks;
* VPN interfaces.

Example interpretation:

```text
10.0.0.25       = example LAN address
192.168.122.1   = example libvirt bridge/NAT interface
192.168.56.1    = example virtual or host-only adapter
```

Addresses ending in `.1` often represent gateways or bridge interfaces.

They are not always the correct SSH target.

For public documentation, the selected target address should be written as:

```text
<TARGET_IP>
```

---

## 10. Testing Network Reachability

Before troubleshooting SSH itself, basic network connectivity should be tested.

```bash
ping <TARGET_IP>
```

If the ping succeeds, the systems can reach each other at the network level.

Example successful output:

```text
64 bytes from <TARGET_IP>: icmp_seq=1 ttl=64 time=0.5 ms
```

If ping fails, possible causes include:

* mistyped IP address;
* target machine offline;
* wrong network;
* virtual network isolation;
* firewall blocking ICMP;
* routing issue.

Important operational rule:

> If SSH fails, verify the IP address and basic connectivity before changing SSH configuration.

---

## 11. Common Error: Mistyped IP Address

A realistic troubleshooting mistake is mistyping an IP address.

Example mistake:

```bash
ssh <REMOTE_USER>@198.168.122.95
```

Correct example:

```bash
ssh <REMOTE_USER>@192.168.122.95
```

This type of error can cause unnecessary troubleshooting.

Basic checklist:

```text
1. Verify the target IP address.
2. Check that the target machine is powered on.
3. Test ping.
4. Check that SSH is running.
5. Check that port 22 is listening.
6. Check firewall rules.
7. Retry the SSH connection.
```

---

## 12. Firewall Verification with UFW

If the SSH server is active but the connection fails, firewall rules should be checked.

To check UFW status:

```bash
sudo ufw status
```

To allow SSH traffic:

```bash
sudo ufw allow ssh
```

or:

```bash
sudo ufw allow 22/tcp
```

Example result:

```text
Rule added
Rule added (v6)
```

This allows inbound SSH traffic on TCP port 22.

---

## 13. First SSH Connection and Host Fingerprint

During the first SSH connection to a new server, SSH may display a message similar to:

```text
The authenticity of host '<TARGET_IP>' can't be established.
ED25519 key fingerprint is SHA256:<EXAMPLE_FINGERPRINT>.
Are you sure you want to continue connecting (yes/no/[fingerprint])?
```

This is not asking for the user password.

It is asking whether the client trusts the identity of the SSH server.

If the fingerprint is trusted, type:

```text
yes
```

After confirmation, the server identity is stored in:

```bash
~/.ssh/known_hosts
```

---

## 14. User SSH Keys vs Server Host Keys

A key lesson from this lab is the difference between user SSH keys and server host keys.

| Element           | Purpose                                              |
| ----------------- | ---------------------------------------------------- |
| `<PRIVATE_KEY>`   | Private user key. Stays on the client. Never shared. |
| `<PUBLIC_KEY>`    | Public user key. Can be copied to the server.        |
| SSH host key      | Identifies the SSH server.                           |
| `known_hosts`     | Stores trusted server identities.                    |
| `authorized_keys` | Stores public keys allowed to log in.                |

Important distinction:

```text
User SSH key = identifies the user
SSH host key = identifies the server
```

These are different concepts and should not be confused.

---

## 15. Testing SSH Access

Generic SSH syntax:

```bash
ssh <REMOTE_USER>@<TARGET_IP>
```

Direction 1 example:

```bash
ssh <REMOTE_USER>@<TARGET_IP>
```

Where `<TARGET_IP>` represents `<LINUX_MACHINE_B>`.

Direction 2 example:

```bash
ssh <REMOTE_USER>@<TARGET_IP>
```

Where `<TARGET_IP>` represents `<LINUX_MACHINE_A>`.

The syntax is the same, but the target changes.

---

## 16. Optional SSH Key-Based Authentication

For stronger authentication, SSH keys can be used.

Generic key generation command:

```bash
ssh-keygen -t ed25519 -C "lab-key"
```

Copy the public key to the target server:

```bash
ssh-copy-id <REMOTE_USER>@<TARGET_IP>
```

Test public key authentication:

```bash
ssh -o PreferredAuthentications=publickey <REMOTE_USER>@<TARGET_IP>
```

If login succeeds without asking for the remote account password, SSH key-based authentication works.

---

## 17. SSH File Permissions

SSH is strict about file permissions.

Recommended generic permissions:

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/<PRIVATE_KEY>
chmod 644 ~/.ssh/<PUBLIC_KEY>
chmod 644 ~/.ssh/known_hosts
chmod 755 ~
```

Expected model:

```text
/home/<LOCAL_USER>              755
/home/<LOCAL_USER>/.ssh         700
<PRIVATE_KEY>                   600
<PUBLIC_KEY>                    644
known_hosts                     644
```

The private key must never be exposed in screenshots, public repositories, chats, or documentation.

---

## 18. Stopping SSH Server After the Lab

On a personal workstation, it may not be necessary to keep the SSH server running permanently.

To stop SSH:

```bash
sudo systemctl stop ssh
```

To prevent SSH from starting automatically at boot:

```bash
sudo systemctl disable ssh
```

To verify the status:

```bash
systemctl status ssh
```

If a firewall rule was added only for the lab, it can be removed:

```bash
sudo ufw delete allow ssh
```

This reduces unnecessary exposure after the exercise.

---

## 19. Commands Summary

### Identify IP addresses

```bash
hostname -I
```

### Test reachability

```bash
ping <TARGET_IP>
```

### Connect through SSH

```bash
ssh <REMOTE_USER>@<TARGET_IP>
```

### Install SSH server

```bash
sudo apt update
sudo apt install openssh-server
```

### Enable and start SSH server

```bash
sudo systemctl enable --now ssh
```

### Check SSH service

```bash
systemctl status ssh
```

### Check listening port

```bash
ss -tulpn | grep :22
```

### Check firewall

```bash
sudo ufw status
```

### Allow SSH through firewall

```bash
sudo ufw allow ssh
```

### Stop SSH server after lab

```bash
sudo systemctl stop ssh
sudo systemctl disable ssh
```

### Remove temporary firewall rule

```bash
sudo ufw delete allow ssh
```

---

## 20. Common Mistakes Avoided

This lab helps avoid several common mistakes:

* assuming SSH works both ways automatically;
* forgetting that the receiving machine needs `openssh-server`;
* confusing SSH client and SSH server roles;
* confusing `ssh_config` and `sshd_config`;
* mistyping the target IP address;
* confusing user SSH keys with server host keys;
* ignoring the SSH fingerprint prompt;
* leaving SSH server enabled after a temporary lab;
* exposing real IP addresses, usernames, hostnames, keys, or fingerprints in public documentation.

---

## 21. Security Notes

This report follows safe documentation practices.

It does not include:

* real private IP addresses;
* real public IP addresses;
* real usernames;
* real hostnames;
* real SSH fingerprints;
* SSH public key contents;
* SSH private key contents;
* screenshots containing sensitive data.

Safe placeholders used:

```text
<LINUX_MACHINE_A>
<LINUX_MACHINE_B>
<TARGET_IP>
<REMOTE_USER>
<PRIVATE_KEY>
<PUBLIC_KEY>
<LAB_HOST>
<LINUX_SERVER>
<LOCAL_USER>
```

---

## 22. Lessons Learned

This lab reinforced several important Linux and cybersecurity fundamentals:

* SSH uses a client/server model.
* A machine can be client or server depending on the connection direction.
* The receiving machine must run `sshd`.
* The SSH server usually listens on TCP port 22.
* `openssh-client` and `openssh-server` serve different roles.
* Firewalls can block SSH even when the service is running.
* First-time SSH connections require host fingerprint verification.
* User SSH keys and server host keys are different.
* Public documentation must be sanitized before publication.

---

## 23. Final Outcome

The bidirectional SSH lab was successful.

The exercise verified:

```text
<LINUX_MACHINE_A> → <LINUX_MACHINE_B> via SSH
<LINUX_MACHINE_B> → <LINUX_MACHINE_A> via SSH
```

The lab demonstrated:

* SSH role reversal;
* SSH server installation and activation;
* port 22 listening verification;
* firewall rule configuration;
* SSH fingerprint trust workflow;
* safe post-lab SSH server shutdown;
* secure technical documentation practices.

---

## 24. Conclusion

This lab demonstrates a practical SSH troubleshooting workflow in a Linux homelab.

The key lesson is:

> SSH connectivity depends on direction.
> The machine receiving the connection must run an SSH server.

Final operational model:

```text
Identify target IP
→ Test ping
→ Verify SSH server
→ Check port 22
→ Check firewall
→ Connect through SSH
→ Verify host fingerprint
→ Authenticate
```

This is a foundational skill for:

* Linux administration;
* IT support;
* cybersecurity fundamentals;
* remote troubleshooting;
* homelab practice;
* secure system documentation.
