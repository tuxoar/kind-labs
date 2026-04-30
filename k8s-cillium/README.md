# Kind + Cilium Cluster

A local 3-node Kubernetes cluster (1 control-plane + 2 workers) on [kind](https://kind.sigs.k8s.io/) using [Cilium](https://cilium.io/) as the CNI. **kube-proxy is fully replaced** by Cilium's eBPF datapath, and **Hubble + Hubble UI** are enabled for network observability.

## Prerequisites

Install the required tools (macOS via Homebrew):

```sh
brew install kind kubectl helm cilium-cli
brew install --cask docker
```

Then start Docker Desktop (or another Docker-compatible runtime such as OrbStack/colima) and verify it's running:

```sh
docker info
```

## 1. Create the kind cluster

The cluster is configured in `kind-config.yaml` with **2 worker nodes**, the default CNI disabled, and `kubeProxyMode: none` so kube-proxy is never installed in the first place.

```sh
kind create cluster --config kind-config.yaml
```

Right after creation the nodes will report `NotReady` — that's expected until a CNI is installed:

```sh
kubectl get nodes
```

## 2. Install Cilium (with kube-proxy replacement)

Cilium needs the API server endpoint up-front because there's no kube-proxy to translate the `kubernetes` Service VIP during bootstrap. We grab the control-plane container's IP on the `kind` Docker network and pass it via `k8sServiceHost`:

```sh
CONTROL_PLANE_IP=$(docker inspect cilium-lab-control-plane \
  -f '{{ .NetworkSettings.Networks.kind.IPAddress }}')

cilium install \
  --set kubeProxyReplacement=true \
  --set k8sServiceHost="${CONTROL_PLANE_IP}" \
  --set k8sServicePort=6443 \
  --set hostServices.enabled=true \
  --set externalIPs.enabled=true \
  --set nodePort.enabled=true \
  --set hostPort.enabled=true \
  --set image.pullPolicy=IfNotPresent \
  --set ipam.mode=kubernetes
```

`kubeProxyReplacement=true` tells Cilium to take over all kube-proxy duties (ClusterIP, NodePort, LoadBalancer, ExternalIPs, HostPort) using eBPF.

## 3. Enable Hubble + Hubble UI

```sh
cilium hubble enable --ui
```

## 4. Wait for everything to be ready

```sh
cilium status --wait
```

Expected output: Cilium / Operator / Envoy DaemonSet / Hubble Relay all `OK`, and `hubble-ui` deployment `1/1` available.

## 5. Verify

```sh
# All 3 nodes Ready
kubectl get nodes

# Cilium + Hubble + CoreDNS all Running, NO kube-proxy pods
kubectl get pods -n kube-system

# Confirm kube-proxy was replaced
kubectl get ds -n kube-system kube-proxy   # should error: NotFound
CILIUM_POD=$(kubectl get pod -n kube-system -l k8s-app=cilium \
  -o jsonpath='{.items[0].metadata.name}')
kubectl exec -n kube-system "$CILIUM_POD" -c cilium-agent -- \
  cilium-dbg status | grep KubeProxyReplacement
# -> KubeProxyReplacement:   True   ...

# Optional: full datapath connectivity tests
cilium connectivity test --test '!pod-to-world'
```

## 6. Open the Hubble UI

```sh
cilium hubble ui
```

This port-forwards `hubble-ui` and opens it in your browser. To use the `hubble` CLI directly:

```sh
cilium hubble port-forward &      # exposes Hubble Relay on :4245
hubble status
hubble observe
```

## 7. Smoke test

```sh
kubectl create deployment web --image=nginx --replicas=2
kubectl expose deployment web --port=80 --type=NodePort
kubectl run curl --rm -it --image=curlimages/curl --restart=Never -- \
  curl -s http://web.default.svc.cluster.local
```

## 8. Install the demo app

`charts/demo-app` is a small multi-tier Helm chart designed to produce realistic
service-to-service traffic so flows show up in Hubble. It deploys four tiers
into the `demo` namespace:

| Tier         | Workload   | Image                       | Role                                              |
| ------------ | ---------- | --------------------------- | ------------------------------------------------- |
| `frontend`   | Deployment | `nginx:1.27-alpine`         | NodePort service, proxies `/api/*` to the backend |
| `api`        | Deployment | `mccutchen/go-httpbin`      | ClusterIP backend behind the frontend             |
| `client`     | Deployment | `curlimages/curl`           | Traffic generator hitting the frontend in a loop  |
| `api-client` | Deployment | `curlimages/curl`           | Traffic generator hitting the api service directly |

Install (or upgrade) the chart:

```sh
helm upgrade --install demo-app ./charts/demo-app --namespace demo --create-namespace
```

Verify the deployments are up:

```sh
kubectl get deploy,svc -n demo
```

Hit the frontend through the NodePort. Because kind runs nodes as Docker
containers, port-forward instead of relying on the host port:

```sh
kubectl -n demo port-forward svc/frontend 8080:80
curl -s http://localhost:8080/
curl -s http://localhost:8080/api/uuid
```

Open Hubble UI (`cilium hubble ui`) and select the `demo` namespace — you
should see `client → frontend → api` flows alongside `api-client → api`
flows that bypass the frontend.

Uninstall:

```sh
helm uninstall demo-app -n demo
kubectl delete namespace demo
```

## Tear down

```sh
kind delete cluster --name cilium-lab
```

## Notes

- **`disableDefaultCNI: true`** in `kind-config.yaml` stops kind from installing kindnet so Cilium owns pod networking.
- **`kubeProxyMode: none`** skips installing kube-proxy entirely; combined with `--set kubeProxyReplacement=true` Cilium handles all service routing in eBPF.
- The `k8sServiceHost` flag points Cilium at the kind control-plane container's IP on the `kind` Docker network — required because there's no kube-proxy to translate the `kubernetes` Service VIP during bootstrap.
- If you change the cluster name in `kind-config.yaml`, update the `docker inspect` target accordingly (`<name>-control-plane`).
