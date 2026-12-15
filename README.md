# EOS MCP in Sandbox Labs 

Objective: Test Arista's EOS MCP server and document it's usability through various AI agents. 

## Description

MCP (Model Context Protocol) is an open standard that connects AI applications (Claude, ChatGPT, etc) to external data sources using a standardized framework. The EOS MCP Server is an open-source, read-only tool that connects AI agents to Arista EOS network devices. 

Note that the EOS MCP server does not make any configuration changes or decisions. It is a read-only software.

Note that the EOS MCP server only applies to devices that natively use EOS as their primary OS. Consequently, Arista Access Points and SD-WAN hardware are unable to utilize this software. 

--- insert sandbox labs introduction ----


### Dependencies

The EOS MCP server requires the following: 
* Node.js 24+
* Arista EOS devices reachable via eAPI over HTTPS
* EOS 4.20 or later 
* Inventory in one of the supported YAML formats

Additionally, access to an AI agent of the user's choice is also required. 


### Testing the EOS MCP Server

I initially tested the EOS MCP server on a 710XP-12 switch. Because the switch is without the resources of container environment necessary to host an AI MCP server directly on the switch OS, I am running the MCP server on my MAC. This approach requires enablement of eAPI to allow for connection.


Arista data center and modular switches with sufficient CPU, RAM, and SSD storage natively run a Linux kernel with container hosting built directly into the EOS, allowing you to run the EOS MCP server on the switch itself. However, for this test, the MCP server is run on my device's terminal.


#### 1. Enable eAPI on 710XP 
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


#### 2. Create inventory file on host machine 
In your host terminal create a dedicated directory to keep the MCP setup isolated and easily accessible.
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
Note: Use variables for per-host or per-group passwords in the .yaml file and pass them in the MCP sever config file (.json or .toml).

Provide device authentication credentials
```
export EOS_MCP_PASSWORD='switch_password'
```

#### 4. Confirm the MCP server can run on your system before connecting an AI agent. 
```
npx -y @aristanetworks/eos-mcp-server serve --inventory ./inventory.yml
```
Note: npx -y downloads the server package into a temporary cache and runs. This code should give no errors. 

#### 5. Create a JSON file that Claude code can read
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

#### 6. Attach MCP Server to AI agent 

Download Claude code using Arista's installation method. https://docs.google.com/document/d/1nX29NRH-olxodnAukWDUSmDjc8Wfo9viEZTRsdn13rI/preview?tab=t.0#heading=h.3e2oixl9iel0

Start Claude code within the arista-mcp-test directory
```
cd ~/arista-mcp-test && lclaude
```

#### 7. Query! 


## EOS MCP Server in Sandbox Labs
After confirming that the EOS MCP 


