### Ansible Cheatsheet

Ansible is an agentless automation and configuration management tool used to automate server configuration, software installation, deployments, and infrastructure management.

It uses SSH to connect to Linux servers and executes tasks defined in YAML playbooks.

### 1\. Installation

Fedora Linux

```bash
sudo dnf install ansible -y
```

Ubuntu

```bash
sudo apt install ansible -y
```

Check version:

```bash
ansible --version
```

### 2\. Important Ansible commands

| Command                           | Description          |
| --------------------------------- | -------------------- |
| ansible --version                 | Check version        |
| ansible all -m ping               | Ping all hosts       |
| ansible-inventory --list          | Display inventory    |
| ansible-inventory --graph         | Show host groups     |
| ansible-playbook site.yml         | Run playbook         |
| ansible-playbook site.yml --check | Dry run              |
| ansible-playbook site.yml -v      | Verbose output       |
| ansible-playbook site.yml -vvv    | Debug output         |
| ansible-doc apt                   | Module documentation |
| ansible-galaxy list               | List installed roles |
| ansible-galaxy collection list    | List collections     |

### 3\. Inventory file

Inventory defines which servers Ansible manages.

File: `inventory.ini`

```ini
[webservers]
192.168.1.10
192.168.1.11

[databases]
192.168.1.20

[all:vars]
ansible_user=ubuntu
ansible_ssh_private_key_file=~/.ssh/id_rsa
```

Run command against a group:

```bash
ansible webservers -i inventory.ini -m ping
```

Run against all servers:

```bash
ansible all -i inventory.ini -m ping
```

### 4\. Ad-hoc commands

Execute individual tasks without creating playbooks.

Ping servers

```bash
ansible all -m ping
```

Check uptime

```bash
ansible all -a "uptime"
```

Check disk usage

```bash
ansible all -a "df -h"
```

Install Nginx

```bash
ansible webservers -b -m dnf \
-a "name=nginx state=present"
```

Start service

```bash
ansible webservers -b -m service \
-a "name=nginx state=started"
```

Copy file

```bash
ansible all -m copy \
-a "src=app.conf dest=/tmp/app.conf"
```

Options:

| Option | Meaning           |
| ------ | ----------------- |
| -i     | Inventory file    |
| -m     | Module            |
| -a     | Module arguments  |
| -b     | Become sudo       |
| -u     | Remote user       |
| -K     | Ask sudo password |
| -k     | Ask SSH password  |
| -f     | Parallel forks    |
| -l     | Limit hosts       |
| -e     | Extra variables   |

### 5\. Playbook structure

A playbook is a YAML file containing multiple automation tasks.

File: `install-nginx.yml`

```yaml
---
- name: Install and start Nginx
  hosts: webservers
  become: yes

  tasks:
    - name: Install Nginx
      ansible.builtin.dnf:
        name: nginx
        state: present

    - name: Start Nginx
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: yes
```

Execute:

```bash
ansible-playbook -i inventory.ini install-nginx.yml
```

### 6\. Important Ansible modules

| Module          | Purpose                     |
| --------------- | --------------------------- |
| ping            | Test connectivity           |
| command         | Execute command             |
| shell           | Execute shell commands      |
| copy            | Copy files                  |
| template        | Generate files using Jinja2 |
| file            | Manage files/directories    |
| package         | Install packages            |
| dnf             | Fedora package management   |
| apt             | Ubuntu package management   |
| service         | Manage services             |
| user            | Manage users                |
| group           | Manage groups               |
| git             | Clone Git repositories      |
| uri             | Make HTTP requests          |
| debug           | Print information           |
| lineinfile      | Modify configuration lines  |
| systemd_service | Manage systemd services     |

### 7\. Variables

```yaml
---
- name: Variable example
  hosts: webservers

  vars:
    package_name: nginx

  tasks:
    - name: Install package
      become: yes
      ansible.builtin.package:
        name: "{{ package_name }}"
        state: present
```

Run with extra variables:

```bash
ansible-playbook site.yml -e "package_name=httpd"
```

### 8\. Conditions (when)

Execute tasks only when conditions match.

```yaml
tasks:
  - name: Install Nginx on Ubuntu
    become: yes
    ansible.builtin.apt:
      name: nginx
      state: present
    when: ansible_os_family == "Debian"
```

### 9\. Loops

Install multiple packages.

```yaml
tasks:
  - name: Install packages
    become: yes
    ansible.builtin.package:
      name: "{{ item }}"
      state: present
    loop:
      - git
      - curl
      - vim
```

### 10\. Handlers

Handlers execute when notified by a task.

```yaml
tasks:
  - name: Update Nginx configuration
    become: yes
    ansible.builtin.copy:
      src: nginx.conf
      dest: /etc/nginx/nginx.conf
    notify: Restart Nginx

handlers:
  - name: Restart Nginx
    become: yes
    ansible.builtin.service:
      name: nginx
      state: restarted
```

The handler runs only when the notifying task reports a change.

### 11\. Templates (Jinja2)

File: `index.html.j2`

```html
<h1>Welcome to {{ server_name }}</h1>
```

Playbook:

```yaml
vars:
  server_name: Production Server

tasks:
  - name: Deploy HTML
    become: yes
    ansible.builtin.template:
      src: index.html.j2
      dest: /var/www/html/index.html
```

### 12\. Roles

Roles organize reusable Ansible automation.

Typical directory structure:

```text
ansible-project/
├── inventory.ini
├── site.yml
└── roles/
    └── nginx/
        ├── tasks/
        │   └── main.yml
        ├── handlers/
        │   └── main.yml
        ├── templates/
        ├── files/
        ├── vars/
        │   └── main.yml
        └── defaults/
            └── main.yml
```

Create role:

```bash
ansible-galaxy role init nginx
```

Use role:

```yaml
---
- name: Configure web servers
  hosts: webservers
  become: yes

  roles:
    - nginx
```

### 13\. Ansible Galaxy

Ansible Galaxy provides reusable roles and collections.

```bash
# Search roles
ansible-galaxy role search nginx

# Install role
ansible-galaxy role install geerlingguy.nginx

# Install collection
ansible-galaxy collection install community.general

# List roles
ansible-galaxy role list
```

### 14\. Tags

Run selected tasks instead of the entire playbook.

```yaml
tasks:
  - name: Install Nginx
    ansible.builtin.package:
      name: nginx
      state: present
    tags:
      - install

  - name: Start Nginx
    ansible.builtin.service:
      name: nginx
      state: started
    tags:
      - service
```

Execute:

```bash
ansible-playbook site.yml --tags install
ansible-playbook site.yml --tags service
ansible-playbook site.yml --skip-tags install
```

### 15\. Debugging and troubleshooting

```bash
# Syntax check
ansible-playbook site.yml --syntax-check

# Dry run
ansible-playbook site.yml --check

# Show differences
ansible-playbook site.yml --check --diff

# Run on one server
ansible-playbook site.yml --limit 192.168.1.10

# Start from a particular task
ansible-playbook site.yml --start-at-task="Install Nginx"

# Step-by-step execution
ansible-playbook site.yml --step
```

### 16\. Ansible with Docker and Kubernetes

Ansible can automate infrastructure and deployment workflows.

Typical DevOps workflow

GitHub Repository

Application source code

CI/CD Pipeline

Build and test application

Ansible

Configure servers, install Docker, deploy infrastructure

Docker

Container deployment

Kubernetes

Cluster configuration

Useful Kubernetes modules and commands:

```bash
# Install Kubernetes collection
ansible-galaxy collection install kubernetes.core
```

Example playbook to deploy Kubernetes resources:

```yaml
---
- name: Deploy application
  hosts: localhost
  tasks:
    - name: Apply Kubernetes deployment
      kubernetes.core.k8s:
        state: present
        src: deployment.yaml
```

Requires the Kubernetes Python client and appropriate cluster credentials.

### 17\. Important interview differences

| Concept               | Meaning                                                                    |
| --------------------- | -------------------------------------------------------------------------- |
| Ansible vs Terraform  | Configuration management vs infrastructure provisioning (both can overlap) |
| Ansible vs Puppet     | Agentless architecture vs commonly agent-based architecture                |
| Playbook vs Role      | Automation instructions vs reusable organization                           |
| Inventory vs Playbook | Server list vs automation tasks                                            |
| command vs shell      | No shell processing vs shell features                                      |
| copy vs template      | Static file vs dynamically rendered file                                   |
| state: present        | Ensure resource exists                                                     |
| state: absent         | Ensure resource is removed                                                 |
| state: latest         | Ensure latest package version                                              |
| Idempotency           | Repeated runs converge to the desired state                                |

### 18\. Practical commands to remember

Daily Ansible workflow

Quick revision

```bash
ansible --version

ansible-inventory -i inventory.ini --graph

ansible all -i inventory.ini -m ping

ansible-playbook -i inventory.ini site.yml

ansible-playbook site.yml --syntax-check

ansible-playbook site.yml --check --diff

ansible-playbook site.yml -v
```
