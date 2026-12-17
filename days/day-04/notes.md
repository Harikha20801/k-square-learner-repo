# Day 4 notes — Kubernetes application lifecycle: v1 → v2 → back

These notes cover the Day 4 assignment: build and publish two versions of ClaimDesk (`v1`, `v2`), deploy `v1` on the class kubeadm cluster, then watch Kubernetes do a rolling update, a rollback, manual scaling and self-healing — with the same app, same data, same Service the whole day.

*All names/outputs are from my own cluster: EC2 `kmaster` (control-plane) + `kworker`, Kubernetes `v1.36.8`, created with `kubeadm-scripts`.*

## 0. The plumbing that was already there

Today's cluster came with three class-provided objects, and understanding them made every task predictable:

| Object | File | What it is |
|---|---|---|
| Deployment `postgres` + Service `postgres` (ClusterIP 5432) | `postgres.yaml` | the database, credentials in Secret `postgres-secret` (user `postgres`, db `claimdesk`) |
| Service `claim-service` (NodePort **30080**, 80→8000) | `claimsvc.yaml` | the only outside door; routes to pods labelled **`app: claimdeploy`** |
| Secret `claimdesk-secret` | (created in class) | holds `DATABASE_URL`; the app pods read it via `secretKeyRef` |

**The label trap I learned about:** the class Service selects `app: claimdeploy`, but my repo's own `k8s/app.yaml` labels pods `app: claimdesk`. If I had deployed that file as-is, the Service would have found zero pods and every request would have died at "reception". So my Day-4 manifest reuses the class label.



## 1. Tasks 1–2: two images, one codebase

Built from `~/claimdesk-src/claims-app` (my fork, cloned on kmaster — same code as the laptop copy, via GitHub).

- **v1** = the app exactly as Day 1 left it. `docker build -t harikha20801/claimdesk:v1 .`
- Tested locally before pushing: a throwaway `postgres:16-alpine` container on a shared `docker network`, the app given `DATABASE_URL=...@pg:5432/...` — the host `pg` is the *container name*, because shared-network containers find each other by name.
- **POST** test: `curl -X POST .../claims` (and `scripts/seed.py`, which is just four POSTs). **GET** test: `curl .../claims` — descriptions in **original casing** (`Rear bumper damage, parking lot`). That output is the "before" proof.
- `docker login` needed a **Personal Access Token** (the account password was rejected) — token created at app.docker.com/settings, used as the CLI password.
- Pushes returned digests I later matched on the Docker Hub Tags page: v1 `sha256:79a07f…`, v2 `sha256:bbd7cc…`. The repo is public and also still holds my old `day1` tag from Dec 14.

**The v2 change — one place, and deliberately not the database** (`app/main.py`, `list_claims`):

```python
# before (v1)
return conn.execute("SELECT * FROM claims ORDER BY id DESC LIMIT %s", (limit,)).fetchall()
# after (v2) — lowercase only at the response layer
rows = conn.execute("SELECT * FROM claims ORDER BY id DESC LIMIT %s", (limit,)).fetchall()
return [{**row, "description": row["description"].lower()} for row in rows]
```

**Why here:** the DB keeps the true data untouched; only the *display* changes. That is the whole point of "version": a version is a change in **code + image**, while data stays put — which is why my claims survived every image swap today.

**How I edited it without nano:** changed the file on my laptop, committed and pushed to GitHub, then `git pull` on kmaster. Lesson re-learned from Day 3: *if it is not in Git, it is not handed over.* (My first attempt — editing `~/app/main.py` from the home directory — edited a stray empty file, because `COPY app ./app` in the Dockerfile is relative to the folder you build from.)



![Task 1: local v1 test — POST /claims accepted, GET /claims shows original casing](screenshots/01-v1-local-original-case.png)
![Task 2: local v2 test — GET /claims shows lowercase](screenshots/02-v2-local-lowercase.png)

## 2. Task 3: v1 on the cluster, 2 replicas

I deleted the instructor's demo Deployment (`kubectl delete deployment claimdeploy`) and applied my own from Git — `k8s/claimdeploy-day4.yaml`:

- `replicas: 2`, image `harikha20801/claimdesk:v1`
- label `app: claimdeploy` (matches `claim-service`)
- env from `claimdesk-secret` (`DATABASE_URL`) + `ENABLE_CRASH_ENDPOINT: "true"` (so Task 7's crash endpoint exists — the instructor's image had it off)

Deleting a Deployment deletes only its pods — the Service and Postgres stayed up. The new pods came up with brand-new names but the **same badge**, so the front door never noticed.

```
$ curl http://localhost:30080/ready
{"status":"ready"}
$ curl -s -X POST http://localhost:30080/claims ... 
{"policy_number":"CLUSTER-001",...,"id":2,"status":"submitted"}
$ curl -s http://localhost:30080/claims   # original casing — v1 behaviour
$ curl -s http://localhost:30080/info
{"env":"dev","host":"claimdeploy-566f5c56-8f96s","pid":1}
```



![Task 3: claimdeploy applied from my manifest — rollout succeeded, 2 pods Running](screenshots/03-deploy-v1-2-pods.png)
![Task 3: /ready ok, claim id 2 created on the cluster, GET in v1 casing, /info replica hostname](screenshots/04-cluster-ready-claims-info.png)

## 3. Task 4: rolling update v1 → v2 — one command

```
kubectl set image deployment/claimdeploy claim=harikha20801/claimdesk:v2
kubectl rollout status deployment/claimdeploy
```

`claim=` is the **container name** from the pod template. The status output during the rollout is the strategy made visible (3 replicas):

```
Waiting for deployment "claimdeploy" rollout to finish: 0 out of 3 new replicas have been updated...
Waiting for deployment "claimdeploy" rollout to finish: 1 out of 3 new replicas have been updated...
Waiting for deployment "claimdeploy" rollout to finish: 2 out of 3 new replicas have been updated...
Waiting for deployment "claimdeploy" rollout to finish: 1 old replicas are pending termination...
deployment "claimdeploy" successfully rolled out
```

**Why zero downtime:** `maxSurge: 25%` / `maxUnavailable: 25%` of 3 replicas means Kubernetes adds one v2 pod, waits until it is Ready, then retires one v1 pod. The Service only ever sends traffic to Ready pods wearing the badge — it never points at something dying.

**What came back / what didn't:** the app pods changed identity entirely (new ReplicaSet, `pod-template-hash` `8657749875`), and **both claims survived with the same ids** — because Postgres was never replaced. Contrast with Day 2, where deleting the *postgres* pod lost the data (`emptyDir` dies with the pod). Data survives app upgrades when the data lives outside the thing being replaced.



![Task 4: set image to v2 — rollout succeeded, GET /claims now lowercase on the cluster](screenshots/05-rolling-update-v2-lowercase.png)

## 4. Task 5: rollback — one command, plus what it really does

```
kubectl rollout history deployment/claimdeploy --revision=1   # Image: harikha20801/claimdesk:v1
kubectl rollout history deployment/claimdeploy --revision=2   # Image: harikha20801/claimdesk:v2
kubectl rollout undo deployment/claimdeploy
kubectl rollout status deployment/claimdeploy
```

Three details worth retelling:

1. **Undo does not time-travel.** It copies the previous template and applies it as a **new revision**. My history went 1(v1), 2(v2) → after undo: revisions **2 and 3**, and revision 1 was deleted because two identical templates are pointless to keep.
2. **The pods prove the copy is exact:** after the rollback my pods were `claimdeploy-566f5c56-*` — the *same* `pod-template-hash` as revision 1's template. Identical template → identical hash.
3. **The `kubectl apply` warning** after `undo` is fair: the deployment is now command-managed; a future `kubectl apply -f claimdeploy-day4.yaml` would flip the image back to whatever the file says. For today's command-driven flow that was intended.

I also annotated the rollback so history is readable: `kubectl annotate deployment/claimdeploy kubernetes.io/change-cause="rolled back to v1 due to defect in v2" --overwrite` — real teams do this; that's why the CHANGE-CAUSE column exists.



![Task 5: after rollout undo — GET back to original casing, same claim ids](screenshots/07-rollback-original-case.png)

## 5. Task 6: manual scaling 2 → 5 → 1

```
kubectl scale deployment/claimdeploy --replicas=5    # then --replicas=1
```

The output that proves scaling is *hiring, not restarting*: after scale-up my original two pods kept their AGEs (6m12s / 6m11s) and three 10-second-old pods appeared next to them. Scaling only changes the replica count in the spec; the ReplicaSet matches reality to it. After scaling to 1, `GET /claims` still returned both claims — one copy was enough; the count was my choice, not the app's.

`curl /info` repeated landed on different `host` values — the Service spreads requests across replicas (not strict round-robin; two calls can hit the same pod).



![Task 6: after scaling to 1 — GET still returns both claims](screenshots/08-scale-1-get-intact.png)

## 6. Task 7: self-healing — two different mechanisms

Scaled to 3 first, and the watch even caught the birth stages: `0/1 Pending` → `0/1 ContainerCreating` → `1/1 Running`.

**A) Pod deleted → replacement pod.** `kubectl delete pod claimdeploy-566f5c56-5mpqv` — the watch showed the deleted pod vanish and a brand-new name (`k7mdl`, `RESTARTS 0`) take its place. The **Deployment's ReplicaSet** compares desired (3) vs actual (2) and creates a *new pod object*: new name, new IP.

**B) Container crashed → restart.** From inside the pod:

```
kubectl exec claimdeploy-566f5c56-zg9gl -- python -c "import urllib.request; urllib.request.urlopen('http://localhost:8000/admin/crash', data=b'')"
```

`/admin/crash` calls `os._exit(1)` — the app process **is PID 1 of the container**, so the container dies (my exec session died with exit code **137** = 128+9, SIGKILL). Then the **kubelet** (the node's local agent, `restartPolicy: Always`) restarted the container inside the *same* pod: same name `zg9gl`, `RESTARTS 1 (11s ago)`, back to `Running`. The Deployment never found out.

| | Pod deleted | Container crashed |
|---|---|---|
| Who responds | Deployment's ReplicaSet | kubelet (local agent) |
| What you get | new pod: new name, new IP | same pod: same name/IP, fresh process |
| RESTARTS column | stays 0 | increments |

After both, `GET /claims` was intact — nobody repaired anything by hand.



![Task 7: scale to 3 (Pending/ContainerCreating caught), delete 5mpqv, replacement k7mdl Running (RESTARTS 0)](screenshots/09-selfhealing-pod-replacement.png)

## 7. What clicked for me (my own words)

- TODO: why `maxSurge`/`maxUnavailable` matter more with 3 replicas than with 2?
- TODO: the one sentence I would say if asked "did the rollback undo history?" 
- TODO: where does data live in this setup, and what would I change before going to production?

## 8. Command cheat sheet

```
# build/publish
docker build -t <user>/claimdesk:v1 .          # v2 = same, tag :v2
docker login -u <user>                          # PAT as password
docker push <user>/claimdesk:v1

# deploy (from Git manifest)
kubectl apply -f k8s/claimdeploy-day4.yaml
kubectl rollout status deployment/claimdeploy

# lifecycle
kubectl set image deployment/claimdeploy claim=<user>/claimdesk:v2
kubectl rollout undo deployment/claimdeploy
kubectl rollout history deployment/claimdeploy [--revision=N]
kubectl scale deployment/claimdeploy --replicas=5
kubectl delete pod <name>
kubectl exec <pod> -- python -c "...urlopen('.../admin/crash', data=b'')"

# observe
kubectl get pods -l app=claimdeploy [-w] [-o wide]
kubectl get deployment claimdeploy -o jsonpath='{...containers[0].image}'
curl localhost:30080/{ready,claims,info}
```

## 9. Evidence map (submission requirements → where it lives)

All terminal screenshots live in `days/day-04/screenshots/` and are embedded inline in the sections above. Still to add from the browser: the Docker Hub **Tags** page showing `v1` + `v2`.

| Requirement | Proof |
|---|---|
| Docker Hub v1 + v2 | Tags page screenshot (§1) |
| v1 deployed | §2 pods + GET |
| Rolling update v1→v2 | §3 status lines + lowercase GET |
| API responses: the two versions | §2 (original casing) vs §3 (lowercase), same claims/ids |
| Rollback | §4 image check + GET |
| Scaling 2→5→1 | §5 pod lists |
| Self-healing | §6 A and B outputs |