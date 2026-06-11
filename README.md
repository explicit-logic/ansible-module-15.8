# Structure Playbooks with Ansible Roles

**Technologies used:** Ansible, Docker, AWS, Linux

**Project Description:**

- Break up large Ansible Playbooks into smaller manageable files using Ansible Roles

---

### Prerequisites

This project continues from the previous modules — the playbook and infrastructure built there are the starting point:

- [Ansible Integration in Terraform](https://github.com/explicit-logic/ansible-module-15.4)
- [Configure Dynamic Inventory](https://github.com/explicit-logic/ansible-module-15.5)

---

## Ansible Roles

[Roles](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_reuse_roles.html) are Ansible's primary mechanism for breaking a large playbook into reusable, self-contained units. A role groups related tasks, files, and variables under a [standard directory structure](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_reuse_roles.html#role-directory-structure), so Ansible can load them automatically by convention.

![](./images/ansible-roles.png)

The source playbook we are refactoring: [deploy-docker-app-user.yaml](deploy-docker-app-user.yaml)

### Create Ansible Roles

Create a `roles` directory next to the playbook (one of the default locations where Ansible [searches for roles](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_reuse_roles.html#storing-and-finding-roles)), with one subdirectory per role:

```
roles/
├── create_user/
│   └── tasks/
│       └── main.yaml
└── start_containers/
    └── tasks/
        └── main.yaml
```

Move the corresponding tasks from `deploy-docker-app-user.yaml` into each role's `tasks/main.yaml` — Ansible automatically executes this file when the role is applied.

[roles/create_user/tasks/main.yaml](roles/create_user/tasks/main.yaml) — creates the user with the [ansible.builtin.user](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/user_module.html) module:

```yaml
- name: Create new linux user
  user:
    name: app-user
    groups: adm,docker
```

[roles/start_containers/tasks/main.yaml](roles/start_containers/tasks/main.yaml) — uses [ansible.builtin.copy](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/copy_module.html) to upload the compose file, [community.docker.docker_login](https://docs.ansible.com/ansible/latest/collections/community/docker/docker_login_module.html) to authenticate against the registry, and [community.docker.docker_compose_v2](https://docs.ansible.com/ansible/latest/collections/community/docker/docker_compose_v2_module.html) to bring the containers up:

```yaml
- name: Copy docker compose
  copy:
    src: ./docker-compose.yaml
    dest: /home/app-user/docker-compose.yaml
- name: Docker login
  docker_login:
    username: "{{docker_username}}"
    password: "{{docker_password}}"
- name: Start containers from compose
  community.docker.docker_compose_v2:
    project_src: /home/app-user
    state: present
```

## Create EC2 Instances with Terraform

### Configure variables

Create the variables file that holds your Docker Hub credentials (loaded by the play via [vars_files](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_variables.html#defining-variables-in-files) and consumed by the `docker_login` task):

```sh
cp project-vars.example project-vars
```

Create the Terraform variables file:

```sh
cp terraform.tfvars.example terraform.tfvars
```

Edit `terraform.tfvars` and set your values. Restrict SSH access to your own machine by setting `my_ip` — to find your public IP:

```sh
curl https://checkip.amazonaws.com
```

Append `/32` to it (e.g. `203.0.113.7/32`) so the value is a valid CIDR block, since [main.tf](main.tf#L54-L59) feeds `my_ip` straight into the security group's SSH `ingress` rule.

Run:

```sh
terraform init
terraform apply
```

![](./images/terraform-apply.png)

### Using Roles in Plays

Roles are attached [at the play level](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_reuse_roles.html#using-roles-at-the-play-level): replace the `tasks` sections in [deploy-docker-with-roles.yaml](deploy-docker-with-roles.yaml) with `roles` lists.

`Create new linux user` play:

```yaml
  roles:
    - create_user
```

`Start docker containers` play:

```yaml
  roles:
    - start_containers
```

[Install](https://docs.ansible.com/ansible/latest/collections_guide/collections_installing.html) the [amazon.aws](https://docs.ansible.com/ansible/latest/collections/amazon/aws/index.html) collection, which provides the [aws_ec2 dynamic inventory plugin](https://docs.ansible.com/ansible/latest/collections/amazon/aws/aws_ec2_inventory.html) used by [inventory_aws_ec2.yaml](inventory_aws_ec2.yaml):

```sh
ansible-galaxy collection install amazon.aws --upgrade
```

Execute the playbook:

```sh
ansible-playbook deploy-docker-with-roles.yaml
```

![](./images/execute-roles-in-plays.png)

SSH to one of the servers and verify the containers are running:

```sh
ssh ec2-user@<instance-public-dns>
sudo docker ps
```

![](./images/check-docker-containers.png)

### Complete our Roles

Move `docker-compose.yaml` into the [roles/start_containers/files](roles/start_containers/files/) directory. Files placed in a role's `files/` directory are resolved automatically by modules like `copy` (see the [role directory structure](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_reuse_roles.html#role-directory-structure)), so the `src` no longer needs a path:

```yaml
- name: Copy docker compose
  copy:
    src: docker-compose.yaml
    dest: /home/app-user/docker-compose.yaml
```

### Customize Roles with Variables

Roles become reusable across projects when their hard-coded values are replaced with variables. Ansible resolves the same variable from many sources according to its [variable precedence rules](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_variables.html#understanding-variable-precedence): role `defaults` are the lowest precedence (easily overridden placeholders), while role `vars` rank above play vars (treated as fixed values of the role).

![](./images/variable-precedence.png)

Parameterize the role tasks, then supply the values via `vars` and `defaults`:

`roles/create_user/tasks/main.yaml`:

```yaml
- name: Create new linux user
  user:
    name: app-user
    groups: "{{user_groups}}"
```

`roles/start_containers/tasks/main.yaml` (`Docker login` task — `registry_url` is a parameter of the [docker_login](https://docs.ansible.com/ansible/latest/collections/community/docker/docker_login_module.html#parameter-registry_url) module):

```yaml
- name: Docker login
  docker_login:
    registry_url: "{{docker_registry}}"
    username: "{{docker_username}}"
    password: "{{docker_password}}"
```

**Start docker containers** — vars
[roles/start_containers/vars/main.yaml](roles/start_containers/vars/main.yaml):

```yaml
docker_registry: https://index.docker.io/v1
```

**Start docker containers** — defaults
[roles/start_containers/defaults/main.yaml](roles/start_containers/defaults/main.yaml):

```yaml
docker_registry: https://aws_account_id.dkr.ecr.region.amazonaws.com
docker_username: AWS
docker_password: xxxxx
```

**Create new linux user** — defaults
[roles/create_user/defaults/main.yaml](roles/create_user/defaults/main.yaml):

```yaml
user_groups: admin,docker
```

The play in [deploy-docker-with-roles.yaml](deploy-docker-with-roles.yaml) overrides this default with `user_groups: adm,docker` via play `vars`, which take precedence over role defaults.

Execute the playbook again:

```sh
ansible-playbook deploy-docker-with-roles.yaml
```

![](./images/add-vars.png)

## Clean up

Run:

```sh
terraform destroy
```

---
Reference: https://www.techworld-with-nana.com/devops-bootcamp
