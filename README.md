# raspberry-pi-cluster


## Install Ansible

```
brew install ansible
```

## Ping all

```sh
ansible cluster -m ping
```


## Install K3s on all Pis

Enables the memory cgroup (reboots if needed), installs the k3s server on `main`
and joins `workers` as agents. Node names come from the inventory, so hostnames
don't need to be unique. `-K` prompts for the sudo password.

```sh
ansible-playbook playbooks/k3s.yml -K
```


## Verify the running k3s nodes

```sh
ansible pi-main -b -a "k3s kubectl get nodes"
```

## Install Github Actions Runner

```sh
ansible-playbook playbooks/ga-runner.yml -e runner_token={TOKEN}
```
