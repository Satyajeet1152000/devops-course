# 4. Ansible (Short Demo)

Terraform creates servers. **Ansible** sets up what is **inside** them: packages, users, files and services. This is called **configuration management**.

| | Terraform | Ansible |
| --- | --- | --- |
| Main job | Create cloud resources | Set up existing servers |
| Language | HCL | YAML |
| Remembers what it created | Yes, in the state | No, it looks at the server each time |
| Connection | Cloud API | SSH, nothing to install on the server except Python |

**Puppet** and **Chef** are older alternatives. They usually need an agent program on every server, and Chef recipes are written in Ruby.

## Is Ansible still needed with Docker?

| Situation | Usual choice |
| --- | --- |
| App in containers | Dockerfile and Compose or Kubernetes |
| New cloud server that only needs Docker | User data, as in Unit 7 |
| Many long-living servers, own data centre | **Ansible** |
| The same change on 50 servers | **Ansible** |

## The demo: `setup.sh` as a playbook

The [Unit 1 project](../unit-01-devops-and-linux/08-practice-project.md) installed `hello-app` with a Bash script. Here, Ansible does the same. Work on the Ubuntu machine from Unit 1:

```bash
sudo apt update
sudo apt install -y ansible
ansible --version

mkdir -p ~/ansible-demo/files ~/ansible-demo/templates && cd ~/ansible-demo
cp ~/hello-app/package.json ~/hello-app/server.js files/
```

### Inventory: which servers?

`inventory.ini`:

```ini
[web]
localhost ansible_connection=local
```

To keep the demo simple, Ansible sets up the machine it runs on. With real servers, only this file changes:

```ini
[web]
web1 ansible_host=203.0.113.10
web2 ansible_host=203.0.113.11

[web:vars]
ansible_user=ubuntu
ansible_ssh_private_key_file=~/.ssh/notes-key
```

Test the connection:

```bash
ansible web -i inventory.ini -m ansible.builtin.ping
```

```text
localhost | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
```

### Playbook: what should be true?

`playbook.yml`:

```yaml
- name: Set up hello-app
  hosts: web
  become: true

  vars:
    app_name: hello-app
    app_dir: /opt/hello-app
    app_port: 3000

  tasks:
    - name: Install Node.js
      ansible.builtin.apt:
        name: nodejs
        state: present
        update_cache: true
        cache_valid_time: 3600

    - name: Create the user for the app
      ansible.builtin.user:
        name: "{{ app_name }}"
        system: true
        create_home: false
        shell: /usr/sbin/nologin

    - name: Create the app folder
      ansible.builtin.file:
        path: "{{ app_dir }}"
        state: directory
        owner: root
        group: root
        mode: "0755"

    - name: Copy the app
      ansible.builtin.copy:
        src: "{{ item }}"
        dest: "{{ app_dir }}/{{ item }}"
        owner: root
        group: root
        mode: "0644"
      loop:
        - package.json
        - server.js
      notify: Restart the app

    - name: Create the service
      ansible.builtin.template:
        src: app.service.j2
        dest: "/etc/systemd/system/{{ app_name }}.service"
        mode: "0644"
      notify: Restart the app

    - name: Start the service now and after a reboot
      ansible.builtin.systemd_service:
        name: "{{ app_name }}"
        state: started
        enabled: true
        daemon_reload: true

    - name: Restart now, if something changed
      ansible.builtin.meta: flush_handlers

    - name: Check that the app answers
      ansible.builtin.uri:
        url: "http://localhost:{{ app_port }}/health"
      register: health
      until: health.status == 200
      retries: 10
      delay: 1

  handlers:
    - name: Restart the app
      ansible.builtin.systemd_service:
        name: "{{ app_name }}"
        state: restarted
        daemon_reload: true
```

`templates/app.service.j2` is the service file with variables:

```ini
[Unit]
Description={{ app_name }}
After=network.target

[Service]
User={{ app_name }}
WorkingDirectory={{ app_dir }}
Environment=PORT={{ app_port }}
ExecStart=/usr/bin/node {{ app_dir }}/server.js
Restart=on-failure
RestartSec=2

[Install]
WantedBy=multi-user.target
```

| Word | Meaning |
| --- | --- |
| **Task** | One thing that should be true |
| **Module** | The tool that does it, such as `ansible.builtin.apt` |
| **`become`** | Use `sudo` |
| **Template** | A file with `{{ variables }}` |
| **Handler** | A task that runs only when another task has changed something |

### Run it

```bash
ansible-playbook -i inventory.ini playbook.yml --syntax-check
ansible-playbook -i inventory.ini playbook.yml
```

Add `--ask-become-pass` if `sudo` needs a password.

```text
TASK [Install Node.js] *******************************
ok: [localhost]
TASK [Copy the app] **********************************
changed: [localhost] => (item=package.json)
changed: [localhost] => (item=server.js)
...
PLAY RECAP *******************************************
localhost : ok=10  changed=5  unreachable=0  failed=0
```

The numbers depend on what the machine already had. Run the same command again:

```text
localhost : ok=9   changed=0  unreachable=0  failed=0
```

`changed=0` is the important part. Ansible looked at everything, and there was nothing to do. The app was not restarted either, because no handler was called. In Bash, every one of these checks had to be written by hand.

### See changes first

Change one text in `files/server.js`:

```bash
ansible-playbook -i inventory.ini playbook.yml --check --diff
```

```text
TASK [Copy the app] **********************************
-    res.end("Hello from the DevOps app\n");
+    res.end("Hello from Ansible\n");
changed: [localhost] => (item=server.js)
```

`--check` changes nothing, like `terraform plan`. Run the playbook without it to apply the change:

```bash
ansible-playbook -i inventory.ini playbook.yml
curl http://localhost:3000
```

### Another value

```bash
ansible-playbook -i inventory.ini playbook.yml -e app_port=3100
curl http://localhost:3100/health
```

Only the service file changes, and the app restarts once.

## Terraform and Ansible together

```text
Terraform creates servers ──► their addresses go into the inventory ──► Ansible sets them up
```

For the servers of Unit 7, this is not needed. They contain only Docker, and a new server is quicker than repairing an old one.

## Good habits

- Use modules instead of `ansible.builtin.shell`. A shell command runs every time, and Ansible cannot know whether something has changed.
- Keep playbooks in Git.
- Encrypt secrets with `ansible-vault encrypt secrets.yml`, or read them from Parameter Store.
- Test with `--check --diff` before touching many servers. `--limit web1` runs on one server first.

## Common errors

| Error | Reason | Fix |
| --- | --- | --- |
| `Missing sudo password` | `sudo` asks for a password | `--ask-become-pass` |
| `UNREACHABLE` | SSH does not work | Test with plain `ssh` first |
| `mapping values are not allowed here` | YAML spaces, or a value with `: ` without quotes | Check the indentation, use quotes |
| `'app_nam' is undefined` | Spelling of a variable | Compare with `vars` |
| `Could not find or access 'server.js'` | The file is not in `files/` | Check the folder |

## Practice

1. Add a task that installs `curl` and `git` together.
2. Run the playbook, then stop the service by hand with `sudo systemctl stop hello-app`, and run it again. Which task shows `changed`?
3. Which tool fits: 1. create an S3 bucket, 2. change the time zone on 30 servers, 3. start an app with a database on a laptop?

<details>
<summary>Answers</summary>

1. The task:

```yaml
    - name: Install tools
      ansible.builtin.apt:
        name: [curl, git]
        state: present
```

2. `Start the service now and after a reboot`.
3. Terraform, Ansible, Docker Compose.

</details>

## Clean up

```bash
sudo systemctl disable --now hello-app
```

## Summary

- Terraform creates servers, and Ansible sets up what is inside.
- A playbook describes the wanted state, and a second run changes nothing.
- Handlers restart a service only when needed.
- With containers, much less configuration of servers is left to do.

**Next:** [Practice project](05-practice-project.md)
