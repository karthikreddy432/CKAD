---
chapter: 9
title: Kubernetes Practice & CKAD Labs
weight: 9
estimated_time: 15-20 hours across all six levels
label: Practice
---
# Chapter 9 — Kubernetes Practice & CKAD Labs

Use a disposable cluster and complete Levels 1–4 in order. They reuse one `storefront` Deployment, Service, and client in namespace `learn-k8s`. Keep your YAML files and use `-n learn-k8s` on namespaced commands. Attempt each task before opening its answer.

The core path covers common work: deploy an app, route traffic, change configuration, set resources and probes, release and roll back, and diagnose failures. Level 4 adds access control and optional Ingress, HPA, and storage tasks. Each optional task states the cluster support it needs.

**Before Level 1:** You need a disposable cluster, `kubectl`, `curl`, a terminal editor, and access to the `nginx:1.27` and `busybox:1.36` images. If Docker and kind are installed, `kind create cluster --name k8s-labs` creates a local cluster; `minikube start` is another option if minikube is installed. Confirm the context with `kubectl config current-context` and wait for Ready nodes with `kubectl get nodes`. Check `kubectl auth can-i create namespaces` and `kubectl auth can-i create deployments -n default`. Task 1.1 creates `learn-k8s`. On a small cluster, reduce replica counts when node capacity cannot fit the requested resources; inspect Pod Events to confirm that is the cause.

## Level 1 — Get an application running and reachable

### Task 1.1 — Check the cluster and create a workspace

**Do:** Find your current context and namespace, list nodes, and create `learn-k8s`. List Pods there and across all namespaces. Confirm you are looking at the intended cluster before making changes.

**Check:** The namespace exists; you can explain why `kubectl get pods` may be empty while `kubectl get pods -A` is not.

<details><summary>Example</summary>

~~~bash
kubectl config current-context
kubectl config view --minify -o jsonpath='{..namespace}'; echo
kubectl get nodes
kubectl create namespace learn-k8s
kubectl get pods -n learn-k8s
kubectl get pods -A
~~~

An unqualified namespaced command uses the context's current namespace, normally `default`. Use `-n learn-k8s` for the rest of these levels so changing context cannot silently redirect your commands.
</details>

### Task 1.2 — Inspect a running Pod

**Do:** Start a temporary Pod `image-check` with `nginx:1.27`. Inspect its image, node, IP, logs, and Events. Port-forward port 80 to your computer and request `/`. Then delete the Pod. Observe whether anything replaces it.

**Check:** You receive an HTTP response; no new `image-check` Pod appears after deletion.

<details><summary>Example</summary>

~~~bash
kubectl run image-check -n learn-k8s --image=nginx:1.27 --port=80
kubectl wait -n learn-k8s --for=condition=Ready pod/image-check --timeout=120s
kubectl get pod image-check -n learn-k8s -o wide
kubectl describe pod image-check -n learn-k8s
kubectl logs image-check -n learn-k8s
kubectl port-forward -n learn-k8s pod/image-check 8080:80
~~~

In another terminal, run `curl http://127.0.0.1:8080/`. Stop the port-forward, then run `kubectl delete pod image-check -n learn-k8s`. A standalone Pod has no controller to replace it.
</details>

### Task 1.3 — Put the app under a controller

**Do:** Save a Deployment manifest as `storefront.yaml` in your working directory. Run `nginx:1.27` with two replicas and label `app=storefront`. Apply it, identify its ReplicaSet and Pods, then delete one owned Pod. Watch the replacement become Ready. Use `kubectl explain deployment.spec.template` if you need to discover the field structure.

**Check:** Two replicas are Ready again and your file records the image and replica count.

<details><summary>Example manifest and commands</summary>

~~~yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: storefront
  namespace: learn-k8s
  labels:
    app: storefront
spec:
  replicas: 2
  selector:
    matchLabels:
      app: storefront
  template:
    metadata:
      labels:
        app: storefront
    spec:
      containers:
      - name: web
        image: nginx:1.27
        ports:
        - containerPort: 80
~~~

~~~bash
kubectl apply -f storefront.yaml
kubectl rollout status deployment/storefront -n learn-k8s --timeout=120s
kubectl get deployment,replicaset,pods -n learn-k8s -l app=storefront -o wide
kubectl get pods -n learn-k8s -l app=storefront -o custom-columns=NAME:.metadata.name,OWNER:.metadata.ownerReferences[0].kind
# Choose one of those Pod names:
kubectl delete pod POD_NAME -n learn-k8s
kubectl get deployment storefront -n learn-k8s -w
~~~

The Deployment owns a ReplicaSet, which maintains the desired number of Pods. Changing `spec.template` later creates a new ReplicaSet.
</details>

### Task 1.4 — Connect a Service to the Pods

**Do:** Append a ClusterIP Service `storefront` to `storefront.yaml`, after a `---` YAML document separator. It should select `app=storefront`, listen on port 80, and target port 80. Apply it. Compare the Service selector with Pod labels and inspect its ready EndpointSlice addresses.

**Check:** The Service has two ready backends. Explain what would happen if its selector were `app=shop`.

<details><summary>Append to storefront.yaml</summary>

~~~yaml
---
apiVersion: v1
kind: Service
metadata:
  name: storefront
  namespace: learn-k8s
spec:
  type: ClusterIP
  selector:
    app: storefront
  ports:
  - port: 80
    targetPort: 80
~~~

~~~bash
kubectl apply -f storefront.yaml
kubectl get service storefront -n learn-k8s -o yaml
kubectl get pods -n learn-k8s -l app=storefront --show-labels
kubectl get endpointslice -n learn-k8s -l kubernetes.io/service-name=storefront -o yaml
~~~

Count ready addresses in the EndpointSlice, not the number of Slice objects. A selector mismatch produces no matching backends even if the Deployment is healthy.
</details>

### Task 1.5 — Follow a request from client to server

**Do:** Create a long-running BusyBox Pod `client` in `learn-k8s`. From it, resolve `storefront` and request its page. Try the full name `storefront.learn-k8s.svc.cluster.local` (use your cluster's DNS suffix if it differs). Compare the HTTP result with a local port-forward to the Service.

**Check:** Both in-cluster names resolve and requests succeed. You can say what the client sees, what the Service selects, and where traffic goes.

<details><summary>Example</summary>

~~~bash
kubectl run client -n learn-k8s --image=busybox:1.36 --restart=Never --command -- sleep 36000
kubectl wait -n learn-k8s --for=condition=Ready pod/client --timeout=120s
kubectl exec -n learn-k8s client -- nslookup storefront
kubectl exec -n learn-k8s client -- wget -qO- http://storefront/
kubectl exec -n learn-k8s client -- wget -qO- http://storefront.learn-k8s.svc.cluster.local/
kubectl port-forward -n learn-k8s service/storefront 8080:80
~~~

In another terminal, run `curl http://127.0.0.1:8080/`. A Service name resolves through cluster DNS to its virtual IP; its selector connects it to ready Pods. Port-forward is for inspection, not a persistent exposure method.
</details>

### Task 1.6 — Scale and identify the new capacity

**Do:** Change Deployment `spec.replicas` in `storefront.yaml` to three and apply it. Inspect Deployment status and EndpointSlices. Delete one `storefront` Pod again and watch capacity recover. Compare desired, ready, and available replica counts.

**Check:** Three ready backends return after the replacement. Your saved file says three replicas.

<details><summary>Example</summary>

~~~bash
# Set spec.replicas: 3 in storefront.yaml.
kubectl apply -f storefront.yaml
kubectl rollout status deployment/storefront -n learn-k8s --timeout=120s
kubectl get deployment storefront -n learn-k8s
kubectl get endpointslice -n learn-k8s -l kubernetes.io/service-name=storefront -o yaml
# Copy one Pod name from this list, delete it, and watch the count recover.
kubectl get pods -n learn-k8s -l app=storefront
kubectl delete pod STOREFRONT_POD_NAME -n learn-k8s
kubectl rollout status deployment/storefront -n learn-k8s --timeout=120s
~~~

A replacement may take time to become Ready. The Service routes only to ready endpoints. Keep the source manifest aligned with your intended replica count.
</details>

### Task 1.7 — Trace a request in application logs

**Starting state:** Three Ready `storefront` Pods and the `client` Pod from Tasks 1.5–1.6.

**Do:** Send a request for `/practice-404` from `client`. Find the nginx access log entry for that request in a `storefront` Pod. Use the response status and Pod name to explain which replica answered it. Repeat a few times and observe that requests can reach different Pods.

**Check:** You can show a `404` log entry and identify the Pod that logged it. Logs from one Pod do not include requests handled by other replicas.

<details><summary>Example</summary>

~~~bash
kubectl exec -n learn-k8s client -- wget -qO- http://storefront/practice-404
# A 404 makes wget return a nonzero exit code; that is expected here.
kubectl get pods -n learn-k8s -l app=storefront
kubectl logs -n learn-k8s -l app=storefront --all-containers=true --prefix=true --tail=30
~~~

Nginx writes access logs to standard output in the official image. The Service chooses a ready backend for each new connection. `kubectl logs -l` collects logs from matching Pods, while `--prefix` identifies their source. If a request is absent, send it again and inspect logs immediately.
</details>

\newpage

## Level 2 — Make the app safe to change

Continue using `storefront` and `client` in `learn-k8s`. Each task that changes the Deployment updates the same `storefront.yaml`; keep every field added in earlier tasks unless asked to change it.

### Task 2.1 — Give the scheduler a realistic resource budget

**Do:** Set per-container CPU request `50m` and limit `250m`, memory request `64Mi` and limit `256Mi`. Apply. Inspect one Pod's declared values and the Deployment's rollout. Explain why a request can prevent scheduling even when actual usage is low.

**Check:** Three replicas are Ready and the values appear in the live Pod.

<details><summary>Fields and commands</summary>

Add under container `web`:

~~~yaml
        resources:
          requests:
            cpu: 50m
            memory: 64Mi
          limits:
            cpu: 250m
            memory: 256Mi
~~~

~~~bash
kubectl apply -f storefront.yaml
kubectl rollout status deployment/storefront -n learn-k8s --timeout=120s
kubectl describe pod -n learn-k8s -l app=storefront
~~~

The scheduler considers requests when placing Pods. CPU limits throttle use; a container exceeding its memory limit can be killed.
</details>

### Task 2.2 — Serve content from configuration

**Do:** Save `content.yaml` with ConfigMap `storefront-content` containing `index.html` = `Storefront v1`. Edit the Deployment document in `storefront.yaml` to mount it over nginx's web directory. Apply the ConfigMap before updating the Deployment. Request the page from `client`. Change the text to `Storefront v2`, apply, then restart the Deployment for a predictable update and verify the Service serves v2.

**Check:** The client receives v2 and both source files describe the live state.

<details><summary>Example</summary>

~~~yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: storefront-content
  namespace: learn-k8s
data:
  index.html: |
    Storefront v1
~~~

Add this mount under container `web` and the volume under the Pod template's `spec`:

~~~yaml
        volumeMounts:
        - name: web-content
          mountPath: /usr/share/nginx/html
          readOnly: true
      volumes:
      - name: web-content
        configMap:
          name: storefront-content
~~~

~~~bash
kubectl apply -f content.yaml
kubectl apply -f storefront.yaml
kubectl rollout status deployment/storefront -n learn-k8s --timeout=120s
kubectl exec -n learn-k8s client -- wget -qO- http://storefront/
# Edit content.yaml to Storefront v2, then:
kubectl apply -f content.yaml
kubectl rollout restart deployment/storefront -n learn-k8s
kubectl rollout status deployment/storefront -n learn-k8s --timeout=120s
kubectl exec -n learn-k8s client -- wget -qO- http://storefront/
~~~

Projected ConfigMap volumes normally update eventually. Restarting gives a predictable point at which all new Pods use the new content. Environment variables sourced from ConfigMaps require new Pods to update.
</details>

### Task 2.3 — Update environment configuration deliberately

**Starting state:** `content.yaml` and `storefront.yaml` from Task 2.2; three Ready `storefront` Pods. `storefront.yaml` contains both the Deployment and Service documents.

**Do:** Add `APP_MODE: practice` to the `storefront-content` ConfigMap. Inject only that key into container `web` as environment variable `APP_MODE`. Keep the `index.html` key and existing volume mount. Apply both files, then record the value in one Pod. Change the ConfigMap value to `review` and check that same Pod again. Restart the Deployment and check a new Pod.

**Check:** Existing Pods keep `practice` after the ConfigMap edit. New Pods read `review`. Both saved files match the intended final state.

<details><summary>Example</summary>

Add `APP_MODE: practice` under `data` in `content.yaml`. Under container `web` in `storefront.yaml`, add:

~~~yaml
        env:
        - name: APP_MODE
          valueFrom:
            configMapKeyRef:
              name: storefront-content
              key: APP_MODE
~~~

~~~bash
kubectl apply -f content.yaml
kubectl apply -f storefront.yaml
kubectl rollout status deployment/storefront -n learn-k8s --timeout=120s
# Copy one storefront Pod name from this list and use it for both checks below.
kubectl get pods -n learn-k8s -l app=storefront
kubectl exec -n learn-k8s STOREFRONT_POD_NAME -- printenv APP_MODE
# Edit APP_MODE to review in content.yaml, then:
kubectl apply -f content.yaml
kubectl exec -n learn-k8s STOREFRONT_POD_NAME -- printenv APP_MODE
kubectl rollout restart deployment/storefront -n learn-k8s
kubectl rollout status deployment/storefront -n learn-k8s --timeout=120s
kubectl exec -n learn-k8s deployment/storefront -- printenv APP_MODE
~~~

Environment variables are set when a container starts. A ConfigMap update alone does not change them in an existing container. The projected file from Task 2.2 follows different update behavior.
</details>

### Task 2.4 — Decide when a Pod should receive traffic

**Do:** Add readiness and liveness HTTP checks for `/` on port 80. Set readiness period to 5 seconds and liveness period to 10 seconds. Roll out. Temporarily change only the readiness path in your file to `/missing`, apply, and inspect old and new Pods plus EndpointSlices. Restore `/` and apply again. Explain why unready new Pods do not necessarily remove all Service backends during a rolling update.

**Check:** Three new Pods become Ready after the fix, and a client request succeeds throughout the healthy state.

<details><summary>Fields and observations</summary>

~~~yaml
        readinessProbe:
          httpGet: {path: /, port: 80}
          periodSeconds: 5
        livenessProbe:
          httpGet: {path: /, port: 80}
          periodSeconds: 10
~~~

~~~bash
kubectl apply -f storefront.yaml
kubectl rollout status deployment/storefront -n learn-k8s --timeout=120s
# Apply the temporary /missing readiness path, then:
kubectl get pods -n learn-k8s -l app=storefront -o wide
kubectl describe pod -n learn-k8s -l app=storefront
kubectl get endpointslice -n learn-k8s -l kubernetes.io/service-name=storefront -o yaml
# Restore / in storefront.yaml and apply again.
kubectl apply -f storefront.yaml
kubectl rollout status deployment/storefront -n learn-k8s --timeout=120s
~~~

Readiness controls traffic; liveness restarts a container. A Deployment can retain old Ready Pods while a new revision is unready. For an app that takes a long time to start, add a startup probe before using aggressive liveness checks.
</details>

### Task 2.5 — Release a new image, then roll back

**Do:** Set rolling update strategy to `maxSurge: 1` and `maxUnavailable: 0` in the Deployment document of `storefront.yaml`. Change its image to `nginx:1.27-alpine`, apply, watch rollout and verify the Service. Then deliberately set the live image to `nginx:this-tag-does-not-exist`. Inspect the failed Pods and rollout, undo it, and compare the working live image with the file.

**Check:** Three Ready replicas run the intended good image, and `storefront.yaml` records that image.

<details><summary>Example</summary>

Add under Deployment `spec`:

~~~yaml
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
~~~

~~~bash
kubectl apply -f storefront.yaml
kubectl rollout status deployment/storefront -n learn-k8s --timeout=120s
kubectl exec -n learn-k8s client -- wget -qO- http://storefront/
kubectl set image deployment/storefront -n learn-k8s web=nginx:this-tag-does-not-exist
kubectl rollout status deployment/storefront -n learn-k8s --timeout=45s
kubectl get deployment,replicaset,pods -n learn-k8s -l app=storefront
kubectl describe pod -n learn-k8s -l app=storefront
kubectl rollout history deployment/storefront -n learn-k8s
kubectl rollout undo deployment/storefront -n learn-k8s
kubectl rollout status deployment/storefront -n learn-k8s --timeout=120s
kubectl get deployment storefront -n learn-k8s -o jsonpath='{.spec.template.spec.containers[0].image}'; echo
~~~

The timeout is expected for the bad image. Old healthy Pods may continue serving while the new ReplicaSet is blocked. A rollback changes the cluster; check your saved file before applying it again.
</details>

### Task 2.6 — Keep credentials out of Pod YAML

**Do:** Create practice Secret `storefront-token` containing `token=practice-only` in `learn-k8s`. Add a Secret volume and mount to the existing Deployment document in `storefront.yaml`, keeping the ConfigMap mount. Roll out and verify that the file at `/run/storefront-token/token` is nonempty without printing its value. Identify what happens if the Secret is missing.

**Check:** The file exists in a running Pod and the source manifest contains only a Secret reference.

<details><summary>Example</summary>

~~~bash
kubectl create secret generic storefront-token -n learn-k8s --from-literal=token=practice-only
~~~

Add under container `web`, alongside the existing mount:

~~~yaml
        - name: token
          mountPath: /run/storefront-token
          readOnly: true
~~~

Add under Pod `spec.volumes`, alongside `web-content`:

~~~yaml
      - name: token
        secret:
          secretName: storefront-token
~~~

~~~bash
kubectl apply -f storefront.yaml
kubectl rollout status deployment/storefront -n learn-k8s --timeout=120s
kubectl exec -n learn-k8s deployment/storefront -- test -s /run/storefront-token/token
~~~

A Pod can reference only a Secret in its own namespace. A missing Secret prevents this container from starting; a Secret without the token key would create a volume without the expected file. Base64 encoding of Secret data is not encryption; use RBAC and cluster encryption at rest for real credentials.
</details>

### Task 2.7 — Finish a one-off task and schedule it

**Do:** In `learn-k8s`, run Job `inventory-once` that prints `inventory complete`, with two required completions and only one at a time. Read its logs. Then create CronJob `inventory-hourly` with the same command, schedule `0 * * * *`, and `concurrencyPolicy: Forbid`. Trigger it immediately as a Job instead of waiting an hour. These are separate resources and do not change `storefront.yaml`.

**Check:** The first Job reaches 2/2 and the triggered Job completes.

<details><summary>Example</summary>

~~~bash
kubectl create job inventory-once -n learn-k8s --image=busybox:1.36 --dry-run=client -o yaml -- echo 'inventory complete' > inventory-job.yaml
# Add completions: 2 and parallelism: 1 under Job spec.
kubectl apply -f inventory-job.yaml
kubectl wait -n learn-k8s --for=condition=Complete job/inventory-once --timeout=120s
kubectl logs -n learn-k8s job/inventory-once
kubectl create cronjob inventory-hourly -n learn-k8s --image=busybox:1.36 --schedule='0 * * * *' --dry-run=client -o yaml -- echo 'inventory complete' > inventory-cron.yaml
# Add concurrencyPolicy: Forbid under CronJob spec.
kubectl apply -f inventory-cron.yaml
kubectl create job inventory-now -n learn-k8s --from=cronjob/inventory-hourly
kubectl wait -n learn-k8s --for=condition=Complete job/inventory-now --timeout=120s
kubectl logs -n learn-k8s job/inventory-now
~~~

A Deployment keeps a process running; a Job finishes when its work succeeds. Forbid affects overlapping scheduled runs, not manually created Jobs.
</details>

### Task 2.8 — Run with limited privileges and writable scratch space

**Starting state:** Namespace `learn-k8s` exists. This task creates a separate Pod and does not change `storefront.yaml`.

**Do:** Create Pod `scratch-worker` using `busybox:1.36`. Run as user 10001, deny privilege escalation, drop all Linux capabilities, and use a read-only root filesystem. Mount an `emptyDir` at `/tmp`. Set CPU request 25m/limit 100m and memory request 32Mi/limit 128Mi. Check that writing `/tmp/probe` succeeds and writing `/root/probe` fails.

**Check:** The Pod becomes Ready, the first write succeeds, the second fails, and the live spec contains the intended security and resource settings.

<details><summary>Example</summary>

Save as `scratch-worker.yaml`:

~~~yaml
apiVersion: v1
kind: Pod
metadata: {name: scratch-worker, namespace: learn-k8s}
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 10001
    runAsGroup: 10001
    seccompProfile: {type: RuntimeDefault}
  containers:
  - name: worker
    image: busybox:1.36
    command: ["sleep", "36000"]
    securityContext:
      allowPrivilegeEscalation: false
      readOnlyRootFilesystem: true
      capabilities: {drop: ["ALL"]}
    resources:
      requests: {cpu: 25m, memory: 32Mi}
      limits: {cpu: 100m, memory: 128Mi}
    volumeMounts: [{name: scratch, mountPath: /tmp}]
  volumes:
  - name: scratch
    emptyDir: {}
~~~

~~~bash
kubectl apply -f scratch-worker.yaml
kubectl wait -n learn-k8s --for=condition=Ready pod/scratch-worker --timeout=120s
kubectl exec -n learn-k8s scratch-worker -- sh -c 'echo ok > /tmp/probe'
kubectl exec -n learn-k8s scratch-worker -- sh -c 'echo blocked > /root/probe'
kubectl describe pod scratch-worker -n learn-k8s
~~~

The second write should fail. The writable `emptyDir` supplies scratch space while the image filesystem stays read-only. Delete the Pod when finished; its scratch data disappears with it.
</details>

\newpage

## Level 3 — Diagnose incidents on the same app

Start with the healthy `storefront` from Level 2. Each lab seeds one failure; repair it before the next. Keep `storefront.yaml` and `content.yaml` as the good desired state. Run each setup, then diagnose the symptom before opening the answer. Event text can vary by cluster.

### Lab 3.1 — Pods are healthy but the Service has no backends

**Setup:** Patch the Service selector to app=missing: `kubectl patch service storefront -n learn-k8s -p '{"spec":{"selector":{"app":"missing"}}}'`.

**Symptom:** `client` cannot fetch `storefront`. The Deployment still has three Ready Pods. Find and fix the mismatch.

<details><summary>Diagnosis and repair</summary>

Inspect `kubectl get service storefront -n learn-k8s -o yaml`, Pod labels, and `kubectl get endpointslice -n learn-k8s -l kubernetes.io/service-name=storefront -o yaml`. Restore the selector:

~~~bash
kubectl patch service storefront -n learn-k8s -p '{"spec":{"selector":{"app":"storefront"}}}'
kubectl exec -n learn-k8s client -- wget -qO- http://storefront/
~~~

DNS can resolve a Service with no ready backends. The selector must match the Pod template labels.
</details>

### Lab 3.2 — Backends exist, but requests fail

**Setup:** Patch the Service targetPort to 8081: `kubectl patch service storefront -n learn-k8s -p '{"spec":{"ports":[{"port":80,"targetPort":8081}]}}'`.

**Symptom:** The Service has ready endpoints but a client request to port 80 fails. Locate the port mismatch and repair it.

<details><summary>Diagnosis and repair</summary>

Inspect Service and EndpointSlice ports. Nginx listens on 80; changing a Service's `targetPort` does not make the container listen elsewhere.

~~~bash
kubectl get service storefront -n learn-k8s -o yaml
kubectl get endpointslice -n learn-k8s -l kubernetes.io/service-name=storefront -o yaml
kubectl patch service storefront -n learn-k8s -p '{"spec":{"ports":[{"port":80,"targetPort":80}]}}'
kubectl exec -n learn-k8s client -- wget -qO- http://storefront/
~~~
</details>

### Lab 3.3 — A new rollout never becomes ready

**Setup:** Change only readinessProbe.httpGet.path in storefront.yaml to /missing and apply the file.

**Symptom:** The old page remains available, but a Deployment update stalls. Find which revision is unready and why; restore a healthy rollout.

<details><summary>Diagnosis and repair</summary>

Inspect new and old ReplicaSets, Pod Events, and EndpointSlice readiness. Restore `/` in the file and apply again.

~~~bash
kubectl get deployment,replicaset,pods -n learn-k8s -l app=storefront
kubectl describe pod -n learn-k8s -l app=storefront
kubectl get endpointslice -n learn-k8s -l kubernetes.io/service-name=storefront -o yaml
kubectl apply -f storefront.yaml
kubectl rollout status deployment/storefront -n learn-k8s --timeout=120s
~~~

Readiness failure keeps new Pods out of the Service. With `maxUnavailable: 0`, old Ready Pods may continue serving; a stalled rollout does not always mean total downtime.
</details>

### Lab 3.4 — A container cannot start because configuration is missing

**Setup:** Create `runtime` and a small Deployment so the broken reference can be updated through its Pod template:

~~~bash
kubectl create configmap runtime -n learn-k8s --from-literal=MODE=demo
~~~

~~~yaml
apiVersion: apps/v1
kind: Deployment
metadata: {name: config-check, namespace: learn-k8s}
spec:
  selector: {matchLabels: {app: config-check}}
  template:
    metadata: {labels: {app: config-check}}
    spec:
      containers:
      - name: box
        image: busybox:1.36
        command: ["sleep", "3600"]
        env:
        - name: MODE
          valueFrom:
            configMapKeyRef: {name: runtime, key: Mode}
~~~

Save the manifest as `config-check.yaml`, then run `kubectl apply -f config-check.yaml`.

**Symptom:** A new Pod reports a container configuration error. Compare its reference with the ConfigMap keys and repair it.

<details><summary>Diagnosis and repair</summary>

Inspect Pod Events and the ConfigMap; change `Mode` to `MODE` in the file, apply, and verify:

~~~bash
kubectl describe pod -n learn-k8s -l app=config-check
kubectl get configmap runtime -n learn-k8s -o yaml
kubectl apply -f config-check.yaml
kubectl rollout status deployment/config-check -n learn-k8s --timeout=120s
kubectl exec -n learn-k8s deployment/config-check -- printenv MODE
~~~

Key names are case sensitive. This fault prevents container setup, so app logs may be absent; Events are more useful.
</details>

### Lab 3.5 — The container restarts repeatedly

**Setup:** Save and apply as `worker.yaml`:

~~~yaml
apiVersion: apps/v1
kind: Deployment
metadata: {name: worker, namespace: learn-k8s}
spec:
  selector: {matchLabels: {app: worker}}
  template:
    metadata: {labels: {app: worker}}
    spec:
      containers:
      - name: worker
        image: busybox:1.36
        command: ["sh", "-c", "ech ready && sleep 36000"]
~~~

Run `kubectl apply -f worker.yaml` to create the broken worker.

**Symptom:** The worker restarts. Inspect previous logs and repair the command.

<details><summary>Diagnosis and repair</summary>

~~~bash
kubectl get pod -n learn-k8s -l app=worker
kubectl logs -n learn-k8s -l app=worker --previous --tail=20
# Fix ech to echo in worker.yaml.
kubectl apply -f worker.yaml
kubectl rollout status deployment/worker -n learn-k8s --timeout=120s
~~~

The failed first command prevents `sleep` from running because of `&&`. A Deployment restarts containers that exit, even with exit code zero; use a Job for finite work.
</details>

### Lab 3.6 — A Pod remains Pending

**Setup:** Save and apply as `capacity-check.yaml`:

~~~yaml
apiVersion: v1
kind: Pod
metadata: {name: capacity-check, namespace: learn-k8s}
spec:
  containers:
  - name: box
    image: busybox:1.36
    command: ["sleep", "36000"]
    resources:
      requests: {cpu: "32", memory: 128Gi}
~~~

Run `kubectl apply -f capacity-check.yaml` to create the Pending Pod.

**Symptom:** The Pod stays Pending. Find the scheduler reason and choose a request that fits your cluster.

<details><summary>Diagnosis and repair</summary>

~~~bash
kubectl describe pod capacity-check -n learn-k8s
kubectl describe nodes
# Edit requests in capacity-check.yaml to values your node can fit, for example 25m and 32Mi.
kubectl delete pod capacity-check -n learn-k8s
kubectl apply -f capacity-check.yaml
kubectl wait -n learn-k8s --for=condition=Ready pod/capacity-check --timeout=120s
~~~

Compare requests with allocatable capacity and existing workloads. A standalone Pod's resource requests are not a normal in-place edit; recreate it from the corrected file.
</details>

### Lab 3.7 — A bad image stops the release

**Setup:** Set the live image to a nonexistent tag: `kubectl set image deployment/storefront -n learn-k8s web=nginx:this-tag-does-not-exist`.

**Symptom:** `storefront` is still reachable, but its latest rollout cannot finish. Find the failing image and return to the previously working revision.

<details><summary>Diagnosis and repair</summary>

~~~bash
kubectl rollout status deployment/storefront -n learn-k8s --timeout=45s
kubectl get deployment,replicaset,pods -n learn-k8s -l app=storefront
kubectl describe pod -n learn-k8s -l app=storefront
kubectl rollout undo deployment/storefront -n learn-k8s
kubectl rollout status deployment/storefront -n learn-k8s --timeout=120s
kubectl get deployment storefront -n learn-k8s -o jsonpath='{.spec.template.spec.containers[0].image}'; echo
~~~

The first rollout status times out by design. A nonexistent tag differs from registry authorization, network, or rate-limit failures; use the actual Pod Event before choosing a repair. Confirm `storefront.yaml` still records the good image.
</details>

### Lab 3.8 — A client uses the wrong DNS name

**Starting state:** `storefront` is healthy and its Service has ready endpoints. The `client` Pod from Level 1 still runs in `learn-k8s`. These commands assume the common cluster DNS suffix `cluster.local`; if yours differs, inspect `/etc/resolv.conf` in `client` and use its search suffix.

**Setup:** From `client`, request a Service name in a namespace that does not exist:

~~~bash
kubectl exec -n learn-k8s client -- nslookup storefront.wrong-space.svc.cluster.local
kubectl exec -n learn-k8s client -- wget -qO- -T3 http://storefront.wrong-space.svc.cluster.local/
~~~

**Symptom:** Name resolution fails even though the app Pods are Ready. Determine whether the failure is DNS itself, a wrong namespace, or a Service outage. Correct the client request without changing the Deployment or Service.

<details><summary>Diagnosis and repair</summary>

~~~bash
kubectl get service storefront -n learn-k8s
kubectl get endpointslice -n learn-k8s -l kubernetes.io/service-name=storefront
kubectl exec -n learn-k8s client -- nslookup storefront.learn-k8s.svc.cluster.local
kubectl exec -n learn-k8s client -- wget -qO- http://storefront.learn-k8s.svc.cluster.local/
~~~

The namespace segment in the requested FQDN was wrong. A `client` Pod in the same namespace can also use the short name `storefront`. A failed lookup for one incorrect name does not prove cluster DNS is down; check the actual Service name and namespace first.
</details>

\newpage

## Level 4 — Handle routine operational requests

Continue with the repaired `storefront` in `learn-k8s`. These tasks ask for outcomes, so decide which objects and commands you need before opening the answer.

### Task 4.1 — Ship a content change without losing service

**Request:** Publish `Storefront v3` from `content.yaml`. Keep three ready replicas during the normal rollout and show that the client receives v3. Check your proposed change before applying it, then compare live configuration with both saved files afterward.

**Check:** The client sees v3, the rollout completes, and there are three ready Service backends.

<details><summary>One approach</summary>

Edit `content.yaml` to v3. Keep `maxUnavailable: 0` and `maxSurge: 1` in `storefront.yaml`.

~~~bash
kubectl diff -f content.yaml
kubectl apply -f content.yaml
kubectl rollout restart deployment/storefront -n learn-k8s
kubectl rollout status deployment/storefront -n learn-k8s --timeout=120s
kubectl exec -n learn-k8s client -- wget -qO- http://storefront/
kubectl get endpointslice -n learn-k8s -l kubernetes.io/service-name=storefront -o yaml
kubectl get deployment storefront -n learn-k8s -o jsonpath='{.spec.replicas} {.spec.template.spec.containers[0].image}'; echo
~~~

`kubectl diff` can exit nonzero when changes exist. The ConfigMap mount updates eventually, but a controlled restart makes the v3 transition easy to observe. Verify ready endpoint addresses rather than only the number of EndpointSlice objects.
</details>

### Task 4.2 — Give a scheduled report only the access it needs

**Starting state:** Namespace `learn-k8s` exists and you can create ServiceAccounts, Roles, RoleBindings, and CronJobs there. This task uses a kubectl container image compatible with your cluster version. **Request:** Every hour, a Job should list Pods in `learn-k8s` using `kubectl` from inside the cluster. It must be able to get and list Pods in that namespace, but not delete them. Trigger it once now and inspect its logs.

**Check:** The manual Job completes; authorization says yes for list and no for delete.

<details><summary>One approach</summary>

~~~bash
kubectl create serviceaccount pod-reporter -n learn-k8s
kubectl create role pod-reporter -n learn-k8s --verb=get,list --resource=pods
kubectl create rolebinding pod-reporter -n learn-k8s --role=pod-reporter --serviceaccount=learn-k8s:pod-reporter
kubectl auth can-i list pods -n learn-k8s --as=system:serviceaccount:learn-k8s:pod-reporter
kubectl auth can-i delete pods -n learn-k8s --as=system:serviceaccount:learn-k8s:pod-reporter
~~~

Save as `reporter.yaml`. Check `kubectl version` and replace the example image tag with a kubectl image compatible with your cluster minor version:

~~~yaml
apiVersion: batch/v1
kind: CronJob
metadata: {name: pod-reporter, namespace: learn-k8s}
spec:
  schedule: "0 * * * *"
  concurrencyPolicy: Forbid
  jobTemplate:
    spec:
      template:
        spec:
          serviceAccountName: pod-reporter
          restartPolicy: Never
          containers:
          - name: kubectl
            image: registry.k8s.io/kubectl:v1.35.0
            command: ["kubectl", "get", "pods", "-n", "learn-k8s"]
~~~

~~~bash
kubectl apply -f reporter.yaml
kubectl create job pod-report-now -n learn-k8s --from=cronjob/pod-reporter
kubectl wait -n learn-k8s --for=condition=Complete job/pod-report-now --timeout=120s
kubectl logs -n learn-k8s job/pod-report-now
~~~

The ServiceAccount supplies the in-cluster identity. A Role and RoleBinding scope its permissions to this namespace. If the Job fails, check its Pod Events and logs before broadening permissions.
</details>

### Task 4.3 — Allow only the intended client (optional cluster feature)

**Prerequisite:** A CNI that enforces NetworkPolicy. A default kind cluster does not enforce these policies. For a new minikube cluster, `minikube start --cni=calico` is one way to enable enforcement. If your cluster cannot enforce policies, skip this task and continue with Task 4.4. **Request:** Save the example policy as `storefront-policy.yaml`. Only Pods in `learn-k8s` with `access=storefront` may connect to `storefront` on TCP 80. Demonstrate one allowed and one denied request.

**Check:** Labeled `client` succeeds; an unlabeled Pod fails. If both succeed, check whether the CNI enforces NetworkPolicy and whether another policy allows ingress.

<details><summary>One approach</summary>

~~~yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: {name: storefront-ingress, namespace: learn-k8s}
spec:
  podSelector: {matchLabels: {app: storefront}}
  policyTypes: [Ingress]
  ingress:
  - from:
    - podSelector: {matchLabels: {access: storefront}}
    ports: [{protocol: TCP, port: 80}]
~~~

~~~bash
kubectl apply -f storefront-policy.yaml
kubectl label pod client -n learn-k8s access=storefront
kubectl run outsider -n learn-k8s --image=busybox:1.36 --restart=Never --command -- sleep 36000
kubectl wait -n learn-k8s --for=condition=Ready pod/outsider --timeout=120s
kubectl exec -n learn-k8s client -- wget -qO- -T3 http://storefront/
kubectl exec -n learn-k8s outsider -- wget -qO- -T3 http://storefront/
~~~

The last command should fail or time out. The `from.podSelector` applies to Pods in the policy's own namespace. NetworkPolicies are additive; another matching policy can also allow traffic.
</details>

### Task 4.4 — Find why the storefront stopped responding

**Setup:** Change the Service selector to `app=missing`:

~~~bash
kubectl patch service storefront -n learn-k8s -p '{"spec":{"selector":{"app":"missing"}}}'
~~~

**Request:** A teammate says `client` cannot reach `storefront`. Work from the symptom: inspect namespace, Deployment, Pods, Service, and EndpointSlices; identify the failing link and restore service. If you completed Task 4.3, also inspect its policy and keep the access restriction.

**Check:** `client` receives v3 and your saved manifests and live Service agree. If Task 4.3 is active, `outsider` remains blocked.

<details><summary>Diagnosis and repair</summary>

~~~bash
kubectl get deployment,service -n learn-k8s
kubectl get pods -n learn-k8s -l app=storefront --show-labels
kubectl get service storefront -n learn-k8s -o yaml
kubectl get endpointslice -n learn-k8s -l kubernetes.io/service-name=storefront -o yaml
kubectl describe deployment storefront -n learn-k8s
kubectl patch service storefront -n learn-k8s -p '{"spec":{"selector":{"app":"storefront"}}}'
kubectl exec -n learn-k8s client -- wget -qO- -T3 http://storefront/
~~~

A working Deployment with no Service backends points to selector or readiness state. Here the selector changed. If a NetworkPolicy is active, verify it separately after restoring the Service.
</details>

### Task 4.5 — Detect and repair manifest drift


**Starting state:** The repaired `storefront` Deployment has three replicas, and `storefront.yaml` still declares three. This task works on a default kind cluster.

**Setup:** Scale the live Deployment to two replicas without editing the file: `kubectl scale deployment storefront -n learn-k8s --replicas=2`.

**Request:** A teammate sees only two replicas. Compare the live replica count with the saved manifest. Preview what applying the file would change, then restore three replicas from the file. Confirm the Deployment and Service both return to three ready Pods. Explain what would happen if you later applied an outdated file after an intentional emergency scale.

**Check:** `storefront.yaml` and the live Deployment both declare three replicas, and the Service has three ready backends.

<details><summary>One approach</summary>

~~~bash
kubectl get deployment storefront -n learn-k8s -o jsonpath='{.spec.replicas}'; echo
# Read spec.replicas in storefront.yaml; it should be 3.
kubectl diff -f storefront.yaml
# A nonzero exit from kubectl diff means differences were found.
kubectl apply -f storefront.yaml
kubectl rollout status deployment/storefront -n learn-k8s --timeout=120s
kubectl get deployment storefront -n learn-k8s
kubectl get endpointslice -n learn-k8s -l kubernetes.io/service-name=storefront -o yaml
~~~

The file is the desired state for these labs. An emergency command can change live state immediately; the next apply can undo that change. Decide which replica count should persist and update the saved file when the emergency change becomes intentional.
</details>

### Task 4.6 — Route external HTTP traffic (optional cluster feature)

**Prerequisite:** An Ingress controller and a working IngressClass. On minikube, run `minikube addons enable ingress` and wait for the ingress controller Pod in `ingress-nginx` to become Ready. Confirm an IngressClass appears with `kubectl get ingressclass`. On another cluster, use its installed controller and class. Remove the practice NetworkPolicy from Task 4.3 before testing Ingress; it would otherwise block controller traffic. **Request:** Route requests for host `storefront.local` and path `/` to Service `storefront` on port 80. Send a request with the matching Host header to the controller and inspect its response. Keep the Ingress manifest with the app files.

**Check:** A request through the controller returns `Storefront v3`. If it fails, inspect the Ingress, its class and Events, controller Pods, and the Service's ready endpoints.

<details><summary>One approach</summary>

~~~bash
kubectl get ingressclass
kubectl get pods -A
kubectl delete networkpolicy storefront-ingress -n learn-k8s --ignore-not-found
~~~

Save as `storefront-ingress.yaml`, replacing `CONTROLLER_CLASS` with an installed class:

~~~yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata: {name: storefront, namespace: learn-k8s}
spec:
  ingressClassName: CONTROLLER_CLASS
  rules:
  - host: storefront.local
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: storefront
            port: {number: 80}
~~~

~~~bash
kubectl apply -f storefront-ingress.yaml
kubectl describe ingress storefront -n learn-k8s
~~~

For the minikube ingress addon, run `kubectl port-forward -n ingress-nginx service/ingress-nginx-controller 8081:80` in one terminal, then `curl -H 'Host: storefront.local' http://127.0.0.1:8081/` in another. Stop port-forward with Ctrl+C. On another cluster, use its controller address with the same Host header. An Ingress object needs a working controller. Reapply `storefront-policy.yaml` afterward if you want the access rule back; it will block controller traffic until you add a separate allow rule for that controller.
</details>

### Task 4.7 — Set a CPU scaling policy (optional cluster feature)

**Prerequisite:** Metrics Server and a working `kubectl top pods -n learn-k8s` command. On minikube, run `minikube addons enable metrics-server`, wait for its Deployment to become available, and retry `kubectl top pods -n learn-k8s` until it reports values. On another cluster, use its installed Metrics Server. **Request:** Let `storefront` scale between two and five replicas at 60% average CPU utilization. Inspect the HPA's current metric and desired replica count. Explain what the 50m CPU request from Task 2.1 contributes to this calculation and why a quiet nginx app may remain at two replicas.

**Check:** The HPA exists, reports a CPU metric instead of unknown, and targets Deployment `storefront`. Remove the HPA and reapply `storefront.yaml` when finished so the declared three replicas are restored.

<details><summary>One approach</summary>

~~~bash
kubectl top pods -n learn-k8s
kubectl autoscale deployment storefront -n learn-k8s --cpu-percent=60 --min=2 --max=5
kubectl get hpa storefront -n learn-k8s -w
# Stop the watch with Ctrl+C after observing a metric.
kubectl describe hpa storefront -n learn-k8s
kubectl delete hpa storefront -n learn-k8s
kubectl apply -f storefront.yaml
~~~

CPU utilization is measured against each container's CPU request. Without metrics, the HPA cannot calculate a target. A low-traffic app may never scale up; a valid metric and a clear explanation of the replica count complete this exercise.
</details>

### Task 4.8 — Keep data after Pod replacement (optional cluster feature)

**Prerequisite:** A default StorageClass that provisions volumes; confirm with `kubectl get storageclass` before starting. On minikube, run `minikube addons enable default-storageclass` and `minikube addons enable storage-provisioner` if no default class exists. If the claim stays Pending, use `kubectl describe pvc notes-data -n learn-k8s` to find the cause. **Request:** Save the example claim and Pod as `notes.yaml`. Create PVC `notes-data` for 1Gi with `ReadWriteOnce`, mount it at `/data` in a BusyBox Pod, write a note, replace the Pod, and read the note from the replacement.

**Check:** The replacement reads the saved note. If the PVC stays Pending, inspect its Events and StorageClass. Check the PV reclaim policy before deleting the claim.

<details><summary>One approach</summary>

~~~yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata: {name: notes-data, namespace: learn-k8s}
spec:
  accessModes: [ReadWriteOnce]
  resources: {requests: {storage: 1Gi}}
---
apiVersion: v1
kind: Pod
metadata: {name: notes-writer, namespace: learn-k8s}
spec:
  containers:
  - name: box
    image: busybox:1.36
    command: ["sleep", "36000"]
    volumeMounts: [{name: data, mountPath: /data}]
  volumes:
  - name: data
    persistentVolumeClaim: {claimName: notes-data}
~~~

~~~bash
kubectl get storageclass
kubectl apply -f notes.yaml
kubectl get pvc notes-data -n learn-k8s
kubectl wait -n learn-k8s --for=condition=Ready pod/notes-writer --timeout=120s
kubectl exec -n learn-k8s notes-writer -- sh -c 'echo saved > /data/note.txt'
kubectl delete pod notes-writer -n learn-k8s
~~~

Copy the Pod part of `notes.yaml`, change its name to `notes-reader`, apply, wait for Ready, then run `kubectl exec -n learn-k8s notes-reader -- cat /data/note.txt`. A PVC survives Pod deletion. An `emptyDir` would lose the file when the Pod is deleted.
</details>

After finishing, inspect `kubectl get all -n learn-k8s` and `kubectl get pvc -n learn-k8s`. Delete the disposable namespace only when you are done practicing and have checked the claim's reclaim policy.


ewpage

## Level 5 — Timed CKAD Tasks

**⏱ Level time budget:** 1–1.5 hours for all 8 tasks. Set a real timer. Stop at the target time whether finished or not, then review what slowed you down.

### Task 5.1 (3 min) — Scale a Deployment

Scale Deployment `web` in namespace `dev` to 6 replicas and confirm all are `Running`.

<details>
<summary>✅ Solution — reveal after attempting the task</summary>

```bash
kubectl scale deployment web -n dev --replicas=6
kubectl rollout status deployment/web -n dev
kubectl get pods -n dev -l app=web
```

</details>

### Task 5.2 (3 min) — Add a label to running Pods

Add label `tier=frontend` to every Pod with label `app=web` in namespace `dev`, without editing YAML files.

<details>
<summary>✅ Solution — reveal after attempting the task</summary>

```bash
kubectl label pods -l app=web tier=frontend -n dev
```

</details>

> **Standalone Pod immutability reminder:** For a bare Pod, many `spec` fields—including container probes and container configuration—cannot be edited in place. If a task asks you to change such a field, modify the source manifest and recreate the Pod. If the Pod is managed by a Deployment/StatefulSet/etc., update the controller's Pod template instead.

### Task 5.3 (5 min) — Recreate a standalone Pod with a Secret

Create Secret `api-key` (`KEY=abc123`) in namespace `dev`, then patch existing Pod `worker` (assume it can be recreated) to expose it as env var `API_KEY`.

<details>
<summary>✅ Solution — reveal after attempting the task</summary>

```bash
kubectl create secret generic api-key --from-literal=KEY=abc123 -n dev
kubectl get pod worker -n dev -o yaml > worker.yaml
```

Edit `worker.yaml`: add the `API_KEY` env entry (`secretKeyRef` to `api-key`/`KEY`), and strip the server-set fields the API rejects on create — `metadata.resourceVersion`, `metadata.uid`, `metadata.creationTimestamp`, the `status:` block, and the `kubectl.kubernetes.io/last-applied-configuration` annotation if present.

```bash
kubectl replace --force -f worker.yaml
```

**Why `replace --force` instead of `delete` then `create`:** it is one command that performs a delete followed by a recreate, which is convenient under exam time pressure. It is **not atomic**; there is still a deletion/recreation window, so use it deliberately for a standalone Pod recreation rather than as a normal update mechanism.

</details>

### Task 5.4 (5 min) — Recreate a standalone Pod with a corrected readiness probe

Standalone Pod `flaky` in `dev` has `readinessProbe.httpGet.port: 9999`; the app listens on `8080`. Fix it.

<details>
<summary>✅ Solution — reveal after attempting the task</summary>

```bash
# Probe configuration on an existing Pod is immutable. Update the source manifest, then recreate the standalone Pod.
kubectl get pod flaky -n dev -o yaml > flaky.yaml
```

Edit `flaky.yaml`: change `readinessProbe.httpGet.port` to `8080`, and strip `metadata.resourceVersion`, `metadata.uid`, `metadata.creationTimestamp`, and the `status:` block (same cleanup as Task 5.3).

```bash
kubectl replace --force -f flaky.yaml
kubectl get pod flaky -n dev
```

</details>

### Task 5.5 (5 min) — Roll back a bad deployment

Deployment `api` in `dev` was just updated to a broken image tag. Roll back to the previous working revision.

<details>
<summary>✅ Solution — reveal after attempting the task</summary>

```bash
kubectl rollout undo deployment/api -n dev
kubectl rollout status deployment/api -n dev
```

</details>

### Task 5.6 (8 min) — Wire a ConfigMap and prove it took effect

Create ConfigMap `feature-flags` (`NEW_UI=true`) in `dev`. Update Deployment `web` to consume it via `envFrom`, then prove the running Pods actually see the value (not just that the manifest was updated).

<details>
<summary>✅ Solution — reveal after attempting the task</summary>

```bash
kubectl create configmap feature-flags --from-literal=NEW_UI=true -n dev
kubectl set env deployment/web -n dev --from=configmap/feature-flags
kubectl rollout status deployment/web -n dev
kubectl exec -n dev deploy/web -- env | grep NEW_UI
```

</details>

### Task 5.7 (8 min) — Expose an app externally through Ingress

Deployment `store` and Service `store` (port 80) exist in `dev`. Add an Ingress routing `store.local/*` to it, assuming an `nginx` IngressClass is already installed.

<details>
<summary>✅ Solution — reveal after attempting the task</summary>

```bash
kubectl create ingress store-ing -n dev --class=nginx --rule="store.local/*=store:80"
kubectl get ingress store-ing -n dev
```

**Note:** the `/*` here is Ingress path syntax meaning a `Prefix`-type path match (equivalent to `pathType: Prefix, path: /`) — it's interpreted by the Ingress controller, not expanded by your shell as a wildcard.

</details>

### Task 5.8 (10 min) — Diagnose and fix from a cold start

Given only "`checkout` in namespace `shop` is unreachable," find and fix the root cause with no other hints. (Practice this against a deliberately-broken lab you set up yourself, mixing any single fault from Level 3 — the value is in the diagnostic speed, not the specific fix.)
\newpage

## Level 6 — Full Mock Exams

**⏱ Level time budget:** ~6 hours total — three independent 120-minute mock exams (A, B, C). Take them on three separate days, not back to back; same-day fatigue makes the third mock an unreliable signal.

> **Self-scoring note:** Each mock contains 17 tasks, but these are course-created practice tasks. For a simple internal score, treat each fully verified task as 1 point: **12/17 = 70.6%**. This is a study heuristic only, not a prediction of the real CKAD score, because the real exam uses subtask-based scoring and different tasks can contribute different amounts.

> **🌍 Real-world example.** Pilots train on full-motion simulators for exactly the failure mode Level 6 targets here: knowing a procedure in isolation (Level 1–4) is a different skill from executing it correctly at hour two of a high-stakes session, with the clock visible and no instructor to confirm you're on the right track. Timed board exams for medicine and the bar exam use the same principle — the content is mostly familiar by the time you sit them, but simulating the *conditions* (time pressure, no feedback until the end, unfamiliar-shaped questions on familiar material) is what the practice run is actually training. That's why Mock A/B/C intentionally give you no solutions: the real exam won't either.

**How to self-verify a task without a solution key.** Since Mocks A, B, and C deliberately withhold solutions (see Rules, below), use this checklist for every task instead of guessing whether you're "probably right":

1. Re-read the task's stated requirements as a literal checklist — did you satisfy every bullet, not just the main one?
2. Run the task's own "Verify" instruction exactly as worded, and read the actual output — don't assume success because a command didn't error.
3. For anything involving traffic or connectivity, prove both directions the task implies: the allowed path *and* that the disallowed path is actually blocked (a policy that doesn't block anything is a common silent failure).
4. For anything involving a rollout or restart, confirm `kubectl rollout status` reports complete, not just that you ran the command.
5. Re-read the task once more looking specifically for a constraint phrased as a negative ("do not modify the image", "without changing its strategy") — these are graded and easy to violate while fixing the main ask.

If a task fails step 1–5, that's a genuine incomplete — mark it as such in your score rather than rounding up. The whole value of self-grading honestly is that it tells you where to spend the time you have left before the real exam, per the Final Readiness Self-Check in Chapter 10.

**One framing note:** each mock packs in 17 tasks spanning nearly every topic in this guide by design — that's a comprehensive coverage drill, deliberately denser and broader than any single real CKAD attempt is likely to be. Treat "Treat this as a real CKAD attempt" (below) as instructions for *how* to sit it — cold, timed, no solutions — not as a claim that the real exam's specific task count or topic mix will match this one.


# CKAD Mock Exam A

**17 tasks · 120 minutes · Kubernetes 1.35**

**Mock environment prerequisites:** Use a Kubernetes 1.35 practice cluster with a working CNI that enforces NetworkPolicy, an installed IngressClass for Ingress tasks, a usable default StorageClass for PVC tasks, and the namespaces/resources/images explicitly described by each task. Any `myapp:*` image mentioned by a task is assumed pullable or supplied by the mock fixture; image-building tasks explicitly provide their own build context.

**Rules**

* Treat this as a real CKAD attempt.
* All tasks are independent.
* Assume resources/files described as provided already exist.
* Do not look at solutions during the attempt.
* Verify your work before moving on.
* Task wording focuses on outcomes rather than always revealing the Kubernetes mechanism.

---

## 1. TLS-protected application access

**Services & Networking**

Namespace `mock-a` contains:

* Service `web`
* Ready backend Pods
* TLS certificate files `tls.crt` and `tls.key`

Users must access the application through `https://app.local/`.

Configure the cluster so that:

* `/` reaches Service `web` on port `80`.
* TLS terminates at the Ingress.
* Create a TLS Secret from the supplied `tls.crt` and `tls.key` files and use that Secret from the Ingress.
* The cluster's installed Ingress class is used.

Verify the resulting Ingress configuration.

---

## 2. Stateful queue workload

**Application Design & Build**

In namespace `mock-a`, deploy a Redis-based queue system.

Requirements:

* 3 Redis replicas using `redis:7`
* Stable network identity for replicas
* Each replica requires its own `1Gi` persistent volume
* The practice cluster has a usable default StorageClass; use it
* Data must survive an individual Pod restart

Expose the workload using the appropriate Service configuration.

Verify the Pods, PVCs and Service.

---

## 3. Canary release

**Application Deployment**

Namespace `mock-a` contains:

* Deployment `api-stable`
* 3 ready Pods running `myapp:1.0`
* Service `api` selecting `app=api` only
* Stable Pods use label `track=stable`

Deploy version `1.1` as a canary while keeping the existing application available throughout the change.

The resulting Service should have:

* 3 stable Pods
* 1 canary Pod

Verify that all four intended Pods are eligible for Service traffic.

---

## 4. Broken worker

**Observability & Maintenance**

Pod `worker` in `mock-a` is repeatedly restarting.

Investigate the Pod using cluster evidence and determine why it fails.

Restore it to a healthy `Running` state **without changing its image**.

Verify that the corrected container remains running.

---

## 5. Restricted database access

**Services & Networking**

Namespace `mock-a` currently permits unrestricted Pod-to-Pod communication.

Database Pods have:

```text
app=db
```

API Pods have:

```text
app=api
```

Database Pods listen on TCP `5432`.

Change the networking rules so that:

* API Pods can reach database Pods on TCP `5432`.
* Other inbound traffic to database Pods is blocked.
* Unrelated workloads do not gain database access.

Verify both an allowed and blocked connection.

---

## 6. Namespace resource protection

**Environment, Configuration & Security**

Protect namespace `mock-a` from excessive resource consumption.

Configure a namespace-level policy so that:

* At most **10 Pods** may exist.
* Total requested CPU cannot exceed **4 CPU**.

Verify the enforced limits.

---

## 7. Application startup dependency

**Application Design & Build**

Deployment `api-stable` in `mock-a` depends on Service `db`.

The application must not start until the database endpoint is reachable on TCP `5432`.

Implement this startup dependency without modifying the database workload.

Verify the dependency behavior.

---

## 8. Canary rollback

**Application Deployment**

Namespace `mock-a` already contains:

* Stable API Pods running `myapp:1.0` with labels `app=api,track=stable`
* A failed canary workload running `myapp:1.1` with labels `app=api,track=canary`
* Service `api` selecting `app=api`

Restore the application so that:

* Only version `1.0` Pods serve `api`.
* The failed canary has zero active replicas.
* The stable application remains available.

Verify the final Service endpoints.

**This task is independent of Task 3.**

---

## 9. Slow-starting API

**Observability & Maintenance**

Deployment `api` in `mock-a` serves HTTP on port `8080`.

Health endpoint:

```text
/healthz
```

The application can take up to **30 seconds** to initialize.

Configure health checking so that:

* Slow startup does not cause unnecessary restarts.
* A later unhealthy application can be restarted automatically.

Do not change the application image.

Verify the probe configuration.

---

## 10. Service discovery failure

**Services & Networking**

Clients cannot reach Service `db`.

The database Pods are:

* Running
* Ready
* Correctly labeled

Investigate the Service and backend Pods.

Restore Service discovery without modifying the database Pods.

Verify that the Service resolves to the intended backend endpoints.

---

## 11. Limited CI identity

**Environment, Configuration & Security**

Create ServiceAccount:

```text
ci-bot
```

in namespace `mock-a`.

The identity must be able to:

* `get` Deployments
* `list` Deployments

It must **not** be able to modify Deployments or access unrelated resource types.

Implement minimum required permissions.

Verify using:

```bash
kubectl auth can-i
```

---

## 12. Non-overlapping cleanup

**Application Design & Build**

Create a scheduled cleanup workload in namespace `mock-a`.

Requirements:

* Use `busybox`
* Execute `echo cleanup`
* Run every 15 minutes
* A new execution must not start while the previous execution is still running
* Retain only **1 failed Job** history record

Verify the scheduling and history configuration.

---

## 13. Production Kustomize overlay

**Application Deployment**

You are given:

```text
base/deployment.yaml
base/kustomization.yaml
```

Create:

```text
overlays/prod
```

The production overlay must change **only** the Deployment replicas to:

```text
5
```

Do not duplicate the complete base manifest.

Render the overlay and inspect it before applying.

---

## 14. Deprecated API workload

**Observability & Maintenance**

A supplied workload manifest in namespace `mock-a` cannot be created because its Kubernetes API version is no longer served.

Determine the currently supported API version.

Update **only** the `apiVersion` field.

Validate the corrected manifest using a **server-side dry run**.

Do not change the resource specification.

---

## 15. Custom Kubernetes resource

**Environment, Configuration & Security**

The cluster contains a **CustomResourceDefinition for a namespaced custom resource**.

Discover the available custom resource and determine:

* Its resource type
* Its required fields

Create one valid custom resource instance in namespace `mock-a`.

Verify that Kubernetes accepts it and that it can be queried through the appropriate API resource.

---

## 16. Secure worker workload

**Environment, Configuration & Security**

Deployment `worker` in `mock-a` currently runs with excessive privileges.

Harden it so that the application:

* Does not run as root
* Cannot gain additional privileges
* Has all Linux capabilities dropped
* Uses a read-only root filesystem
* Can write temporary files under `/tmp`

Do not modify the application image.

Verify the resulting Pod security configuration.

---

## 17. Build and use an application image

**Application Design & Build**

A directory containing a small application and Dockerfile is provided.

Build the application into an image named `mock-a-app:1.0` and deploy it to namespace `mock-a`.

Requirements:

* Build the supplied image as `mock-a-app:1.0`.
* Do not modify application source code.
* Make the image available to the practice cluster (`kind load docker-image`, `minikube image load`, or the cluster's supplied local registry mechanism).
* Deploy it using a Kubernetes workload.
* Expose it internally through a Service.
* Verify that the application responds successfully.

---

# CKAD Mock Exam B

**17 tasks · 120 minutes · Kubernetes 1.35**

This set deliberately uses different scenarios from Mock A while testing the same overall CKAD competencies.

---

## 1. Configuration injection

**Environment, Configuration & Security**

Create ConfigMap `settings` containing:

```text
MODE=prod
REGION=us-east
LOG_LEVEL=info
```

Create Secret `creds` containing:

```text
username=app
password=s3cret
```

Create Pod `combo` using `busybox`.

The Pod must:

* Run `sleep 3600`
* Make ConfigMap values available as files under `/etc/settings`
* Make both Secret values available as individual environment variables

Verify both configuration mechanisms.

---

## 2. Sidecar log adapter

**Application Design & Build**

Create Pod `metrics-app`.

The main container must periodically append:

```text
raw <timestamp>
```

to:

```text
/var/log/app/metrics.log
```

A second container must consume the same file and write adapted records to its own stdout:

```text
adapted ...
```

Requirements:

* Use a shared `emptyDir`.
* Do not use networking between containers.
* The adapter must be a separate container.

Verify the sidecar output independently.

---

## 3. Blue/green deployment

**Application Deployment**

Service `web` currently selects `app=web,version=blue` and sends traffic to three ready blue Pods running:

```text
myapp:v1
```

Deploy a green version using:

```text
myapp:v2
```

Requirements:

* 3 green replicas
* No interruption while green is prepared
* Switch Service traffic to green
* Verify only green Pods receive Service traffic
* After verification, scale blue to zero

---

## 4. Unschedulable workload

**Observability & Maintenance**

Pod `pending-app` in `mock-b` is stuck in `Pending`.

Investigate the cluster and determine why Kubernetes cannot schedule it.

Correct the configuration so the Pod becomes schedulable without changing its image.

Verify that it reaches `Running`.

---

## 5. Controlled egress and application communication

**Services & Networking**

Namespace `mock-b` contains Pods labeled:

```text
app=frontend
```

and:

```text
app=backend
```

No NetworkPolicy currently restricts this traffic.

Frontend Pods must:

* Reach backend Pods on TCP `8080`
* Continue to resolve DNS
* Have other application-to-application egress restricted
* Backend Pods should accept application traffic only from the frontend Pods on TCP `8080`

Configure the networking rules appropriately.

Verify:

* Frontend → backend on `8080` works.
* An unrelated application cannot reach backend.
* DNS resolution continues to work.

---

## 6. Restricted workload admission

**Environment, Configuration & Security**

Namespace `mock-b` uses Pod Security Admission with the `restricted` profile.

A workload named `restricted-app` is rejected by the namespace security policy.

Investigate the rejection and create a compliant replacement:

```text
restricted-app-safe
```

Do not weaken the namespace security policy.

Verify that the replacement runs successfully.

---

## 7. Daemon workload conversion

**Application Design & Build**

A Deployment named `agent` exists in `mock-b`.

Its Pod template must be preserved, including:

* Image
* Command
* Ports
* Labels

The workload is actually intended to run once on every eligible node.

Replace it with the appropriate Kubernetes workload.

Verify that one Pod is scheduled per eligible node.

---

## 8. Helm lifecycle

**Application Deployment**

A Helm chart is provided at:

```text
./charts/web
```

Install it as release:

```text
mock-web
```

in namespace `mock-b`.

Initial configuration:

```text
replicaCount=2
service.type=ClusterIP
```

Then:

1. Upgrade it to 3 replicas.
2. Verify the new revision.
3. Roll back to the previous revision.
4. Verify the final state.

---

## 9. Multi-container logging

**Observability & Maintenance**

Pod `multi-app` contains:

```text
app
sidecar
```

Retrieve **only the `sidecar` container's logs**.

Do not combine the output of the two containers.

---

## 10. Broken application Service

**Services & Networking**

Service `web` in `mock-b` is reachable on port `80`, but requests do not reach the application.

The backend Pods are healthy and listening on port `8080`.

Investigate the Service configuration and restore connectivity.

Do not modify the application Pods.

Verify the Service-to-Pod connection.

---

## 11. Namespace defaults

**Environment, Configuration & Security**

Configure namespace `mock-b` so that containers without CPU requests receive:

```text
100m
```

No individual container may specify a CPU limit greater than:

```text
1
```

Create a test Pod without CPU settings.

Verify that the default CPU request was applied.

Inspect the namespace policy.

---

## 12. Broken persistent storage

**Application Design & Build**

PVC `data` in `mock-b` remains `Pending`.

The workload does not require preservation of the current claim contents, so recreating the PVC is allowed if the fields that need correction are not safely mutable in place.

Investigate:

* Available StorageClasses
* PVC configuration

Correct the storage configuration so the claim binds successfully. Because the task explicitly says its contents do not need to be preserved, you may delete and recreate the Pending PVC when the required fields cannot be repaired safely in place.

Verify the final PVC status.

---

## 13. Paused rollout

**Application Deployment**

Deployment `web` in `mock-b` is partway through an image update.

Inspect the Deployment and its ReplicaSets.

Temporarily stop the rollout from progressing.

Determine which ReplicaSet represents the previous revision and which represents the new revision.

Resume the rollout and verify completion.

---

## 14. Debugging a shell-less container

**Observability & Maintenance**

Pod `distroless-app` contains a container named:

```text
app
```

The container has no shell.

Investigate the running container using Kubernetes debugging capabilities.

Do not:

* Replace the application image
* Modify the original container image
* Restart the application unnecessarily

Use an ephemeral debugging container to inspect its process or networking state.

---

## 15. Broken HTTP routing

**Services & Networking**

Requests to:

```text
shop.example.com/api
```

currently return HTTP 404.

The backend Service is healthy and listens on port `8080`.

Investigate the existing Ingress configuration.

Restore routing so:

```text
/api
```

and deeper paths beneath it reach the API Service.

Verify the final Ingress rules.

---

## 16. Logs-only RBAC

**Environment, Configuration & Security**

Create a ServiceAccount in `mock-b` for a support engineer.

The identity must be able to retrieve Pod logs.

It must **not** be able to retrieve the full Pod objects.

Implement the minimum RBAC permissions required.

Verify both allowed and denied operations with:

```bash
kubectl auth can-i
```

---

## 17. One-off Job

**Application Design & Build**

A data migration needs to run exactly once.

Create the appropriate Kubernetes workload in `mock-b`.

Requirements:

* Use `busybox`
* Execute `echo migration-complete`
* Complete successfully
* Must not run continuously like a Deployment
* Completion status must be inspectable

Verify Kubernetes records the successful completion.

---

# CKAD Mock Exam C

**17 tasks · 120 minutes · Kubernetes 1.35**

Mock C is deliberately more troubleshooting-heavy. The goal is to make you **inspect → diagnose → choose the mechanism → fix → verify**, rather than simply execute a named Kubernetes command.

---

## 1. Service has no ready backends

**Application Observability & Maintenance**

In namespace `mock-c`, Deployment `frontend` has several running Pods and Service `frontend` exists.

Users report that requests to the Service fail.

Investigate the Deployment, Pods, Service, and endpoint information.

Restore the Service so that traffic reaches the intended healthy application Pods.

Do not change the application image.

Verify the Service has the expected ready endpoints.

---

## 2. Readiness vs. liveness

**Application Observability & Maintenance**

Deployment `catalog` in `mock-c`:

* Listens on port `8080`
* Exposes `/ready`
* Exposes `/health`
* Can take approximately 20 seconds to initialize

Configure health checking so that:

* Traffic is withheld until the application is ready.
* A later application failure causes the container to restart.
* Normal slow startup does not cause premature restarts.

Verify both probes and resulting Pod readiness.

---

## 3. Node placement

**Application Design & Build**

Deployment `batch-worker` in `mock-c` must run only on nodes labeled:

```text
workload=batch
```

Modify the workload so that its Pods are scheduled only onto appropriate nodes.

Verify the resulting scheduling constraints.

Do not modify node labels.

---

## 4. Tolerating a dedicated node

**Application Design & Build**

A node in the cluster is dedicated to logging workloads and has the taint:

```text
dedicated=logging:NoSchedule
```

Deployment `log-collector` in `mock-c` must be able to run on that node.

Modify the workload so that it tolerates the existing taint.

Do not remove or modify the node taint.

Verify the Pod can be scheduled appropriately.

---

## 5. ConfigMap update not reflected

**Environment, Configuration & Security**

Deployment `config-app` in `mock-c` consumes ConfigMap `app-config` as environment variables.

The ConfigMap has been updated, but the application is still seeing the previous configuration.

Investigate how the configuration is consumed by the Deployment.

Restore the expected configuration without changing the ConfigMap's current values.

Verify the application Pod receives the updated configuration.

---

## 6. Secret troubleshooting

**Environment, Configuration & Security**

Pod `payments` in `mock-c` fails to start because a required database credential is unavailable.

Secret `db-creds` already exists.

The application expects:

```text
DB_USER
DB_PASSWORD
```

Investigate the Pod specification and Secret.

Correct the configuration so the application receives the required values.

Do not recreate or modify the Secret.

Verify the Pod starts successfully.

---

## 7. Resource request investigation

**Observability & Maintenance**

Deployment `worker` in `mock-c` has Pods that remain `Pending`.

The cluster has available CPU overall, but no other scheduling constraint is intentionally responsible for the failure; the Pod's CPU request is too large for any single eligible node.

Inspect the Pod events and resource requests.

Correct the workload so its Pods can be scheduled while preserving its required CPU limit.

Verify successful scheduling.

---

## 8. Container filesystem

**Environment, Configuration & Security**

Deployment `reporter` in `mock-c` must not be able to modify its container image filesystem.

The application nevertheless needs to create temporary files under:

```text
/tmp
```

Configure the workload so that:

* The root filesystem is read-only.
* `/tmp` remains writable.
* No application image changes are required.

Verify the resulting security and volume configuration.

---

## 9. Multi-container startup ordering

**Application Design & Build**

Pod `processor` in `mock-c` has:

* An application container
* A setup operation that must create `/work/ready` containing the text `ready`

The application must not start until that setup operation has successfully completed.

The setup operation should run once before the main application starts, and both containers must be able to access `/work`.

Implement the correct container structure.

Verify that the setup operation completes before the application container starts.

---

## 10. Deployment history and rollback

**Application Deployment**

Deployment `orders` in `mock-c` has undergone several revisions.

The current revision is unhealthy.

Inspect the Deployment history and identify the previous known-good revision.

Roll the Deployment back to that revision.

Verify:

* The expected image is restored.
* The rollout completes successfully.
* The Deployment reports a healthy rollout.

Do not manually recreate the Deployment.

---

## 11. CronJob concurrency and history

**Application Deployment**

CronJob `report` in `mock-c` currently allows overlapping executions and retains more history than required.

The requirement is:

* Only one Job may run at a time.
* Retain the last **1 failed Job** history record.
* Retain the last **2 successful Job** history records.

Modify the CronJob to satisfy these operational requirements.

Verify the resulting Job-history and concurrency behavior.

---

## 12. PVC mounted at the wrong location

**Application Design & Build**

Standalone Pod `storage-app` in `mock-c` has a bound PVC named `data`.

The application expects persistent data at:

```text
/var/lib/app
```

The Pod starts successfully, but application data is being written somewhere else.

Inspect the PVC and Pod volume configuration.

Correct the Pod so the existing PVC is mounted at the required path. The Pod may be recreated; do not recreate the PVC.

Verify the volume mount.

---

## 13. NetworkPolicy with namespace selection

**Services & Networking**

Namespace `mock-c` contains database Pods labeled:

```text
app=db
```

Namespace `frontend-prod` exists and contains application Pods labeled `app=frontend`. No other NetworkPolicy currently grants ingress to the database Pods. Only those application Pods from `frontend-prod` should be allowed to connect to the database on TCP `5432`.

Other namespaces must not be able to access the database.

Configure the required network policy. Use the namespace's standard `kubernetes.io/metadata.name=frontend-prod` label for namespace selection and the `app=frontend` Pod label in the same peer rule.

Verify:

* An allowed connection from an `app=frontend` Pod in `frontend-prod`
* A blocked connection from an `app=frontend` Pod in another namespace

---

## 14. RBAC permission debugging

**Environment, Configuration & Security**

ServiceAccount `deployer` in namespace `mock-c` is used by a deployment automation process.

The automation must:

* `get`, `list`, and `watch` Deployments
* `get` Pods
* Read Pod logs

It currently receives authorization errors.

Inspect its existing Role/RoleBinding configuration.

Correct the permissions using the minimum required privileges.

Verify allowed and denied operations with:

```bash
kubectl auth can-i
```

---

## 15. Helm configuration investigation

**Application Deployment**

Helm release `inventory` is installed in namespace `mock-c`.

The application currently runs with an incorrect replica count and Service configuration.

Determine the release's current values and identify which chart values control:

* Replica count
* Service type

Perform an upgrade using the appropriate values.

Verify the resulting Helm release and Kubernetes resources.

Do not modify the chart itself.

---

## 16. Kustomize patch

**Application Deployment**

The following base configuration is provided:

```text
base/
  deployment.yaml
  service.yaml
  kustomization.yaml
```

Create:

```text
overlays/staging/
```

The staging environment must:

* Change the Deployment image to `myapp:staging`
* Change replicas to `2`
* Leave the base files untouched

Use an overlay/patch rather than copying the complete Deployment.

Render the final manifests and verify the changes before applying.

---

## 17. CRD discovery and troubleshooting

**Environment, Configuration & Security**

A CustomResourceDefinition defining a **namespaced custom resource** is installed for the cluster, and a supplied custom resource for namespace `mock-c` cannot be created.

The manifest contains an invalid field.

Your task is to:

1. Discover the CRD and its schema.
2. Determine which fields are valid.
3. Correct the supplied custom resource.
4. Create it successfully.
5. Verify that the resulting custom resource exists.

Do not modify or delete the CRD.

---

# Final combined coverage

| CKAD Area                | Mock A | Mock B | Mock C |
| ------------------------ | ------ | ------ | ------ |
| Container image/build    | ✅     | —     | —     |
| Deployment               | ✅     | ✅     | ✅     |
| StatefulSet              | ✅     | —     | —     |
| DaemonSet                | —     | ✅     | —     |
| Job                      | —     | ✅     | —     |
| CronJob                  | ✅     | —     | ✅     |
| Init container           | ✅     | —     | ✅     |
| Sidecar                  | —     | ✅     | —     |
| Persistent storage       | ✅     | ✅     | ✅     |
| Ephemeral storage        | ✅     | ✅     | ✅     |
| Canary                   | ✅     | —     | —     |
| Blue/Green               | —     | ✅     | —     |
| Rolling update           | —     | ✅     | —     |
| Rollback                 | ✅     | —     | ✅     |
| Helm                     | —     | ✅     | ✅     |
| Kustomize                | ✅     | —     | ✅     |
| API deprecation          | ✅     | —     | —     |
| CRD                      | ✅     | —     | ✅     |
| Probes                   | ✅     | —     | ✅     |
| Logs                     | ✅     | ✅     | —     |
| Ephemeral debugging      | —     | ✅     | —     |
| RBAC                     | ✅     | ✅     | ✅     |
| Pod Security             | —     | ✅     | —     |
| SecurityContext          | ✅     | ✅     | ✅     |
| ResourceQuota            | ✅     | —     | —     |
| LimitRange               | —     | ✅     | —     |
| NetworkPolicy ingress    | ✅     | —     | ✅     |
| NetworkPolicy egress/DNS | —     | ✅     | —     |
| Namespace selector       | —     | —     | ✅     |
| Service troubleshooting  | ✅     | ✅     | ✅     |
| Ingress                  | ✅     | ✅     | —     |
| Node placement           | —     | —     | ✅     |
| Taints/tolerations       | —     | —     | ✅     |
| ConfigMap                | —     | ✅     | ✅     |
| Secrets                  | ✅     | ✅     | ✅     |

### The three mocks now have a deliberate progression

**Mock A — Broad CKAD coverage**
Tests the major Kubernetes building blocks and core CKAD mechanisms.

**Mock B — Deployment/operations heavy**
Tests Helm, blue-green, DaemonSets, Jobs, ephemeral debugging, PSA, rollout operations and more operational scenarios.

**Mock C — Troubleshooting heavy**
Tests whether you can actually diagnose Kubernetes rather than merely recognize which command the question is asking for.

**17 × 3 = 51 independent CKAD scenarios, 6 hours of timed practice.**

The goal should be to eventually complete each 17-task mock within **120 minutes**, not simply solve all 51 without a timer.

**Exam Tips — Chapter 9**

- Attempt each task before opening its answer.
- In Level 3, inspect evidence for the symptom: Events for scheduling, logs for process exits, and selectors and EndpointSlices for Service routing.
- In Levels 5–6, note which topics cost you time and revisit those labs.

## Chapter Summary

| Level | Focus | Ready to move on when |
| --- | --- | --- |
| 1 — Core workloads | Namespace, Pod, Deployment, labels, Service | You can trace a request to the right Pods and keep a manifest in sync. |
| 2 — Application operations | Config, resources, health, release, batch | You can update the site and explain what changes in running Pods. |
| 3 — Troubleshooting | Reproducible failures | You identify causes from Events, logs, and live state before fixing them. |
| 4 — Operations requests | Release, RBAC, incident, optional ingress/HPA/storage | Your saved files and live site agree, and you can prove client behavior. |
| 5 — Timed tasks | CKAD speed | You consistently finish within each target. |
| 6 — Mock exams | Full simulation | You reach at least 12/17 on each mock as a personal practice benchmark. |

**Next:** Chapter 10 — CKAD Study & Exam Plan ties every chapter in this guide into one weight-proportional study schedule and a final exam-day checklist.
\newpage
