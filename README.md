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

## Install Helm on main machine

```sh
ansible-playbook playbooks/helm.yml
```

Then on the Pi: `sudo helm list -A` (the k3s kubeconfig is root-only).

## Install Prometheus and Grafana

Installs kube-prometheus-stack on the main node through k3s's built-in Helm
controller. Alertmanager is off; Prometheus keeps 15 days / 20 GB of metrics.

Chart version and values live in `manifests/kube-prometheus-stack.yaml` — edit
that file and re-run the playbook to change them.

```sh
ansible-playbook playbooks/monitoring.yml
```

Grafana: http://192.168.68.111:30300 (user `admin`). Get the generated password with:

```sh
kubectl -n monitoring get secret kube-prometheus-stack-grafana -o jsonpath='{.data.admin-password}' | base64 -d; echo
```

## Install Github Actions Runner

Registers a self-hosted runner (labels `pi`, `arm64`) on the main node. Use a
**private** repo only — on a public repo, others' pull requests could run code
on the cluster. The registration token is fetched with `gh` (must be logged in).

```sh
ansible-playbook playbooks/ga-runner.yml -e runner_repo=OWNER/REPO
```
