# EOS MCP in Sandbox Labs 

Objective: Test Arista's EOS MCP server and document it's usability through various AI agents. 

## Description

MCP (Model Context Protocol) is an open standard that connects AI applications (Claude, ChatGPT, etc) to external data sources using a standardized framework. The EOS MCP Server is an open-source, read-only tool that connects AI agents to Arista EOS network devices. 

Note that the EOS MCP server does not make any configuration changes or decisions. It is a read-only software.

Arista has a robust management and AI ecosystem as seen below. 

| Tool | Role | Target | Write/Change Capabilities |
| --- | --- | --- |
| EOS MCP Server | Diagnostic bridge for 3rd party AI agents | Directly on switch eAPI over HTTPS | Read-Only |
| Arista AVD | Infrastructure as code automation | Git repositories, YAML models, Jinja2 templates | Write (generates and pushes configs) |
| Ask AVA | Native AIOps assistant inside CV web interface | CV NetDL telemetry, events, metrics | Read & Diagnostic (queries CV data) |
| Doc AVA | AI query interface that acts as a product documentation and knowledge assistant | EOS manuals, knowledge base articles, release notes | N/A (Documentation and technical knowledge search) |
| RFP AVA | AI document generation interface that is specific for pre-sales/compliance | Datasheets, RFCs, RFP response archives | N/A (Presales evaluation) |
| CloudVision (CVP / NetDL) | Enterprise Network Management and telemetry | Switch-streamed telemetry to NetDL | Read & Write (change control, rollbacks, compliance) |


## Getting Started

### Dependencies

* Describe any prerequisites, libraries, OS version, etc., needed before installing program.
* ex. Windows 10

### Installing

* How/where to download your program
* Any modifications needed to be made to files/folders

### Executing program

* How to run the program
* Step-by-step bullets
```
code blocks for commands
```

## Help

Any advise for common problems or issues.
```
command to run if program contains helper info
```

## Authors

Contributors names and contact info

ex. Dominique Pizzie  
ex. [@DomPizzie](https://twitter.com/dompizzie)

## Version History

* 0.2
    * Various bug fixes and optimizations
    * See [commit change]() or See [release history]()
* 0.1
    * Initial Release

## License

This project is licensed under the [NAME HERE] License - see the LICENSE.md file for details

## Acknowledgments

Inspiration, code snippets, etc.
* [awesome-readme](https://github.com/matiassingers/awesome-readme)
* [PurpleBooth](https://gist.github.com/PurpleBooth/109311bb0361f32d87a2)
* [dbader](https://github.com/dbader/readme-template)
* [zenorocha](https://gist.github.com/zenorocha/4526327)
* [fvcproductions](https://gist.github.com/fvcproductions/1bfc2d4aecb01a834b46)
