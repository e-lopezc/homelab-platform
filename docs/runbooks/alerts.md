# Alert runbooks

## Dead-man: no heartbeat from the cluster (healthchecks.io)

**Means:** no Watchdog heartbeat for ~10 min. The cluster can't report its own
death, so this fires from outside when the host, a VM, or the monitoring stack is down.

**Check in order, stop at the first failure:**

| Check | If it fails |
|---|---|
| Home internet up? | ISP outage; cluster may be fine. Wait, confirm on healthchecks.io. |
| Proxmox host up, `qm list` all `running`? | Power on host (VMs have `onboot`) or `qm start <vmid>`. |
| `kubectl get nodes` | Any `NotReady` → `kubectl describe node <node>` (Conditions), then [Node procedure](#node-procedure). |
| `kubectl -n monitoring get pods -o wide` | Prometheus/Alertmanager not `Running` → `kubectl -n monitoring describe pod <pod>`, `kubectl -n monitoring logs <pod> -c <container>`. Alertmanager stays stuck on a dead node until it returns. |
| All pass | Delivery broken → `kubectl -n monitoring logs alertmanager-kube-prometheus-stack-alertmanager-0 -c alertmanager \| grep -i webhook`, then check the healthchecks.io dashboard. |

**Done when:** healthchecks.io is "up" and ntfy sends the recovery.

## KubeNodeNotReady

**Means:** a node has been `NotReady` for 15 min while the monitoring stack is
still up: the VM runs, but the node stopped reporting. A whole VM dying is
caught by the dead-man instead. Cordoned nodes don't fire, so drain before maintenance.

→ [Node procedure](#node-procedure)

## KubeletDown

**Means:** Prometheus has scraped **no** kubelet for 15 min. One node down doesn't
fire this (that's `KubeNodeNotReady`). All nodes down takes Prometheus with them
(that's the dead-man). So the nodes are usually fine and the scrape path is broken.

| Check | If it fails |
|---|---|
| `curl -k https://<server>:6443/ping` | No `pong` → it's an API outage (agents return `401`); follow [KubeAPIInstanceUnreachable](#kubeapiinstanceunreachable). |
| `kubectl get nodes` | Any `NotReady` → [Node procedure](#node-procedure). |
| Prometheus UI → Status → Targets, filter `kubelet` | Error text names the cause: `401/403` → scrape auth/RBAC; `x509` → kubelet serving cert; timeout → network path to `:10250`. |
| Last change: `flux get kustomizations`, k3s version on nodes | Started after a k3s upgrade or Flux change → revert that change. |

**Done when:** kubelet targets are `UP` and the alert resolves.

## KubeAPIInstanceUnreachable

**Means:** Prometheus can't reach the API server for 15 min. One server, so the
API is down: no `kubectl`, no Flux. Running pods keep running.

**On the server (`ssh ubuntu@<server>`), in order:**

| Check | If it fails |
|---|---|
| `systemctl status k3s` | Stopped → `journalctl -u k3s --since "30 min ago"` for the reason, then `sudo systemctl start k3s`. |
| `df -h /`, `free -m` | Disk or memory exhausted → [Node procedure](#node-procedure) rows 2–3. |
| VM not reachable at all | `qm status <vmid>` on the Proxmox host; `qm start <vmid>`. |

**After recovery:** Flux controllers, kube-state-metrics and cert-manager
crash-loop for up to ~6 min (they lost their leases). Expected; wait, don't restart them.
`KubeletDown` may also have fired: agents answer Prometheus `401` while the API is down.

**Done when:** `kubectl get nodes` works, `flux get kustomizations` all `Ready`.

## KubeAPIDown

**Means:** the API server target is **gone** from Prometheus discovery, not
just down (a real outage fires `KubeAPIInstanceUnreachable` instead; tested).
Usually the scrape config broke.

| Check | If it fails |
|---|---|
| `kubectl get endpoints kubernetes -n default` | Empty → API server problem, see above. |
| Prometheus UI → Status → Targets, filter `apiserver` | Missing → check the last Flux change to kube-prometheus-stack values; revert. |

## Config broke after a merge

Covers `PrometheusBadConfig`, `AlertmanagerFailedReload` (10 min) and
`PrometheusRuleFailures` (15 min).

**Means:** Prometheus or Alertmanager rejected new config, or a rule errors on
every evaluation. Nothing is down: both keep running on the **last good config**.
It still pages because the change you merged isn't active (a new rule or route
isn't protecting you), and a pod restart won't start with a bad config at all.

| Check | If it fails |
|---|---|
| `flux get hr -n monitoring`, `git log --oneline -5 origin/main -- platform/` | A merge shortly before the alert started → that's the suspect. |
| `kubectl -n monitoring logs <pod> -c prometheus` (or `-c alertmanager`) `\| grep -iE 'error\|fail' \| tail` | The error names the bad field or file. |
| Prometheus UI → Status → Rule health | `PrometheusRuleFailures`: the failing rule shows its error. Can start without a merge, when new data breaks a query (for example, many-to-many matching). |

**Fix:** `git revert` the merge and open a PR. Don't edit live config; Flux puts it back.

**Quiet path (no alert fires):** the Prometheus Operator validates config before
it reaches the pods, so a bad rule or route is often rejected earlier. Check
`flux get hr -n monitoring` (not `Ready`) and `kubectl -n monitoring describe
alertmanager,prometheus` (`Reconciled=False`, with the reason).

**Done when:** the alert resolves and the merged change appears in Prometheus
UI → Status → Configuration (or Alertmanager UI → Status).

## Node procedure

Used by the dead-man entry and `KubeNodeNotReady`: the VM is running but the
node isn't reporting. Service is `k3s` on the server, `k3s-agent` on agents.

**On the node (`ssh ubuntu@<node>`), in order:**

| Check | If it fails |
|---|---|
| `systemctl status k3s-agent` | Stopped or crash-looping → `journalctl -u k3s-agent --since "30 min ago"` for the reason. Don't restart yet. |
| `df -h /` | Disk full → `sudo du -xh -d1 /var/lib/rancher/k3s \| sort -h` (PVCs live under `storage/`, images under `agent/`). |
| `free -m`, `journalctl -k \| grep -i oom` | Memory exhausted → the OOM line names the process; check its pod's limits. |
| `curl -k https://<server>:6443/ping` | No `pong` → API server unreachable; if the server is down, `KubeAPIDown` fires too. |

**Fix:** clear the cause, then `sudo systemctl restart k3s-agent`.
No cause found → `sudo reboot` the VM.

**Done when:** `kubectl get nodes` shows `Ready` and the alert resolves.
