# Day 2 notes — Kubernetes: ClaimDesk on a cluster

These notes cover the Kubernetes half of `days/day-01/task.md` (deploying ClaimDesk to the cluster, and breaking it on purpose). The Docker half — image size and run user — is in `days/day-01/notes.md`.

*All names and outputs below are from my own cluster: an EKS cluster on AWS with 3 nodes (Amazon Linux 2023, Kubernetes `v1.37.3-eks`).*

## 1. What I deployed (the three files in `k8s/`)

| File | What it creates | Why |
|---|---|---|
| `config.yaml` | a **ConfigMap** (`claimdesk-config`, has `APP_ENV`) and a **Secret** (`claimdesk-secret`, has the DB password and `DATABASE_URL`) | Settings come from outside the image, so one image works in dev and prod |
| `postgres.yaml` | a Deployment (1 copy of `postgres:16-alpine`) + a Service named `postgres` | The database. Its data lives in an `emptyDir` volume — more on that in section 5 |
| `app.yaml` | a Deployment (`replicas: 2`) + a Service named `claimdesk` (port 80 → container port 8000) | Two copies of the app behind one fixed address, so one can fail while the other serves |

Things that clicked for me:

- A **Pod** is one running container (plus its storage). A **Deployment** keeps N copies of a pod running; if one dies it starts a new one. A **Service** gives the pods one fixed name/address and spreads requests across them.
- The app pod finds the database by the Service name `postgres` — that is the host in `DATABASE_URL: postgresql://claims:CHANGE_ME@postgres:5432/claims`. Kubernetes DNS turns that name into the current database pod's IP.
- The app reads `APP_ENV` from the ConfigMap and `DATABASE_URL` from the Secret with `configMapKeyRef` / `secretKeyRef` in `app.yaml` — nothing is baked into the image.

## 2. The three TODOs I filled in

1. **TODO 1 — `config.yaml`:** chose a database password (letters and numbers only) and put it in **both** `CHANGE_ME` spots. They must match, or the app cannot log in to Postgres. Symbols like `@` or `:` would break the `DATABASE_URL`.
2. **TODO 2 — `app.yaml`:** set `replicas: 2`.
3. **TODO 3 — `app.yaml`:** put my own registry address into the image line, so the cluster pulls **my** Day 1 image from ECR:
   ```
   image: 285690118078.dkr.ecr.us-east-2.amazonaws.com/dev/claimdesk:day1
   ```
   Checked nothing was left over (this printed nothing):
   ```
   grep -rn "CHANGE_ME\|YOUR_PROJECT_ID" k8s/
   ```

## 3. Deploy and verify

Settings and database first, then the app (the app needs the Secret and the `postgres` Service to exist before it can start):

```
$ kubectl apply -f k8s/config.yaml -f k8s/postgres.yaml
$ kubectl apply -f k8s/app.yaml
$ kubectl get pods -o wide
```

The cluster: 3 nodes, all `Ready` (`kubectl get nodes -o wide`, trimmed):

```
NAME                                           STATUS   VERSION
ip-192-168-55-88.us-east-2.compute.internal    Ready    v1.37.3-eks-ea69a9e
ip-192-168-57-136.us-east-2.compute.internal   Ready    v1.37.3-eks-ea69a9e
ip-192-168-8-56.us-east-2.compute.internal     Ready    v1.37.3-eks-ea69a9e
```

**Before deleting anything** (all 3 pods `Running`, spread over the nodes — note the NODE column):

```
NAME                         READY   STATUS    RESTARTS   AGE    IP               NODE
claimdesk-646f94c65d-jc92r   1/1     Running   0          95m    192.168.58.61    ip-192-168-55-88.us-east-2.compute.internal
claimdesk-646f94c65d-pj2nw   1/1     Running   0          133m   192.168.43.214   ip-192-168-57-136.us-east-2.compute.internal
postgres-5b8785d7fd-99f48    1/1     Running   0          133m   192.168.59.74    ip-192-168-55-88.us-east-2.compute.internal
```

And the Services (`kubectl get svc`):

```
NAME        TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)    AGE
claimdesk   ClusterIP   10.100.15.86   <none>        80/TCP     133m
postgres    ClusterIP   10.100.18.32   <none>        5432/TCP   133m
```

Both Services are type `ClusterIP` with **no external IP** — they are reachable only from inside the cluster. That is exactly why the task uses `port-forward` to reach the app from my VM; a public door (LoadBalancer / Ingress) comes later in the program.

## 4. Talk to the app through port-forward

```
$ kubectl port-forward svc/claimdesk 8080:80
```

This keeps running in the first SSH window — it is a **process, not a one-shot command**, so leave that window alone (Ctrl + C kills it). It forwards my `localhost:8080` to port 80 of the `claimdesk` Service, which sends it to port 8000 on one of the app pods. In a second SSH window:

```
$ python3 scripts/seed.py http://localhost:8080
$ curl -s localhost:8080/claims
```

`GET /claims` returned the **4 sample claims**. `/info` also shows *which* of the 2 app pods answered (`host` = pod name) — handy proof that the Service load-balances.

**Gotcha I hit:** my first curls printed nothing at all. Cause: I had pressed Ctrl + C in the port-forward window, so the tunnel was not running — and `curl -s` is silent, it does not even print the usual `Couldn't connect to server`. Fix: start the tunnel again and keep that window open.

## 5. Break it on purpose

**Before** (right before the drill):

```
NAME                         READY   STATUS    RESTARTS   AGE    IP               NODE
claimdesk-646f94c65d-jc92r   1/1     Running   0          100m   192.168.58.61    ip-192-168-55-88.us-east-2.compute.internal
claimdesk-646f94c65d-pj2nw   1/1     Running   0          139m   192.168.43.214   ip-192-168-57-136.us-east-2.compute.internal
postgres-5b8785d7fd-99f48    1/1     Running   0          139m   192.168.59.74    ip-192-168-55-88.us-east-2.compute.internal
```

**Deleted one app pod** (name from the list above):

```
$ kubectl delete pod claimdesk-646f94c65d-jc92r
$ kubectl get pods -o wide
```

**After** — I caught the replacement 13 seconds in:

```
NAME                         READY   STATUS              RESTARTS   AGE    IP               NODE
claimdesk-646f94c65d-7zkqg   0/1     ContainerCreating   0          13s    <none>           ip-192-168-55-88.us-east-2.compute.internal
claimdesk-646f94c65d-pj2nw   1/1     Running             0          139m   192.168.43.214   ip-192-168-57-136.us-east-2.compute.internal
postgres-5b8785d7fd-99f48    1/1     Running             0          139m   192.168.59.74    ip-192-168-55-88.us-east-2.compute.internal
```

**What happened (one sentence):** nobody restarted anything — the Deployment's ReplicaSet noticed the missing pod and started a replacement (`7zkqg`) on its own; at 13s it was still `ContainerCreating` with no IP yet, on the node the scheduler picked (this time the same node as the deleted pod). My "before" output even shows an earlier self-heal: the two app pods had different ages (`100m` vs `139m`), so `jc92r` was itself a replacement from a delete that happened before I started taking notes.

**Then deleted the Postgres pod** the same way:

```
$ kubectl delete pod postgres-5b8785d7fd-99f48
$ kubectl get pods -o wide
```

```
NAME                         READY   STATUS              RESTARTS      AGE    IP               NODE
claimdesk-646f94c65d-7zkqg   0/1     Error               2 (26s ago)   60s    192.168.58.61    ip-192-168-55-88.us-east-2.compute.internal
claimdesk-646f94c65d-pj2nw   1/1     Running             0             140m   192.168.43.214   ip-192-168-57-136.us-east-2.compute.internal
postgres-5b8785d7fd-6mqbh    0/1     ContainerCreating   0             32s    <none>           ip-192-168-55-88.us-east-2.compute.internal
```

Two more things this table shows:

- Postgres was replaced too (`6mqbh`) — self-healing does not care whether the pod is the app or the database.
- The brand-new app pod (`7zkqg`) went into `Error` with restarts climbing: it sets up the database tables at startup, and with Postgres down it cannot finish starting, so Kubernetes keeps retrying it. The older pod (`pj2nw`) stayed `Running` — it had already started; its requests would just fail until the database came back.

**Reading the claims while this was going on:** I first saw this in the Day 1 drill — after deleting the Postgres pod and re-running the tunnel, `GET /claims` printed `[]`: **all 4 claims were gone.** In today's re-run my curls printed nothing, because my tunnel was not running at the time (the Ctrl + C gotcha from section 4), so I could not recapture that output — but nothing about the cause had changed.

**Why the claims disappeared:** `postgres.yaml` mounts the database directory on an `emptyDir` volume, and `emptyDir` storage lives and dies with the pod. The Deployment did its job — it restarted the postgres pod exactly like it replaced the app pod — but the new pod started with an empty disk, and the app's `init_db()` recreated empty tables. The data was in the pod, not somewhere the new pod could find it.

**The fix coming up:** the comments in `postgres.yaml` say this is on purpose, and Days 2 and 4 fix it with proper storage (persistent volumes / a managed database) and proper secret handling.

## 6. Answers to the graded questions (the two Kubernetes ones)

- **`kubectl get pods -o wide` before and after deleting one app pod, and what happened:** see section 5 for both outputs. The deleted pod was replaced automatically with a new pod (`7zkqg`, caught mid-creation in `ContainerCreating`) because the Deployment's ReplicaSet keeps `replicas: 2` alive; the scheduler chose the node (in my run, the same node as the deleted pod — but it could pick any node, and the NODE column is where you check).
- **What happened to the claims when I deleted the Postgres pod, and why:** all 4 claims were lost — `GET /claims` returned `[]`. Postgres kept its data in an `emptyDir` volume, which is deleted together with the pod, so the restarted database came back empty and the app recreated empty tables. This gets fixed on Days 2 and 4.

## 7. Done when (Kubernetes items from the task)

- [x] `kubectl get pods` shows 2 app pods and 1 Postgres pod running
- [x] `GET /claims` through port-forward returns the 4 sample claims
- [x] A deleted app pod is replaced without me doing anything
- [x] These notes explain what happened to the claims when Postgres was deleted

## 8. New words I can now explain

- **Pod** — one running container on the cluster.
- **Deployment** — "keep N copies of this pod running"; replaces dead pods automatically.
- **ReplicaSet** — the part of a Deployment that actually counts and replaces pods.
- **Service** — one fixed name/address in front of a set of pods (found by label, e.g. `app: claimdesk`).
- **ConfigMap / Secret** — configuration (plain / sensitive) injected into pods as environment variables.
- **`emptyDir`** — scratch storage that is deleted with the pod; fine for nothing you care about.
- **`kubectl port-forward`** — a temporary tunnel from my laptop to a pod, for testing; not how real users reach the app.
- **Self-healing** — the cluster notices a pod died and replaces it, no human needed.
