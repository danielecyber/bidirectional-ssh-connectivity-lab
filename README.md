# Bidirectional SSH Connectivity Lab  
## Understanding Linux Client/Server Role Reversal with Secure Remote Access

---

## 1. Overview

This lab documents a bidirectional SSH connectivity exercise between two Linux systems in a controlled homelab environment.

The objective was to understand how SSH roles change depending on the direction of the connection:

```text
Machine A → Machine B
Machine A = SSH client
Machine B = SSH server

Machine B → Machine A
Machine B = SSH client
Machine A = SSH server
```

This lab focused on:

- SSH client/server role reversal;
- installing and enabling the SSH server service;
- verifying port 22 listening state;
- checking firewall rules;
- testing connectivity with `ping`;
- understanding SSH host fingerprint verification;
- avoiding exposure of sensitive information in public documentation.

> Security note: all IP addresses, usernames, hostnames, fingerprints and keys in this report are anonymized or shown as examples only.

---

## 2. Lab Scenario

The lab simulates two Linux machines:

| Role | Description |
|---|---|
| Linux Machine A | Main workstation |
| Linux Machine B | Secondary Linux system / VM |
| Protocol | SSH |
| Port | TCP/22 |
| Environment | Homelab / virtualized network |
| Data exposure | No real IPs, hostnames, usernames or keys |

The exercise was performed in two directions:

```text
Direction 1: Machine A → Machine B
Direction 2: Machine B → Machine A
```

The key lesson:

> A machine is not permanently a “client” or a “server”.  
> Its role depends on the direction of the connection.

---

## 3. SSH Role Model

SSH uses a client/server model.

### SSH client

The SSH client is the machine that starts the connection.

Example:

```bash
ssh <remote_user>@<target_ip>
```

### SSH server

The SSH server is the machine that receives the connection.

The server-side process is:

```text
sshd
```

The SSH daemon listens for incoming connections, usually on:

```text
TCP port 22
```

---

## 4. Direction 1 — Machine A Connects to Machine B

In the first test, Machine A acted as the SSH client.

```text
Machine A → Machine B
```

The command structure was:

```bash
ssh <remote_user>@<MACHINE_B_IP>
```

In this direction:

```text
Machine A = SSH client
Machine B = SSH server
```

The SSH server had to be active on Machine B.

---

## 5. Direction 2 — Machine B Connects to Machine A

In the second test, the direction was reversed:

```text
Machine B → Machine A
```

The command structure became:

```bash
ssh <remote_user>@<MACHINE_A_IP>
```

In this direction:

```text
Machine B = SSH client
Machine A = SSH server
```

This means Machine A also needed to have an active SSH server.

This was the main learning point of the lab.

---

## 6. Installing the SSH Server

If a Linux machine only needs to connect to other systems, it only needs the SSH client.

If it must receive SSH connections, it needs the SSH server.

### SSH client

```text
openssh-client
```

Allows the machine to connect to remote SSH servers.

### SSH server

```text
openssh-server
```

Allows other machines to connect to this system through SSH.

On Debian/Ubuntu-based systems, the SSH server can be installed with:

```bash
sudo apt update
sudo apt install openssh-server
```

Then enabled and started with:

```bash
sudo systemctl enable --now ssh
```

---

## 7. Verifying SSH Service Status

To check whether the SSH server is running:

```bash
systemctl status ssh
```

Expected indication:

```text
active (running)
```

To check whether the SSH daemon is listening on port 22:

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

This confirms that the machine is ready to receive SSH connections.

---

## 8. Checking Local IP Addresses

To identify the local IP addresses of a Linux machine:

```bash
hostname -I
```

Example output:

```text
10.0.0.25 192.168.122.1 192.168.56.1
```

These are example addresses only.

A Linux homelab may show multiple IP addresses because of:

- physical network interfaces;
- Wi-Fi interfaces;
- Ethernet interfaces;
- virtual bridges;
- libvirt NAT networks;
- host-only networks;
- Docker networks;
- VPN interfaces.

Example interpretation:

```text
10.0.0.25       = possible real LAN address
192.168.122.1   = possible libvirt bridge/NAT interface
192.168.56.1    = possible host-only or virtual bridge
```

Addresses ending in `.1` often represent gateways or virtual bridge interfaces.

They are not always the correct SSH target.

For public documentation, use placeholders:

```text
<MACHINE_A_IP>
<MACHINE_B_IP>
```

---

## 9. Testing Network Reachability

Before troubleshooting SSH itself, basic network reachability should be tested.

From one machine to the other:

```bash
ping <TARGET_IP>
```

Successful output usually shows:

```text
64 bytes from <TARGET_IP>: icmp_seq=1 ttl=64 time=0.5 ms
```

If ping works, basic network connectivity exists.

If ping fails, possible causes include:

- wrong IP address;
- target machine offline;
- network isolation;
- firewall blocking ICMP;
- wrong virtual network;
- routing issue.

Important lesson:

> If SSH fails, first verify the IP address and basic network reachability before changing SSH configuration.

---

## 10. Common Error: Mistyped IP Address

A simple but realistic error is typing the wrong IP address.

Example mistake:

```bash
ssh <remote_user>@198.168.122.95
```

Correct example:

```bash
ssh <remote_user>@192.168.122.95
```

This kind of typo can cause unnecessary troubleshooting.

Operational checklist:

```text
1. Verify the IP address.
2. Check that the target machine is powered on.
3. Test ping.
4. Check whether SSH is listening on port 22.
5. Check firewall rules.
6. Try SSH again.
```

---

## 11. Firewall Check

If the SSH server is running but the connection still fails, firewall rules should be checked.

On systems using UFW:

```bash
sudo ufw status
```

If UFW is active, allow SSH:

```bash
sudo ufw allow ssh
```

or:

```bash
sudo ufw allow 22/tcp
```

Example output:

```text
Rule added
Rule added (v6)
```

This allows inbound SSH connections on TCP port 22.

---

## 12. SSH Host Fingerprint Verification

During the first SSH connection to a new server, SSH may display a message like:

```text
The authenticity of host '<TARGET_IP>' can't be established.
ED25519 key fingerprint is SHA256:<example_fingerprint>.
Are you sure you want to continue connecting (yes/no/[fingerprint])?
```

This is not asking for the user password.

It is asking whether the client trusts the identity of the SSH server.

If the fingerprint is trusted, type:

```text
yes
```

After that, the server identity is saved in:

```bash
~/.ssh/known_hosts
```

Important distinction:

```text
User SSH key        = identifies the user
SSH host key        = identifies the server
known_hosts         = stores trusted server identities
authorized_keys     = stores public keys allowed to log in
```

---

## 13. SSH Key Concepts

SSH keys are different from SSH host fingerprints.

### User key pair

```text
<private_key> = stays on the client
<public_key>  = can be copied to the server
```

The private key must never be shared.

### Server host key

The server has its own host keys stored under:

```bash
/etc/ssh/
```

Example generic file:

```text
ssh_host_ed25519_key.pub
```

The host key fingerprint allows clients to verify that they are connecting to the expected server.

---

## 14. Testing SSH Access

Generic SSH connection command:

```bash
ssh <remote_user>@<TARGET_IP>
```

Direction 1:

```bash
ssh <user_on_machine_b>@<MACHINE_B_IP>
```

Direction 2:

```bash
ssh <user_on_machine_a>@<MACHINE_A_IP>
```

If the server fingerprint is shown for the first time, verify it and type:

```text
yes
```

Then authenticate using the configured method:

- password;
- SSH key;
- temporary support account;
- temporary support credential.

---

## 15. Optional SSH Key-Based Login

If using key-based authentication, create or use an existing key pair on the client machine.

Generic key generation command:

```bash
ssh-keygen -t ed25519 -C "lab-key"
```

Copy the public key to the target server:

```bash
ssh-copy-id <remote_user>@<TARGET_IP>
```

Test public key authentication:

```bash
ssh -o PreferredAuthentications=publickey <remote_user>@<TARGET_IP>
```

If login succeeds without asking for the remote account password, key-based authentication works.

---

## 16. SSH File Permissions

SSH is strict about permissions.

Recommended generic permissions:

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/<private_key>
chmod 644 ~/.ssh/<public_key>
chmod 644 ~/.ssh/known_hosts
chmod 755 ~
```

Expected model:

```text
/home/user              755
/home/user/.ssh         700
<private_key>           600
<public_key>            644
known_hosts             644
```

The private key should never be exposed in screenshots, GitHub repositories, chats or documentation.

---

## 17. Stopping SSH Server After the Lab

On a personal workstation, it may not be necessary to keep the SSH server running permanently.

To stop the SSH service:

```bash
sudo systemctl stop ssh
```

To prevent SSH from starting automatically at boot:

```bash
sudo systemctl disable ssh
```

To verify status:

```bash
systemctl status ssh
```

If a firewall rule was added only for the lab, it can be removed:

```bash
sudo ufw delete allow ssh
```

This reduces unnecessary exposure after the exercise.

---

## 18. Commands Summary

```bash
hostname -I
ping <TARGET_IP>
ssh <remote_user>@<TARGET_IP>
sudo apt update
sudo apt install openssh-server
sudo systemctl enable --now ssh
systemctl status ssh
ss -tulpn | grep :22
sudo ufw status
sudo ufw allow ssh
sudo systemctl stop ssh
sudo systemctl disable ssh
```

---

## 19. Common Mistakes Observed

This lab helps prevent several common mistakes:

- assuming SSH works both ways automatically;
- forgetting that the receiving machine needs `openssh-server`;
- confusing SSH client and SSH server roles;
- typing the wrong IP address;
- confusing user SSH keys with server host keys;
- ignoring the SSH fingerprint prompt;
- leaving SSH server enabled after a temporary lab;
- exposing real IP addresses, usernames or keys in documentation.

---

## 20. Security Notes

This report intentionally avoids exposing:

- real private IP addresses;
- real public IP addresses;
- real usernames;
- hostnames;
- SSH fingerprints;
- SSH public keys;
- SSH private keys;
- screenshots containing sensitive data.

Use placeholders such as:

```text
<MACHINE_A_IP>
<MACHINE_B_IP>
<TARGET_IP>
<remote_user>
<private_key>
<public_key>
<LAB_HOST>
<LINUX_SERVER>
```

Public documentation should show the method, not private environment details.

---

## 21. Lessons Learned

This lab reinforced several important Linux and cybersecurity concepts:

- SSH uses a client/server model.
- A machine can be client or server depending on the connection direction.
- The SSH server process is `sshd`.
- Port 22 must be listening on the receiving machine.
- Firewalls can block SSH even when the service is running.
- First-time SSH connections require host fingerprint verification.
- User keys and host keys are different.
- Public documentation must be sanitized.

---

## 22. Final Outcome

The bidirectional SSH lab was successful.

The exercise verified:

```text
Machine A → Machine B via SSH
Machine B → Machine A via SSH
```

The lab demonstrated:

- SSH role reversal;
- SSH server activation;
- port 22 listening verification;
- firewall rule configuration;
- fingerprint trust workflow;
- safe post-lab shutdown of SSH server;
- secure documentation practices.

---

## 23. Conclusion

This lab demonstrates a practical SSH troubleshooting workflow in a Linux homelab.

The most important lesson is:

> SSH connectivity depends on direction.  
> The machine receiving the connection must run an SSH server.

The final operational model is:

```text
Identify IP → Test ping → Verify sshd → Check port 22 → Check firewall → Connect → Verify fingerprint → Authenticate
```

This is a foundational skill for:

- Linux administration;
- IT support;
- cybersecurity fundamentals;
- remote troubleshooting;
- homelab practice;
- secure system documentation.
