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

Grafana's admin login comes from a secret that is not stored in this repo.
Create it once, **before** the first run (the playbook stops if it is missing):

```sh
kubectl create namespace monitoring
kubectl -n monitoring create secret generic grafana-admin \
  --from-literal=admin-user=admin --from-literal=admin-password='...'
```

Then install:

```sh
ansible-playbook playbooks/monitoring.yml
```

Grafana: http://192.168.68.111:30300. It only reads the secret when its
database is first created. To apply a changed password to an existing Grafana:

```sh
kubectl -n monitoring get secret grafana-admin -o jsonpath='{.data.admin-password}' | base64 -d \
  | kubectl -n monitoring exec -i deploy/kube-prometheus-stack-grafana -c grafana -- \
    grafana cli --homepath /usr/share/grafana admin reset-admin-password --password-from-stdin
```

## Install Github Actions Runner

Registers a self-hosted runner (labels `pi`, `arm64`) on the main node. Use a
**private** repo only — on a public repo, others' pull requests could run code
on the cluster. The registration token is fetched with `gh` (must be logged in).

```sh
ansible-playbook playbooks/ga-runner.yml -e runner_repo=OWNER/REPO
```
