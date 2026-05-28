# ansible-ec2-config

Ansible playbooks and Vagrant configuration for automated EC2 instance 
setup. Vagrant mirrors the production topology locally for testing 
playbooks before applying to AWS.

Built as part of a team project at SoftServe Academy.  
Full project context: [command-line-team2-UA5309/Infrastructure](https://github.com/command-line-team2-UA5309/Infrastructure)

## Contributions

**My work:**

- Application server playbook and role
- Nginx load balancer configuration
- Vagrantfile for local multi-machine environment

**Team contributions:**

- Consul cluster configuration and role
- Database migration playbooks