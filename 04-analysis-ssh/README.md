# Lab Write-up: Analysis of SSHv2 Handshake, Key Exchange & Encrypted Session Traffic

- **Focus:** Network Traffic Analysis (Wireshark), SSHv2 Protocol Mechanics, Inter-VLAN Traffic & Ed25519 Key Authentication
- **Host OS:** Ubuntu (Native Dual-Boot)
- **Hypervisor:** KVM (`virbr0` on Ubuntu for internet access via NAT)

## Lab Topology
- **Router:** MikroTik RouterOS (inside KVM) connected to the internet via Ubuntu's `virbr0`.
- **VLAN10:** Ubuntu virtual switch (Linux bridge `br-vlan`) connected to Kali Linux inside KVM.
- **VLAN20:** Ubuntu virtual switch (Linux bridge `br-vlan01`) connected to Alpine Linux inside KVM.
- **Tools:** MikroTik RouterOS, Wireshark, OpenSSH (`ssh` / `sshd`), `ssh-keygen` (Ed25519).

## Objective
To capture and analyze an SSHv2 connection from Kali Linux (VLAN10) to Alpine Linux (VLAN20) in Wireshark, verifying the transition from cleartext negotiation (TCP handshake, banner exchange, Key Exchange) to encrypted session traffic (`New Keys`), alongside Ed25519 public-key authentication.

## Topology & Initial Configuration
- **MikroTik RouterOS:**
  - Firewall Filter: Allow `established,related` connections, drop `invalid` connections, and enforce asymmetric stateful inter-VLAN rules permitting TCP port 22 between `192.168.10.253` and `192.168.20.2`.
  - Interfaces & Routing: `Bridge-LAN` with VLAN10 and VLAN20 interfaces configured for inter-VLAN routing.
  - Static ARP & Static DHCP: Enabled.
- **Kali Linux (VLAN10):** Subnet `192.168.10.0/24`, IP `192.168.10.253`, Gateway `192.168.10.1` (`OpenSSH_10.5p1 Debian-1`).
- **Alpine Linux (VLAN20):** Subnet `192.168.20.0/24`, IP `192.168.20.2`, Gateway `192.168.20.1` (`OpenSSH_10.3`, `PermitRootLogin prohibit-password`).
- **NAT:** `virbr0` (Ubuntu host).

## Steps
1. **Generate Ed25519 Key Pair (Kali Linux, VLAN10):**
   ```bash
   ssh-keygen -t ed25519
   cat ~/.ssh/id_ed25519.pub
   ```
2. **Deploy Public Key (Alpine Linux, VLAN20):**
   ```bash
   mkdir -p /root/.ssh
   chmod 700 /root/.ssh
   echo "<KALI_ED25519_PUBLIC_KEY>" >> /root/.ssh/authorized_keys
   chmod 600 /root/.ssh/authorized_keys
   ```
3. **Start Capture & Connect:**
   - Capture on the KVM virtual interface (vnet1 / VLAN bridge) in Wireshark.
   - Initiate SSH from Kali Linux:
   ```bash
   ssh root@192.168.20.2
   ```

## Findings

- TCP 3-Way Handshake (Frames #9–#11): Connection from 192.168.10.253:38768 to 192.168.20.2:22 completed SYN → SYN, ACK → ACK.
- Banner / Version Exchange (Frames #12 & #14): Client (SSH-2.0-OpenSSH_10.5p1 Debian-1) and server (SSH-2.0-OpenSSH_10.3) exchanged protocol/implementation identifiers.
- Key Exchange & Host Verification (Frames #15, #18, #20, #21, #23): Key Exchange Init negotiated cryptographic capabilities, followed by Diffie-Hellman key exchange (Init / Reply, New Keys) where server host-key verification binds to the session before New Keys activates symmetric session encryption.
- Encrypted Session & Auth Boundary (Frame #23 onward): After New Keys, packet payloads shift to encrypted Client: / Server: frames (e.g., 110 Client:, 110 Server:, 102 byte frames), concealing user authentication (Ed25519 challenge/signature) and interactive shell traffic from cleartext inspection.

<p align="center">
  <img src="./images/image1.png" alt="Wireshark Traffic Analysis Result" width="700" />
</p>

## Conclusion

SSHv2 traffic from Kali Linux (192.168.10.253, VLAN10) to Alpine Linux (192.168.20.2:22, VLAN20) traverses the MikroTik stateful firewall and establishes a symmetric encrypted channel via Key Exchange before user authentication occurs. Unlike the unencrypted HTTP lab (Write-up #3), Wireshark confirms that post-New Keys SSH payloads including Ed25519 signature-based login and shell I/O are protected from cleartext exposure, while metadata (timing, direction, packet sizes) remains visible for SOC traffic analysis.