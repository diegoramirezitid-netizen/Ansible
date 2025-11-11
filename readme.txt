# Network Inventory Ansible Playbook

This Ansible playbook connects to Cisco switches via SSH and collects device information including hostname, IOS version, model, serial number, and active interfaces. The output is saved to a CSV file for easy analysis.

**File Structure:**
/home/analyst/ansible/
├── inventory/host.yml
└── playbooks/network_final.yml

**Inventory File (host.yml):**
```yaml
all:
  vars:
    ansible_connection: network_cli
    ansible_network_os: ios
    ansible_user: cisco
    ansible_ssh_pass: cisco99
    ansible_ssh_common_args: '-o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null -o KexAlgorithms=diffie-hellman-group1-sha1 -o HostKeyAlgorithms=ssh-rsa'
  children:
    switches:
      hosts:
        switch1:
          ansible_host: 192.168.1.1
        switch2:
          ansible_host: 192.168.1.11
        switch3:
          ansible_host: 192.168.1.12

**Output:**
network_inventory.csv: Main inventory file with all device data
[device_name]_summary.txt: Individual device summaries

**Features:**
Automatic SSH key acceptance
Filters only active interfaces
CSV format compatible with Excel
Error handling for failed connections
Optimized performance by skipping unused ports
Automatic SSH configuration for legacy Cisco devices
Creates output directory automatically
Generates both CSV and text summaries

**Requirements:**
Ansible 2.10.8 or compatible version
Python 3.x
Network connectivity to target devices
SSH enabled on Cisco switches
Cisco IOS devices with legacy SSH support

**Collected Data:**
Device hostname and management IP
IOS software version and build
Hardware model and serial number
Interface names and IP addresses
Interface status (up/down)
Protocol status
Only active interfaces (filtered)
