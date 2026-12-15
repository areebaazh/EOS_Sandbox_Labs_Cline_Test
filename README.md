# EOS MCP in Sandbox Labs 

**Objective:** Evaluate Arista's EOS Model Context Protocol (MCP) server (`@aristanetworks/eos-mcp-server`) across physical hardware and virtualized cEOS topologies, and document its compatibility and setup across multiple AI coding agents.

---

## Overview

**Model Context Protocol (MCP)** is an open standard that connects AI applications (Claude, ChatGPT, etc) to external data sources using a standardized framework. The **Arista EOS MCP Server** is an open-source, read-only tool that connects AI agents to Arista EOS network devices. 

Note that the EOS MCP server does not make any configuration changes or decisions. It is a read-only software.

### Operational Boundaries
* **Read-Only:** The EOS MCP server only executes `show`, `ping`, `traceroute`, and read-only commands. It cannot modify switch configurations, reboot devices, or push changes.
* **EOS-Only:** Only devices running **Arista EOS** natively can be added to the MCP inventory. Non-EOS hardware such as Arista Wi-Fi Access Points or SD-WAN appliances cannot be queried directly, though connected APs can still be inspected indirectly.
* **Host Placement:** While data center and modular Arista switches (e.g., 7050X3/X4, 7280R3, 7500R3) include SSDs and native containers directly on EOS, compact switches like the **710XP-12** lack local container resources and require running the MCP server externally on a jump host or laptop.

--- insert sandbox labs introduction ----

---

## Dependencies

* Node.js 24+
* Arista EOS devices reachable via eAPI over HTTPS
* EOS 4.20 or later 
* Inventory in one of the supported YAML formats
* AI Agent: Claude Code, Codex CLI, Cline, etc.

---

## Testing on a Physical Arista 710XP-12

Because the Arista 710XP-12 does not provide a local container runtime, the MCP server runs on a macOS host and communicates with the switch over HTTPS eAPI.

### 1. Enable HTTPS eAPI on 710XP 
```
management api http-commands
no shutdown

protocol https
no shutdown 

vrf default
no shutdown

wri mem
```
Note: The Arista 710XP is running in default vrf which needs to be added to the http configurations. 


### 2. Create project directory and inventory file. 
Create a dedicated directory to keep the MCP setup isolated and easily accessible on your MAC.
```
mkdir ~/arista-mcp-test
```

Within the arista-mcp-test directory, create a file named inventory.yml that defines target devices, newtwork addresses, and conenction settings.
```
all:
  children:
    lab_switches:
      hosts:
        switch-01:
          ansible_host: <switch_IP_address>
          ansible_user: mcp-agent
          ansible_network_os: eos
  vars:
    ansible_connection: httpapi
    ansible_httpapi_use_ssl: true
    ansible_httpapi_validate_certs: false
    mcp_password_env: EOS_MCP_PASSWORD
```
Note: If managing multiple switches with different passwords, define per-host or per-group variables and pass them inside your MCP configuration file.

Provide device authentication credentials
```
export EOS_MCP_PASSWORD='switch_password'
```

### 3. Confirm the MCP server can run on your system before connecting an AI agent. 
```
npx -y @aristanetworks/eos-mcp-server serve --inventory ./inventory.yml
```
Note: npx -y downloads the server package into a temporary cache and runs. This code should give no errors. 

### 4. Configure Claude Code
Create a ```.mcp.json``` file in ```~/arista-mcp-test```
```
cat << 'EOF' > ~/arista-mcp-test/.mcp.json
{
  "mcpServers": {
    "eos": {
      "command": "npx",
      "args": [
        "-y",
        "@aristanetworks/eos-mcp-server",
        "serve",
        "--inventory",
        "/Users/<username>/arista-mcp-test/inventory.yml"
      ],
      "env": {
        "EOS_MCP_PASSWORD": "<switch password>"
      }
    }
  }
}

EOF
```

### 5. Launch Claude Code 

Download Claude code using Arista's installation method. https://docs.google.com/document/d/1nX29NRH-olxodnAukWDUSmDjc8Wfo9viEZTRsdn13rI/preview?tab=t.0#heading=h.3e2oixl9iel0

Start Claude code within the arista-mcp-test directory
```
cd ~/arista-mcp-test && lclaude
```

### 6. Query! 
**Prompt:** Check LLDP neighbors on my 710XP-12 to find the connected Wi-Fi AP, then show me its port speed, PoE power draw, VLAN assignment, and ping its management IP from the switch.

Results:
* Discovered Arista AP C-460 on Et11 via LLDP.
* Identified PoE allocation discrepancy via LLDP.
*  Verified ICMP reachability from switch to AP using ```eos_ping```

---

## Testing in Arista Sandbox Labs
**Arista Sandbox Labs** provides browser-based, containerized virtual network environments (cEOS-lab) accessible via an integrated VS Code web terminal. 
For this test, the techlib-mlag-fabric topology from Tech Library Labs was deployed, consisting of 4 spines, 8 leaves, and 2 hosts interconnected via spine-leaf uplinks and MLAG peer-links.

### 1. Enable eAPI on ALL cEOS containters 
```
for node in A-SPINE1 A-SPINE2 B-SPINE1 B-SPINE2 A-LEAF1 A-LEAF2 A-LEAF3 A-LEAF4 B-LEAF1 B-LEAF2 B-LEAF3 B-LEAF4; do
  echo "Configuring $node..."
  docker exec -i "$node" Cli -p 15 -c "
configure terminal
management api http-commands
   protocol https
   no shutdown
   vrf MGMT
      no shutdown
write memory"
done
```

### 2. Create inventory file in Sandbox
Map cEOS IPs into spines and leaves groups:
```
all:
  children:
    spines:
      hosts:
        A-SPINE1:
          ansible_host: 172.100.100.10
        A-SPINE2:
          ansible_host: 172.100.100.11
        B-SPINE1:
          ansible_host: 172.100.100.20
        B-SPINE2:
          ansible_host: 172.100.100.21
    leaves:
      hosts:
        A-LEAF1:
          ansible_host: 172.100.100.13
        A-LEAF2:
          ansible_host: 172.100.100.14
        A-LEAF3:
          ansible_host: 172.100.100.15
        A-LEAF4:
          ansible_host: 172.100.100.16
        B-LEAF1:
          ansible_host: 172.100.100.23
        B-LEAF2:
          ansible_host: 172.100.100.24
        B-LEAF3:
          ansible_host: 172.100.100.25
        B-LEAF4:
          ansible_host: 172.100.100.26
  vars:
    ansible_user: admin
    ansible_network_os: eos
    ansible_connection: httpapi
    ansible_httpapi_use_ssl: true
    ansible_httpapi_validate_certs: false
    ansible_httpapi_port: 443
    mcp_password_env: EOS_MCP_PASSWORD
```

### 3. Install Node.js and Test eAPI connectivity

Node.js is not pre-installed in the Sandbox Labs container. Install Node.js 20.x.
```
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash - && sudo apt-get install -y nodejs
```

Verify eAPI reachability across both device groups:
```
export EOS_MCP_PASSWORD='admin'
npx -y @aristanetworks/eos-mcp-server@next probe --inventory ./inventory.yml --target spinesnpx -y @aristanetworks/eos-mcp-server@next probe --inventory ./inventory.yml --target leaves
```

### 4. Connect the EOS MCP Server to an AI agent (Cline)
Because Sandbox Labs sits on an isolated lab network without access to internal .corp.arista.io LLM gateways, **Cline** was configured using a public Google AI Studio (Gemini) API key:/

1. Install Cline extension inside VS Code window
2. Open Cline Settings > API Configuration
   * API Provider: Google Gemini
   * Gemini model: gemini-3.8-flash
   * Gemini API Key: <public_API_key>/
3. Navigate to MCP Servers > Configure > Edit MCP Settings and replace the JSON config with:
```
{
  "mcpServers": {
    "eos": {
      "command": "npx",
      "args": [
        "-y",
        "@aristanetworks/eos-mcp-server@next",
        "serve",
        "--inventory",
        "/sandbox/inventory.yml"
      ],
      "env": {
        "EOS_MCP_PASSWORD": "admin"
      }
    }
  }
}
```

#### 5. Query! 


## Problems 
Sandbox Labs containers run on an isolated network with public internet access (for npm, GitHub, and public LLM APIs) but no corporate DNS or internal .corp.arista.io routing.
* Solution: Use public package registries (npm) and public LLM API endpoints (such as Google AI Studio via Cline)

### Codex CLI in Sandbox Labs

I was unable to install Codex using Arista's approach and therefore installed the public Codex CLI via npm. 
```
sudo npm install -g @openai/codex
```

Added @aristanetworks/eos-mcp-server to ~/.codex/config.toml
```
codex mcp add eos --env EOS_MCP_PASSWORD=admin -- npx -y @aristanetworks/eos-mcp-server@next serve --inventory /sandbox/inventory.yml
```

Launch codex
```
cd /sandbox && codex
```

In Codex:
  Use a custom provider or gateway
  Provider / Gateway Name: Arista AI Proxy
  Base URL: https://ai-proxy.infra.corp.arista.io/v1
  API Key: Paste your Personal API Key from https://aikeys.infra.corp.arista.io/

Inside Codex, type /mcp to confirm eos is active./

#### Issues Encountered:
* Requests to ai-proxy.infra.corp.arista.io timed out/failed due to Sandbox network isolation.
* Although /mcp verbose confirmed all 10 EOS tools (eos_list_inventory, eos_run_show, eos_get_facts, etc.) were discovered, Codex marked the stdio server failed. Changed timeout time in toml file, but connection still failed.

### 8. Claude Code in Sandbox Labs

Install Claude Code globally via npm
```
sudo npm install -g @anthropic-ai/claude-code
```

Add @aristanetworks/eos-mcp-server to .mcp.json
```
cat << 'EOF' > /sandbox/.mcp.json
{
  "mcpServers": {
    "eos": {
      "type": "stdio",
      "command": "npx",
      "args": [
        "-y",
        "@aristanetworks/eos-mcp-server@next",
        "serve",
        "--inventory",
        "/sandbox/inventory.yml"
      ],
      "env": {
        "EOS_MCP_PASSWORD": "admin"
      }
    }
  }
}
EOF
```

Launch Claude Code
```
cd /sandbox && claude
```

#### Issues Encountered: 
* Claude Code doesn’t automatically bypass the login screen on Sandbox which cannot be completed per corporate policy: https://docs.google.com/document/d/1nX29NRH-olxodnAukWDUSmDjc8Wfo9viEZTRsdn13rI/preview?tab=t.0#heading=h.3e2oixl9iel0

---
### Sandbox Labs Network & AI Proxy Policy
* **No Internal AI Proxy Access:** Sandbox Labs containers sit outside Arista's corporate network and cannot reach ```ai-proxy.infra.corp.arista.io```.
* **Personal Accounts & Public Topologies Only:** Agents executed inside Sandbox Labs (such as Cline configured with a personal Google AI Studio API key) connect directly to public LLM endpoints. Per Arista AI usage guidelines, **do not feed internal specs or proprietary data** into agents running inside Sandbox Labs. Always restrict Sandbox agent sessions to public lab topologies (`techlib-mlag-fabric`) and standard EOS telemetry.
* **Using Corporate-Proxied Claude Code (`lclaude`):** Use `lclaude` on a corporate-connected macOS host when working with internal tooling or corporate-proxied models.
---

## Troubleshooting Non-EOS edge devices using switch telemetry.
Although ```@aristanetworks/eos-mcp-server``` only connects directly to Arista EOS switches, AI agents can still be deployed to audit and troubleshoot non-EOS edge devices (such as Arista Wi-Fi APs, SD-WAN Velocloud edge devices, or cameras). Queries directed to hosts with edge connections can provide detailed information such as identification, connected ports, VLAN configuration, PoE negotiation reports, and network addresses. 

* **LLDP Discovery & PoE Negotiation (```show lldp neighbors detail```)**: Reveals the edge device's model, firmware version, management IP, advertised VLANs, and LLDP-MED PoE requested vs. allocated wattage.

* **Physical Link & VLAN State (```show interfaces status```, ```show interfaces switchport```)**: Identifies link speed/duplex negotiation (e.g., 1 Gbps vs. multi-gigabit) and access/trunk VLAN mismatches.

* **Reachability (```eos_ping```, ```show mac address-table```, ```show ip arp```)**: Verifies MAC learning, ARP resolution, and ICMP latency from the switch directly to the edge device's management IP.

---

## Useful Prompts

While the EOS MCP server is convenient and user-friendly, it's functionality lies in proper prompting. 

Note that EOS drops interactive and non-interactive SSH logins into unprivileged mode unless ```enable``` is typed or ```aaa authorization exec default local``` is configured on the switch user. 
  Run ```ssh <username>@<device_IP> "show privilege"``` to confirm privilege level.  

*Privilege 1 is the most secure option when granting an AI agent access to switch configurations. However, certain commands, such as ```show poe```, are unable to run without Privilege 15. Always verify information before allowing an AI agent entry to your system.*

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


---

## Resources
Arista EOS MCP Server Git Repository: https://github.com/aristanetworks/eos-mcp-server

Arista EOS MCP Server Presentation: https://docs.google.com/presentation/d/1YcxvxIrF28UJmUiba0jWM9DiJGSB6j_pGOaj_N4LnZE/edit?slide=id.h576c091020d30771_3_477#slide=id.h576c091020d30771_3_477

Arista EOS MCP Server Getting Started Videos: https://www.youtube.com/playlist?list=PLFq_rcufGhxE
