### Baseline Prompts:
**Full Fabric Health:** List all switches in my inventory, then run a health audit across all spines and leaves: check MLAG state, BGP neighbor status, and flag any connected interfaces with errors or link flaps.

**Pre-Change / Post-Change Snapshot:** Capture a baseline summary of active BGP peers, MLAG peer-link status, and VLANs across <node_1> through <node_x>

**Inventory:** Gather device facts from every switch in my inventory and create a table of hostname, EOS version, model, serial number, and uptime.

### Troubleshooting Prompts:
**Unknown Cause:** HostA1 on Fabric A cannot reach HostB1 on Fabric B. Check interfaces, MLAG state, BGP sessions, and routes to pinpoint the root cause and give me the exact EOS commands to fix it.

**Consistency:** Compare the running configurations and MLAG parameters between B-LEAF1 and B-LEAF2 and flag any asymmetric VLANs or peer-link issues.

**Reachability:** Run ```eos_ping``` and ```eos_traceroute``` from A-LEAF1 to B-LEAF4's loopback IP and confirm whether traffic is load-balancing across spines. 

### Edge Device Connectivity 
**Edge Discovery:** Inspect LLDP neighbors on <node_1> to find all connected access points or non-EOS devices, then correlate each neighbor with its switchport speed, duplex, and VLAN configuration.

**PoE Audit:** Identify any connected devices advertising a voice or wireless VLAN that does not match the port's configured VLAN, and report their LLDP-negotiated PoE power draw vs. requested wattage.

**ARP Verification:** Find the MAC address and IP of the Wi-Fi AP connected to Ethernet11 on switch-01, verify its entry in the MAC address and ARP tables.

### Configuration Drift
**Config Drift:** Get the running configurations of A-LEAF1, A-LEAF2, A-LEAF3, and A-LEAF4 and highlight any configuration drift

**Recent Errors:** Check ```eos_show_logging``` across all leaves for any warnings or errors from the last hour and summarize what happened in chronological order.

