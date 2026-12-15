# Running on Kubernetes (minikube)

The same two containers as Docker Compose (FastAPI API + PostgreSQL), now running on a local
Kubernetes cluster.

```
                         namespace: task-app
  ┌────────────────────────────────────────────────────────────────────┐
  │                                                                    │
  │   Service task-api (NodePort 30080)       Service postgres (5432)  │
  │        │                                         │                 │
  │        ├──────────────┐                          │                 │
  │        ▼              ▼                          ▼                 │
  │  ┌───────────┐  ┌───────────┐  postgres:5432 ┌────────────┐        │
  │  │ task-api  │  │ task-api  │ ─────────────▶ │ postgres-0 │──▶ PVC │
  │  │  Pod #1   │  │  Pod #2   │                │    Pod     │  (1Gi) │
  │  └───────────┘  └───────────┘                └────────────┘        │
  │     Deployment (replicas: 2)                    StatefulSet         │
  │                                                                    │
  │   ConfigMap app-config  +  Secret postgres-secret  → env variables │
  └────────────────────────────────────────────────────────────────────┘
```

## Files

| File                         | Kubernetes object(s)            | Replaces (Docker Compose)        |
|------------------------------|---------------------------------|----------------------------------|
| `00-namespace.yaml`          | Namespace                       | Compose project name             |
| `01-configmap.yaml`          | ConfigMap                       | non-secret lines of `.env`       |
| `02-secret.yaml.example`     | Secret (template)               | password in `.env`               |
| `10-postgres.yaml`           | Service + StatefulSet + PVC     | `db` service + `postgres_data` volume |
| `20-api.yaml`                | Deployment + Service            | `api` service + `ports:`         |

The number prefixes make `kubectl apply -f k8s/` create the files in order (namespace first).

## Requirements

- Docker
- [minikube](https://minikube.sigs.k8s.io/docs/start/) (`brew install minikube`)
- kubectl (comes with Docker Desktop, or `brew install kubectl`)

## Run it

```bash
# 1. Start a local cluster
minikube start --driver=docker --cpus=2 --memory=3072

# 2. Build the API image *inside* minikube, so the cluster can use it without a registry
minikube image build -t fastapi-postgres-app:1.0 .

# 3. Create your secret (set your own password in the copied file)
cp k8s/02-secret.yaml.example k8s/02-secret.yaml

# 4. Create everything
kubectl apply -f k8s/

# 5. Watch the Pods start (Ctrl+C to stop watching)
kubectl get pods -n task-app -w
```

Wait until all three Pods show `READY 1/1` and `STATUS Running`.

## Open the API

On macOS (and Windows) with the docker driver, the node's ports are not directly reachable, so use one of these:

```bash
# Option A: port-forward (works on any cluster)
kubectl port-forward -n task-app service/task-api 8000:80
# → http://localhost:8000/docs

# Option B: let minikube open a tunnel and print the URL
minikube service task-api -n task-app --url
```

## Experiments to try

**1. Load balancing between Pods.** The `/` endpoint returns the Pod name:
```bash
kubectl run curl --rm -i --image=curlimages/curl -n task-app --restart=Never --quiet -- \
  sh -c 'sleep 2; for i in $(seq 1 10); do curl -s http://task-api/ | grep -o "task-api-[a-z0-9-]*"; done' \
  | sort | uniq -c
```
You'll see the 10 requests split across both Pods, e.g. `3 task-api-...-8frb6` / `7 task-api-...-d8pnt`.
(`kubectl port-forward` sticks to one Pod, so test from inside the cluster.)

**2. Self-healing.** Delete an API Pod and watch Kubernetes replace it:
```bash
kubectl get pods -n task-app
kubectl delete pod <one-task-api-pod-name> -n task-app
kubectl get pods -n task-app -w
```

**3. Scaling.**
```bash
kubectl scale deployment task-api -n task-app --replicas=4
kubectl get pods -n task-app
```

**4. Data survives the database Pod being deleted.** Create a task, then:
```bash
kubectl delete pod postgres-0 -n task-app   # StatefulSet recreates it with the same disk
curl localhost:8000/tasks                   # (re-run port-forward if it dropped) - task is still there
```

**5. Readiness probes.** Scale the database to zero and watch the API Pods go `0/1` (not ready):
```bash
kubectl scale statefulset postgres -n task-app --replicas=0
kubectl get pods -n task-app -w
kubectl scale statefulset postgres -n task-app --replicas=1   # back to normal
```

## Useful commands

```bash
kubectl get all -n task-app                     # everything in the namespace
kubectl describe pod <pod-name> -n task-app     # details + events (first stop when debugging)
kubectl logs -f deployment/task-api -n task-app # API logs
kubectl exec -it postgres-0 -n task-app -- psql -U postgres -d appdb
kubectl get pvc -n task-app                     # persistent disks
minikube dashboard                              # web UI
```

## Updating the app after a code change

```bash
minikube image build -t fastapi-postgres-app:1.1 .
kubectl set image deployment/task-api api=fastapi-postgres-app:1.1 -n task-app
kubectl rollout status deployment/task-api -n task-app   # rolling update, zero downtime
```

## Clean up

```bash
kubectl delete namespace task-app   # deletes every object above, including the database disk
minikube stop                       # stop the cluster (minikube delete removes it completely)
```
