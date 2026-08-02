---
name: deploy-on-your-own-vm
description: >-
  End-to-end journey for taking an application from a developer's machine to a
  rented VM the user controls — either plain Docker Compose or single-node
  Kubernetes — using the BPI toolchain: `machine` (create the VM),
  machine-provisioning scripts (configure it), and `stack` (deploy the app).
  Use when the user wants their working system hosted on their own server:
  "put this on a VM", "make it public without a PaaS", "run this on Kubernetes
  on my own machine", "self-host this". This skill covers the sequencing and
  handoffs between the tools; each tool's own skill covers its details.
---

# Deploy on your own VM

Three tools, one pipeline. Each stage produces artifacts the next consumes:

| Stage | Tool | Consumes | Produces |
| --- | --- | --- | --- |
| Package the app | `stack` (bozemanpass/stack) | the project source | a stack: `stack.yml` + composefile(s), images buildable with one command |
| Create the VM | `machine` (stirlingbridge/machine) | provider API token, ssh key name, a machine type in `~/.machine/config.yml` | a running VM: IP address, DNS A record (`$MACHINE_FQDN`), ssh access as the configured user |
| Configure the VM | machine-provisioning scripts (stirlingbridge/machine-provisioning), run by cloud-init at first boot | `script-args` in the machine type | container runtime + `stack` installed; for k8s: a k3s cluster satisfying stack's cluster contract; readiness endpoint on port 4242 |
| Deploy the app | `stack` on the VM (compose) or from the workstation (k8s) | compose: the stack repo; k8s: kubeconfig + image registry + FQDN | the running, publicly reachable application |

Two rules before anything else:

- **Creating a VM costs the user money.** Confirm machine size and provider
  before running `machine create`, and never create resources speculatively.
- **Checkpoints are mandatory.** Each stage below ends with a verification;
  do not start the next stage until it passes. Failures surface one tool
  downstream of their cause, so skipping a checkpoint buys confusing errors.

## Choose the target first

- **Compose on the VM** — the default. One application, one server, no cluster
  concepts. Right for almost everyone asking "make my app public".
- **Single-node k8s (k3s) on the VM** — choose only when the user needs what it
  buys: several applications sharing the machine, per-application HTTPS issued
  automatically at deploy time, or a platform they will grow.

## Stage 0 — Package the app as a stack

Follow the `deploy-with-stack` skill (bozemanpass/stack). Checkpoint: the stack
deploys and serves requests locally with `--deploy-to compose`. Do not attempt
remote deployment of a stack that has never run locally.

## Stage 1 — Define the machine type

Author the machine type in `~/.machine/config.yml` (details: the machine and
machine-provisioning skills). Scripts compose via `combine.sh`; keep secrets out
of the file with `${VAR}` substitution. For a compose host:

```yaml
machines:
  app-host:
    new-user-name: deploy
    script-dir: /opt/bpi
    script-url: https://raw.githubusercontent.com/stirlingbridge/machine-provisioning/refs/heads/main/scripts/combine.sh
    script-path: /opt/bpi/combine.sh
    script-args:
      - health.sh
      - docker.sh
      - stack.sh
```

For a k8s host, replace `docker.sh` with (podman example; one runtime only):

```yaml
      - podman.sh
      - stack.sh
      - k3s-node.sh -y --letsencrypt-email ${LETSENCRYPT_EMAIL} --image-registry ${REGISTRY_HOST} --image-registry-username ${REGISTRY_USER} --image-registry-password ${REGISTRY_PASSWORD}
```

`-y` is required — provisioning is unattended. A `dns-zone` in the provider
section is what makes `$MACHINE_FQDN` exist; the k8s path needs it.

Checkpoint: `machine types` lists the new type.

## Stage 2 — Create the VM

```bash
machine create --name myapp-host --type app-host
```

This boots the VM, creates the DNS A record, and runs the provisioning scripts
via cloud-init. Provisioning continues for several minutes after create returns.

Checkpoint — poll the health endpoint until provisioning finishes:

```bash
curl -s http://myapp-host.<dns-zone>:4242/cgi-bin/cloud-init-status
# proceed on {"status": "UP"}; investigate on "ERROR" (ssh in, read
# /var/log/cloud-init-output.log); keep waiting on "INITIALIZING"
```

## Stage 3a — Deploy (compose target)

Deployment runs *on the VM*: ssh in as the configured user, fetch the stack's
repo, and run the same build/init/deploy/start sequence that worked locally
(the `deploy-with-stack` skill), with the ports/proxy setup for a public host.

Checkpoint: the app answers on the public hostname from *outside* the VM.

## Stage 3b — Deploy (k8s target)

Deployment runs *from the workstation*, against the cluster.

1. **Fetch the kubeconfig** — the handoff everyone fumbles. k3s leaves it at
   `/etc/rancher/k3s/k3s.yaml` on the VM, addressed to `127.0.0.1`:

   ```bash
   ssh deploy@myapp-host.<dns-zone> sudo cat /etc/rancher/k3s/k3s.yaml > ./kubeconfig.yml
   sed -i 's/127.0.0.1/myapp-host.<dns-zone>/' ./kubeconfig.yml
   chmod 600 ./kubeconfig.yml
   ```

   The FQDN works because `k3s-node.sh` includes `$MACHINE_FQDN` in the API
   server certificate. Checkpoint: `kubectl --kubeconfig ./kubeconfig.yml get
   gateway -A` shows `stack-gateway` — proof the cluster contract is in place.

2. **Deploy with stack**, supplying the artifacts from stages 1–2:

   ```bash
   stack init --stack <stack> --output k8s-spec.yml \
     --deploy-to k8s \
     --kube-config ./kubeconfig.yml \
     --image-registry <registry-host>/<org> \
     --http-proxy-fqdn myapp.<dns-zone> \
     --http-proxy-target <service>:<port>
   stack deploy --spec-file k8s-spec.yml --deployment-dir ./myapp-k8s
   stack manage --dir ./myapp-k8s push-images
   stack manage --dir ./myapp-k8s start
   ```

   The registry must be the same one whose credentials were given to
   `k3s-node.sh` in stage 1 — that is how the cluster pulls what you push.
   stack attaches the app's HTTPRoute to `stack-gateway` and adds its HTTPS
   listener; cert-manager obtains the certificate over HTTP-01.

Checkpoint: `https://myapp.<dns-zone>` answers with a valid certificate from
outside. Certificates take a minute or two after start; `kubectl get
certificate -A` shows progress.

## Cluster contract note

A cluster built by `k3s-node.sh` already satisfies everything stack's HTTPS
deployment expects (Gateway named `stack-gateway`, cert-manager with Gateway
API support, ClusterIssuers). If the cluster came from anywhere else, verify
that contract first — see stack's docs/gateway-api.md — instead of assuming.

## Teardown

`machine destroy <id>` (it asks for confirmation and removes the DNS records).
Confirm with the user first: the VM and all data on it are destroyed.
