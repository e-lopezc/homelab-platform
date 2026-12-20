# Alert runbooks

One entry per paging alert. Every entry: **Impact**, checks in order (stop at the
first failure), **Done when**. Design reasoning lives in the ADRs, not here.

| Alert | Entry |
|---|---|
| No heartbeat (healthchecks.io) | [Dead-man](#dead-man) |
| `KubeNodeNotReady` | [KubeNodeNotReady](#kubenodenotready) |
| `KubeletDown` | [KubeletDown](#kubeletdown) |
| `KubeAPIInstanceUnreachable` | [KubeAPIInstanceUnreachable](#kubeapiinstanceunreachable) |
| `KubeAPIDown` | [KubeAPIDown](#kubeapidown) |
| `PrometheusBadConfig`, `AlertmanagerFailedReload`, `PrometheusRuleFailures` | [Config broke after a merge](#config-broke-after-a-merge) |
| `NodeFilesystemSpaceFillingUp`, `NodeFilesystemAlmostOutOfSpace` | [Disk critical](#disk-critical) |

**Placeholders:** `<server>`, `<node>`: `kubectl get nodes -o wide`, or the local
Ansible inventory when the API is down. `<vmid>`: `qm list` on the Proxmox host.
`<pod>`: `kubectl -n monitoring get pods`.

## Dead-man

**Impact:** no Watchdog heartbeat for ~10 min. The host, a VM, or the monitoring
stack is down, and the cluster can't alert you about it.

| Check | If it fails |
|---|---|
| Home internet up? | ISP outage; the cluster may be fine. Wait, confirm on healthchecks.io. |
| `qm list` on the Proxmox host: all `running`? | Host off → power it on (VMs auto-start). One VM stopped → `qm start <vmid>`. |
| `kubectl get nodes` | Any `NotReady` → [Node procedure](#node-procedure). |
| `kubectl -n monitoring get pods -o wide` | Prometheus or Alertmanager not `Running` → `kubectl -n monitoring describe pod <pod>`. |
| All pass | Delivery broken → `kubectl -n monitoring logs alertmanager-kube-prometheus-stack-alertmanager-0 -c alertmanager \| grep -i webhook`. |

**Done when:** healthchecks.io shows "up" and ntfy sends the recovery.

## KubeNodeNotReady

**Impact:** one node has been `NotReady` for 15 min. Its pods are stuck or
rescheduling. (Cordoned nodes don't fire: drain before maintenance.)

→ [Node procedure](#node-procedure)

## KubeletDown

**Impact:** Prometheus can't scrape **any** kubelet for 15 min, so node and pod
metrics are missing. Usually the nodes are fine and the scrape path is broken.

| Check | If it fails |
|---|---|
| `curl -k https://<server>:6443/ping` | No `pong` → API outage → [KubeAPIInstanceUnreachable](#kubeapiinstanceunreachable). |
| `kubectl get nodes` | Any `NotReady` → [Node procedure](#node-procedure). |
| Prometheus UI → Status → Targets, filter `kubelet` | `401/403` → scrape auth. `x509` → kubelet cert. Timeout → network to `:10250`. |
| `flux get kustomizations`, k3s version on nodes | Started after a k3s upgrade or a merge → revert it. |

**Done when:** kubelet targets are `UP` and the alert resolves.

## KubeAPIInstanceUnreachable

**Impact:** the API server has been down for 15 min. No `kubectl`, no Flux.
Running pods keep running.

On the server (`ssh ubuntu@<server>`):

| Check | If it fails |
|---|---|
| `systemctl status k3s` | Stopped → `journalctl -u k3s --since "30 min ago"`, then `sudo systemctl start k3s`. |
| `df -h /`, `free -m` | Disk or memory full → [Node procedure](#node-procedure), disk and memory checks. |
| SSH fails | `qm status <vmid>` on the Proxmox host → `qm start <vmid>`. |

**After recovery:** Flux, kube-state-metrics and cert-manager crash-loop for up
to ~6 min. Expected: wait, don't restart them. `KubeletDown` may also have fired.

**Done when:** `kubectl get nodes` works and `flux get kustomizations` are all `Ready`.

## KubeAPIDown

**Impact:** the API server target has vanished from Prometheus, so API outages
can't be detected. The API itself is usually fine; the scrape config broke.

| Check | If it fails |
|---|---|
| `kubectl get endpoints kubernetes -n default` | Empty → real API problem → [KubeAPIInstanceUnreachable](#kubeapiinstanceunreachable). |
| Prometheus UI → Status → Targets, filter `apiserver` | Missing → revert the last merge to kube-prometheus-stack values. |

**Done when:** the `apiserver` target is `UP` and the alert resolves.

## Config broke after a merge

**Impact:** your last change isn't live; monitoring runs on the previous config.
A Prometheus or Alertmanager restart will fail until this is fixed.

| Check | If it fails |
|---|---|
| `git log --oneline -5 origin/main -- platform/` | Merge just before the alert → `git revert` it, open a PR. Don't edit live config: Flux puts it back. |
| `kubectl -n monitoring logs <pod> -c prometheus \| grep -iE 'error\|fail'` | The error names the bad field. Use `-c alertmanager` for Alertmanager. |
| Prometheus UI → Status → Rule health | `PrometheusRuleFailures` only: the failing rule shows its error. |

**Done when:** the alert resolves.

## Disk critical

**Impact:** a node's disk is nearly full. Below 10% free the kubelet starts
evicting pods; at 0%, Prometheus or Loki stop writing.

Find the node from the alert's `instance` label, then
`kubectl get nodes -L homelab.local/observability` shows what it holds.
On the node (`ssh ubuntu@<node>`):

| Check | If it fails |
|---|---|
| `sudo du -sh /var/lib/rancher/k3s/storage/*` | Prometheus big (`metrics` node) → it should cap itself at `retentionSize`; check `prometheus` logs for compaction errors. Loki big (`logs` node) → a log flood (no size cap); find the noisy namespace in Grafana → Explore. |
| `sudo du -xh -d1 /var/lib/rancher/k3s \| sort -h` | Images big → `sudo k3s crictl rmi --prune`. |
| `journalctl --disk-usage` | Journal big → `sudo journalctl --vacuum-size=500M`. |

**Don't** delete files inside a volume's directory: Prometheus and Loki can corrupt.

**Done when:** free space is above 15% and the alert resolves.

## Node procedure

**Used by:** Dead-man and `KubeNodeNotReady`: the VM runs, but the node isn't
reporting. The service is `k3s` on the server and `k3s-agent` on agents.

On the node (`ssh ubuntu@<node>`):

| Check | If it fails |
|---|---|
| `systemctl status k3s-agent` | Stopped or crash-looping → `journalctl -u k3s-agent --since "30 min ago"`. Don't restart yet. |
| `df -h /` | Disk full → [Disk critical](#disk-critical). |
| `free -m`, `journalctl -k \| grep -i oom` | Memory full → the OOM line names the process; check its pod's limits. |
| `curl -k https://<server>:6443/ping` | No `pong` → [KubeAPIInstanceUnreachable](#kubeapiinstanceunreachable). |

**Fix:** clear the cause, then `sudo systemctl restart k3s-agent`. No cause found → `sudo reboot`.

**Done when:** `kubectl get nodes` shows `Ready` and the alert resolves.
