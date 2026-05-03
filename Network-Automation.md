
Tools used to automate network tasks:
 - SDN
 - Ansible
 - Puppet
 - Python scripts
 - Terraform


### Network Automation Tools
Name| Client-SRV| Op-Model| Comms-Protocal| Port| Written-by| Config-file-format| Key Components| 
----|-----------|---------|---------------|-----|-----------|-------------------|---------------|
Ansible| agentless| push model| SSH| 22| Python| YAML | Control Node: Inventory, Template, Variable, Playbook|
Puppet| agent-based; 'agentless'| pull model| HTTP(s)| 8140| Ruby| Custom declarative language | Puppet Master: Manifest , Templates|
Chef| agent-based| pull model| HTTP(s) | 10002| Ruby| | Resources, Recipes, Cookbooks, Run-list|
