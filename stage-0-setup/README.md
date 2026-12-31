# Stage 0 — setup

No attack here. This stage just gets the cluster and tooling to a known-good state that every later stage builds on.

## Host used for this experiment
- Fedora 45 Workstation, kernel 7.3.8-300.fc45, bare metal
- BTF present at `/sys/kernel/btf/vmlinux`
- 15 GiB RAM, 53 GB root disk
- `tetra probe` (after Tetragon is installed): `lsm: true`, `override_return: false`
  → enforcement in Stage 3 has to go through Tetragon's LSM-hook path, not the kprobe `Override` action.
- Active LSMs: `lockdown,capability,yama,selinux,bpf,landlock,ipe,ima,evm`

Run the same checks on your own machine before continuing:
```bash
uname -r
ls -lh /sys/kernel/btf/vmlinux
cat /sys/kernel/security/lsm
free -h; df -h /
```

## Why Kubernetes 1.36, not 1.37
k3s's latest default at the time was 1.37, but no stable Cilium release had been tested against it yet (Cilium 1.20 covers 1.33–1.36). Pinning to 1.36 avoids debugging version-mismatch issues that look like policy bugs.

## Install

```bash
# let pod/service traffic through firewalld instead of disabling it
sudo firewall-cmd --permanent --zone=trusted --add-source=10.42.0.0/16
sudo firewall-cmd --permanent --zone=trusted --add-source=10.43.0.0/16
sudo firewall-cmd --reload

# k3s, with its own CNI/kube-proxy/LB turned off so Cilium can take over
curl -sfL https://get.k3s.io | INSTALL_K3S_CHANNEL=v1.36 INSTALL_K3S_EXEC='--flannel-backend=none --disable-network-policy --disable=traefik --disable=servicelb --disable=metrics-server' sh -

mkdir -p ~/.kube
sudo install -m 600 -o $USER -g $(id -gn) /etc/rancher/k3s/k3s.yaml ~/.kube/config
echo 'export KUBECONFIG=$HOME/.kube/config' >> ~/.bashrc
source ~/.bashrc

# cilium CLI — see https://docs.cilium.io/en/stable/installation/k3s/
cilium install --version 1.20.6 --set=ipam.operator.clusterPoolIPv4PodCIDRList="10.42.0.0/16"
cilium hubble enable
cilium status --wait

# Tetragon
sudo dnf install -y helm
helm repo add cilium https://helm.cilium.io && helm repo update
helm install tetragon cilium/tetragon -n kube-system
kubectl rollout status -n kube-system ds/tetragon -w
```

## Verify

```bash
kubectl get nodes                                  # Ready
kubectl get pods -n kube-system                    # cilium, cilium-operator, hubble-relay, tetragon all Running
kubectl exec -n kube-system ds/tetragon -c tetragon -- tetra probe
```

Saved evidence in this folder: `cilium-status.txt`, `nodes.txt`, `tetra-probe.txt`, `versions.txt` (`helm list -n kube-system`).

## Result
A node with eBPF-based networking (Cilium) and eBPF-based observability/enforcement (Tetragon) installed, no policies active yet. Everything from here is additive: each later stage turns something on and shows what it stops.