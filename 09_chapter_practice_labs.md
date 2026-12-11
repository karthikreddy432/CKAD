---
chapter: 9
title: Kubernetes Practice & CKAD Labs
weight: 9
estimated_time: 20-26 hours across all six levels
label: Practice
---
# Chapter 9 — Kubernetes Practice & CKAD Labs

Use a disposable cluster and complete Levels 1–4 in order. Unless a task explicitly names another namespace, namespaced resources belong in `learn-k8s`; the levels reuse one `storefront` Deployment, Service, and client there. Keep your YAML files and use `-n learn-k8s` on namespaced commands. Attempt each task before opening its answer.

The core path covers common work: deploy an app, route traffic, change configuration, set resources and probes, release and roll back, and diagnose failures. Level 4 adds access control, Helm and Kustomize releases, namespace guardrails, node placement and maintenance, and optional Ingress, HPA, storage, and StatefulSet tasks. Each optional task states the cluster support it needs.

The last tasks of each level (1.8–1.11, 2.9–2.14, Labs 3.9–3.16, and 4.9–4.15) cover everyday work that the core path does not: labels and output formats, shells and file copies, generated YAML, Service types, init and sidecar containers, environment injection, graceful shutdown, release history, Job controls, memory and probe failures, quotas, finalizers, Helm, Kustomize, placement, node drains, StatefulSets, and DaemonSets. Do them after the earlier tasks in the same level, and follow the cleanup commands each one gives.

**Before Level 1:** You need a disposable cluster, `kubectl`, `curl`, a terminal editor, and access to the `nginx:1.27` and `busybox:1.36` images. If Docker and kind are installed, `kind create cluster --name k8s-labs` creates a local cluster; `minikube start` is another option if minikube is installed. Confirm the context with `kubectl config current-context` and wait for Ready nodes with `kubectl get nodes`. Check `kubectl auth can-i create namespaces` and `kubectl auth can-i create deployments -n default`. Task 1.1 creates `learn-k8s`. On a small cluster, reduce replica counts when node capacity cannot fit the requested resources; inspect Pod Events to confirm that is the cause.

**Extras for later tasks:** Task 4.9 needs the `helm` CLI (Helm 3 or newer). Task 4.13 needs a cluster with at least two schedulable nodes; for kind, a config with one `control-plane` and two `worker` nodes works. Lab 3.16 needs Kubernetes 1.25 or newer for ephemeral containers; `kubectl version` shows your client and server versions.

## Level 1 — Get an application running and reachable

### Task 1.1 — Check the cluster and create a workspace

**Do:** Find your current context and namespace, list nodes, and create `learn-k8s`. List Pods there and across all namespaces. Confirm you are looking at the intended cluster before making changes.

**Check:** The namespace exists; you can explain why `kubectl get pods` may be empty while `kubectl get pods -A` is not.

<details><summary>Example</summary>

~~~bash
kubectl config current-context
kubectl config view --minify -o jsonpath='{.contexts[0].context.namespace}'; echo
kubectl get nodes
kubectl create namespace learn-k8s
kubectl get pods -n learn-k8s
kubectl get pods -A
~~~

An unqualified namespaced command uses the context's current namespace. If the command above prints a blank line, the current namespace is `default`. Use `-n learn-k8s` for the rest of these levels so changing context cannot silently redirect your commands.
</details>

### Task 1.2 — Inspect a running Pod

**Do:** In namespace `learn-k8s`, start a temporary Pod `image-check` with `nginx:1.27`. Inspect its image, node, IP, logs, and Events. Port-forward port 80 to your computer and request `/`. Then delete the Pod. Observe whether anything replaces it.

**Check:** You receive an HTTP response; no new `image-check` Pod appears after deletion.

<details><summary>Example</summary>

~~~bash
kubectl run image-check -n learn-k8s --image=nginx:1.27 --port=80 --restart=Never
kubectl wait -n learn-k8s --for=condition=Ready pod/image-check --timeout=120s
kubectl get pod image-check -n learn-k8s -o wide
kubectl describe pod image-check -n learn-k8s
kubectl port-forward -n learn-k8s pod/image-check 8080:80
~~~

While port-forwarding runs, use another terminal to request the page and inspect the access log:

~~~bash
curl http://127.0.0.1:8080/
kubectl logs image-check -n learn-k8s
~~~

Stop the port-forward. In one terminal, run `kubectl get pods -n learn-k8s -w`; in another, run `kubectl delete pod image-check -n learn-k8s`. Stop the watch after the Pod is deleted. A standalone Pod has no controller to replace it.
</details>

### Task 1.3 — Put the app under a controller

**Do:** Save a Deployment manifest as `storefront.yaml` in your working directory for namespace `learn-k8s`. Run `nginx:1.27` with two replicas and label `app=storefront`. Apply it, identify its ReplicaSet and Pods, then delete one owned Pod. Watch the replacement become Ready. Use `kubectl explain deployment.spec.template` if you need to discover the field structure.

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
# Stop the watch with Ctrl+C once both replicas are Ready.
kubectl get deployment storefront -n learn-k8s -w
~~~

The Deployment owns a ReplicaSet, which maintains the desired number of Pods. Changing `spec.template` later creates a new ReplicaSet.
</details>

### Task 1.4 — Connect a Service to the Pods

**Do:** In namespace `learn-k8s`, append a ClusterIP Service `storefront` to `storefront.yaml`, after a `---` YAML document separator. It should select `app=storefront`, listen on port 80, and target port 80. Apply it. Compare the Service selector with Pod labels and inspect its ready EndpointSlice addresses.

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

**Do:** In namespace `learn-k8s`, change Deployment `spec.replicas` in `storefront.yaml` to three and apply it. Inspect Deployment status and EndpointSlices. Delete one `storefront` Pod again and watch capacity recover. Compare desired, ready, and available replica counts.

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

**Starting state:** Three Ready `storefront` Pods and the `client` Pod from Tasks 1.5–1.6, all in namespace `learn-k8s`.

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

### Task 1.8 — Find and group objects with labels and output formats

**Starting state:** Three Ready `storefront` Pods, the `storefront` Service, and the `client` Pod in namespace `learn-k8s`.

**Do:** Add the label `tier=web` to the three `storefront` Pods using a label selector, and the annotation `owner=practice-team` to the Deployment. List Pods with their labels, with `app` and `tier` as extra columns, and filtered by an equality selector, a set-based selector, and a "label is absent" selector. Print Pod name, Pod IP, and node for the `storefront` Pods with custom columns and with JSONPath. Then pick one `storefront` Pod, remove its `app` label, and watch what the Deployment and the Service do. Delete that detached Pod when you finish inspecting it.

**Check:** You can explain why the Pod without an `app` label stops receiving Service traffic yet keeps running, why a replacement appears, and why the replacement does not carry `tier=web`.

<details><summary>Example</summary>

~~~bash
kubectl label pods -n learn-k8s -l app=storefront tier=web
kubectl annotate deployment storefront -n learn-k8s owner=practice-team
kubectl get pods -n learn-k8s --show-labels
kubectl get pods -n learn-k8s -L app,tier
kubectl get pods -n learn-k8s -l 'app=storefront,tier=web'
kubectl get pods -n learn-k8s -l 'tier in (web,api)'
kubectl get pods -n learn-k8s -l '!tier'
kubectl get pods -n learn-k8s --field-selector=status.phase=Running
kubectl get pods -n learn-k8s -l app=storefront --sort-by=.metadata.creationTimestamp
kubectl get pods -n learn-k8s -l app=storefront -o custom-columns=NAME:.metadata.name,IP:.status.podIP,NODE:.spec.nodeName
kubectl get pods -n learn-k8s -l app=storefront -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.status.podIP}{"\n"}{end}'
# Choose one storefront Pod name from the list above:
kubectl label pod STOREFRONT_POD_NAME -n learn-k8s app-
kubectl get pods -n learn-k8s -L app,tier
kubectl get endpointslice -n learn-k8s -l kubernetes.io/service-name=storefront -o yaml
kubectl delete pod STOREFRONT_POD_NAME -n learn-k8s
kubectl rollout status deployment/storefront -n learn-k8s --timeout=120s
~~~

`-l '!tier'` should list only `client`. A ReplicaSet finds its Pods by label, so a Pod that loses `app` is released and a replacement is created, while the detached Pod keeps running outside the Service's endpoints. Engineers use this to isolate a misbehaving Pod for debugging without losing capacity. A label added with `kubectl label pod` exists only on that Pod; to label every future replica, change `spec.template.metadata.labels` in the file.
</details>

### Task 1.9 — Work inside a running container

**Starting state:** Three Ready `storefront` Pods and the `client` Pod in namespace `learn-k8s`.

**Do:** Open an interactive shell in the `web` container of one `storefront` Pod and find the file that makes nginx listen on port 80. Run one command non-interactively with `kubectl exec`. Copy that nginx configuration file to your computer and copy a small local file into the Pod's `/tmp`. Follow the Pod's logs while `client` sends requests, then read only the last five minutes. Delete the Pod and check whether the copied file survived.

**Check:** Your local copy of the config contains the `listen` line, `/tmp/note.txt` existed in the Pod you copied it to, and it is missing from the replacement Pods.

<details><summary>Example</summary>

~~~bash
POD=$(kubectl get pods -n learn-k8s -l app=storefront -o jsonpath='{.items[0].metadata.name}')
echo "$POD"
kubectl exec -it -n learn-k8s "$POD" -c web -- sh
# Inside the shell run: cat /etc/nginx/conf.d/default.conf, then exit.
kubectl exec -n learn-k8s "$POD" -c web -- nginx -v
kubectl cp -c web learn-k8s/"$POD":/etc/nginx/conf.d/default.conf ./default.conf
grep listen default.conf
echo "practice note" > note.txt
kubectl cp -c web note.txt learn-k8s/"$POD":/tmp/note.txt
kubectl exec -n learn-k8s "$POD" -c web -- cat /tmp/note.txt
kubectl logs -n learn-k8s "$POD" -c web -f
~~~

While the log stream runs, use a second terminal to run `kubectl exec -n learn-k8s client -- wget -qO- http://storefront/` a few times. Not every request reaches this Pod, so repeat until you see entries. Stop the stream with Ctrl+C, then continue:

~~~bash
kubectl logs -n learn-k8s "$POD" -c web --since=5m
kubectl delete pod "$POD" -n learn-k8s
kubectl rollout status deployment/storefront -n learn-k8s --timeout=120s
kubectl exec -n learn-k8s deployment/storefront -c web -- cat /tmp/note.txt
~~~

The last command should fail because the file lived in the old container's filesystem. `-it` allocates an interactive terminal, `-c` selects a container (required when a Pod has more than one), and `--` separates kubectl flags from the command to run. `kubectl cp` needs `tar` inside the image; for images without a shell or `tar`, see Lab 3.16. Fix real problems in the image, manifest, or ConfigMap, because changes made inside a running container disappear when the Pod is replaced.
</details>

### Task 1.10 — Generate manifests and look up fields

**Do:** In namespace `learn-k8s`, without hand-writing YAML, generate a Deployment named `catalog` (image `nginx:1.27`, two replicas, container port 80) and a matching ClusterIP Service on port 80, and save both documents in `catalog.yaml`. Check whether the generated file contains `metadata.namespace: learn-k8s`. Use `kubectl explain` to look up the fields of a probe's `httpGet` and of a Deployment's rolling-update settings, and `kubectl api-resources` to find a resource's short name and whether it is namespaced. Ask the API server to validate the file without creating anything, then apply it, confirm the Service has backends, and delete everything the file created.

**Check:** `catalog.yaml` holds two documents, server-side validation succeeds, and the Service has two ready backends before you delete the objects.

<details><summary>Example</summary>

~~~bash
kubectl create deployment catalog -n learn-k8s --image=nginx:1.27 --replicas=2 --port=80 --dry-run=client -o yaml > catalog.yaml
echo '---' >> catalog.yaml
kubectl create service clusterip catalog -n learn-k8s --tcp=80:80 --dry-run=client -o yaml >> catalog.yaml
grep -n namespace catalog.yaml
kubectl explain pod.spec.containers.livenessProbe.httpGet
kubectl explain deployment.spec.strategy.rollingUpdate
kubectl api-resources | grep -E 'NAME|deployments|configmaps'
kubectl apply -n learn-k8s -f catalog.yaml --dry-run=server
kubectl apply -n learn-k8s -f catalog.yaml
kubectl rollout status deployment/catalog -n learn-k8s --timeout=120s
kubectl get endpointslice -n learn-k8s -l kubernetes.io/service-name=catalog -o yaml
kubectl delete -n learn-k8s -f catalog.yaml
~~~

The `grep` should print nothing: generated manifests do not carry the namespace you passed with `-n`, so pass `-n` when you apply or add `metadata.namespace` yourself. Delete the `creationTimestamp: null` and `status: {}` lines before keeping a generated file. `--dry-run=client` only renders locally; `--dry-run=server` runs validation and admission on the API server without saving anything. `create service clusterip` selects `app=catalog`, which matches the label `create deployment` gives its Pods. During an exam or an incident, generated YAML plus `kubectl explain` is faster than remembering field names.
</details>

### Task 1.11 — Choose a Service type and use named ports

**Starting state:** `storefront.yaml` from Task 1.6 with three replicas, and the `client` Pod in namespace `learn-k8s`.

**Do:** Give the container port in `storefront.yaml` the name `http` and apply it. Save `storefront-extra.yaml` with two more Services that select `app=storefront`: `storefront-nodeport` (type NodePort, `targetPort: http`) and `storefront-headless` (`clusterIP: None`). From `client`, request the page through a node's internal IP and the assigned node port. Compare the DNS answers for `storefront` and `storefront-headless`. Explain when you would choose ClusterIP, NodePort, LoadBalancer, headless, and ExternalName Services. Delete the two extra Services afterward.

**Check:** The NodePort request returns the page, `storefront-headless` resolves to the Pod IPs (three addresses) while `storefront` resolves to one Service IP, and `storefront.yaml` records the named port.

<details><summary>Example</summary>

Change the container port under container `web` in `storefront.yaml`:

~~~yaml
        ports:
        - name: http
          containerPort: 80
~~~

Save as `storefront-extra.yaml`:

~~~yaml
apiVersion: v1
kind: Service
metadata: {name: storefront-nodeport, namespace: learn-k8s}
spec:
  type: NodePort
  selector: {app: storefront}
  ports:
  - {name: http, port: 80, targetPort: http}
---
apiVersion: v1
kind: Service
metadata: {name: storefront-headless, namespace: learn-k8s}
spec:
  clusterIP: None
  selector: {app: storefront}
  ports:
  - {name: http, port: 80, targetPort: http}
~~~

~~~bash
kubectl apply -f storefront.yaml
kubectl rollout status deployment/storefront -n learn-k8s --timeout=120s
kubectl apply -f storefront-extra.yaml
kubectl get service -n learn-k8s
NODE_IP=$(kubectl get nodes -o jsonpath='{.items[0].status.addresses[?(@.type=="InternalIP")].address}')
NODE_PORT=$(kubectl get service storefront-nodeport -n learn-k8s -o jsonpath='{.spec.ports[0].nodePort}')
kubectl exec -n learn-k8s client -- wget -qO- -T3 http://$NODE_IP:$NODE_PORT/
kubectl exec -n learn-k8s client -- nslookup storefront
kubectl exec -n learn-k8s client -- nslookup storefront-headless
kubectl delete -f storefront-extra.yaml
~~~

ClusterIP is reachable only inside the cluster. NodePort opens the same port (30000–32767 by default) on every node on top of a ClusterIP. LoadBalancer asks a cloud provider or an add-on such as MetalLB for an external address and stays `<pending>` on a plain local cluster. A headless Service has no virtual IP, so DNS returns the Pod IPs directly; StatefulSets rely on this (Task 4.14). ExternalName is a DNS alias to a name outside the cluster. Reaching a NodePort from your laptop depends on the cluster (kind needs port mappings; minikube offers `minikube service`), which is why this task tests from inside the cluster. A named port lets Services and probes refer to `http` so the number changes in one place.
</details>

\newpage

## Level 2 — Make the app safe to change

Continue using `storefront` and `client` in `learn-k8s`. Each task that changes the Deployment updates the same `storefront.yaml`; keep every field added in earlier tasks unless asked to change it.

### Task 2.1 — Give the scheduler a realistic resource budget

**Do:** In namespace `learn-k8s`, set per-container CPU request `50m` and limit `250m`, memory request `64Mi` and limit `256Mi`. Apply. Inspect one Pod's declared values and the Deployment's rollout. Explain why a request can prevent scheduling even when actual usage is low.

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

**Do:** In namespace `learn-k8s`, save `content.yaml` with ConfigMap `storefront-content` containing `index.html` = `Storefront v1`. Edit the Deployment document in `storefront.yaml` to mount it over nginx's web directory. Apply the ConfigMap before updating the Deployment. Request the page from `client`. Change the text to `Storefront v2`, apply, then restart the Deployment for a predictable update and verify the Service serves v2.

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

**Starting state:** `content.yaml` and `storefront.yaml` from Task 2.2; three Ready `storefront` Pods in namespace `learn-k8s`. `storefront.yaml` contains both the Deployment and Service documents.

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

**Do:** In namespace `learn-k8s`, add readiness and liveness HTTP checks for `/` on port 80. Set readiness period to 5 seconds and liveness period to 10 seconds. Roll out. Temporarily change only the readiness path in your file to `/missing`, apply, and inspect old and new Pods plus EndpointSlices. Restore `/` and apply again. Explain why unready new Pods do not necessarily remove all Service backends during a rolling update.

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

**Do:** In namespace `learn-k8s`, set rolling update strategy to `maxSurge: 1` and `maxUnavailable: 0` in the Deployment document of `storefront.yaml`. Change its image to `nginx:1.27-alpine`, apply, watch rollout and verify the Service. Then deliberately set the live image to `nginx:this-tag-does-not-exist`. Inspect the failed Pods and rollout, undo it, and compare the working live image with the file.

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
kubectl apply -n learn-k8s -f inventory-job.yaml
kubectl wait -n learn-k8s --for=condition=Complete job/inventory-once --timeout=120s
kubectl logs -n learn-k8s job/inventory-once
kubectl create cronjob inventory-hourly -n learn-k8s --image=busybox:1.36 --schedule='0 * * * *' --dry-run=client -o yaml -- echo 'inventory complete' > inventory-cron.yaml
# Add concurrencyPolicy: Forbid under CronJob spec.
kubectl apply -n learn-k8s -f inventory-cron.yaml
kubectl create job inventory-now -n learn-k8s --from=cronjob/inventory-hourly
kubectl wait -n learn-k8s --for=condition=Complete job/inventory-now --timeout=120s
kubectl logs -n learn-k8s job/inventory-now
~~~

A Deployment keeps a process running; a Job finishes when its work succeeds. Forbid affects overlapping scheduled runs, not manually created Jobs. Manifests generated with `--dry-run=client` do not carry the namespace you passed with `-n`, so apply them with `-n learn-k8s`; otherwise the objects land in your context's current namespace and the later `wait` and `logs` commands cannot find them.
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

### Task 2.9 — Wait for a dependency with an init container

**Starting state:** `storefront` and its Service are healthy in namespace `learn-k8s`. This task creates a separate Pod there and does not change `storefront.yaml`.

**Do:** Save `init-demo.yaml` for Pod `init-demo`. An init container `wait-for-api` (`busybox:1.36`) must keep requesting `http://storefront-api/` until it succeeds, saving the response to a shared `emptyDir`. The main container `app` then prints the saved page and sleeps. Apply it while the Service `storefront-api` does not exist and observe the Pod status and the init container's logs. Then create that Service in front of the `storefront` Pods and watch the Pod continue.

**Check:** The Pod shows `Init:0/1` while the dependency is missing, and after the Service exists the `app` container logs the page.

<details><summary>Example</summary>

~~~yaml
apiVersion: v1
kind: Pod
metadata: {name: init-demo, namespace: learn-k8s}
spec:
  initContainers:
  - name: wait-for-api
    image: busybox:1.36
    command: ["sh", "-c", "until wget -q -T2 -O /work/page.html http://storefront-api/; do echo waiting for storefront-api; sleep 2; done; echo dependency ready"]
    volumeMounts: [{name: work, mountPath: /work}]
  containers:
  - name: app
    image: busybox:1.36
    command: ["sh", "-c", "cat /work/page.html; sleep 36000"]
    volumeMounts: [{name: work, mountPath: /work}]
  volumes:
  - name: work
    emptyDir: {}
~~~

~~~bash
kubectl apply -f init-demo.yaml
kubectl get pod init-demo -n learn-k8s
kubectl logs init-demo -n learn-k8s -c wait-for-api --tail=5
kubectl describe pod init-demo -n learn-k8s
kubectl expose deployment storefront -n learn-k8s --name=storefront-api --port=80 --target-port=80
kubectl wait -n learn-k8s --for=condition=Ready pod/init-demo --timeout=120s
kubectl logs init-demo -n learn-k8s -c app
kubectl delete pod init-demo -n learn-k8s
kubectl delete service storefront-api -n learn-k8s
~~~

Init containers run one at a time and must finish successfully before any app container starts, so the Pod is not Ready until they do. Use them to wait for a dependency, prepare files, or run a migration step. A failing init container is retried according to the Pod's restart policy, and its logs need `-c` because `kubectl logs` defaults to an app container.
</details>

### Task 2.10 — Inject settings and credentials as environment variables

**Starting state:** Namespace `learn-k8s` exists. This task creates its own objects and does not change `storefront.yaml`.

**Do:** Create a ConfigMap `app-settings` from an env file containing `LOG_LEVEL=info` and `FEATURE_BANNER=on`. Create a Secret `db-credentials` with `DB_USER=appuser` and `DB_PASSWORD=practice-only`. Save Pod `env-demo` (`busybox:1.36`, `sleep 36000`) that loads every key of the ConfigMap with `envFrom` using the prefix `APP_`, and takes `DB_USER` and `DB_PASSWORD` individually from the Secret. Verify the values without printing the password. Change `LOG_LEVEL` to `debug` in the ConfigMap, check the running Pod, then recreate the Pod and check again.

**Check:** `APP_LOG_LEVEL` and `APP_FEATURE_BANNER` appear in the Pod, the password is present but never printed, the old Pod still reports `info` after the ConfigMap edit, and the recreated Pod reports `debug`.

<details><summary>Example</summary>

~~~yaml
apiVersion: v1
kind: Pod
metadata: {name: env-demo, namespace: learn-k8s}
spec:
  containers:
  - name: box
    image: busybox:1.36
    command: ["sleep", "36000"]
    envFrom:
    - configMapRef: {name: app-settings}
      prefix: APP_
    env:
    - name: DB_USER
      valueFrom:
        secretKeyRef: {name: db-credentials, key: DB_USER}
    - name: DB_PASSWORD
      valueFrom:
        secretKeyRef: {name: db-credentials, key: DB_PASSWORD}
~~~

~~~bash
printf 'LOG_LEVEL=info\nFEATURE_BANNER=on\n' > settings.env
kubectl create configmap app-settings -n learn-k8s --from-env-file=settings.env
kubectl create secret generic db-credentials -n learn-k8s --from-literal=DB_USER=appuser --from-literal=DB_PASSWORD=practice-only
kubectl apply -f env-demo.yaml
kubectl wait -n learn-k8s --for=condition=Ready pod/env-demo --timeout=120s
kubectl exec -n learn-k8s env-demo -- sh -c 'echo "$APP_LOG_LEVEL $APP_FEATURE_BANNER $DB_USER"; test -n "$DB_PASSWORD" && echo password-present'
kubectl get secret db-credentials -n learn-k8s -o jsonpath='{.data.DB_USER}' | base64 -d; echo
kubectl patch configmap app-settings -n learn-k8s -p '{"data":{"LOG_LEVEL":"debug"}}'
kubectl exec -n learn-k8s env-demo -- printenv APP_LOG_LEVEL
kubectl delete pod env-demo -n learn-k8s
kubectl apply -f env-demo.yaml
kubectl wait -n learn-k8s --for=condition=Ready pod/env-demo --timeout=120s
kubectl exec -n learn-k8s env-demo -- printenv APP_LOG_LEVEL
~~~

`envFrom` imports every key at once; keys that are not valid environment variable names are skipped, with an Event on the Pod. `--from-file=NAME` creates a key named after the file, which is how whole config files are stored, while `--from-env-file` creates one key per line. Environment variables are fixed when the container starts, so changed values need new Pods. Secret values are only base64-encoded in the API, so anyone allowed to read the Secret can decode them. Delete `env-demo` and `db-credentials` when finished; the ConfigMap is harmless to keep.
</details>

### Task 2.11 — Start slowly and stop gracefully

**Starting state:** `storefront.yaml` contains the probes from Task 2.4 and three Ready replicas in namespace `learn-k8s`.

**Do:** Add a startup probe on `/` port 80 that allows up to 60 seconds for the container to start (check every 2 seconds). Add `terminationGracePeriodSeconds: 30` to the Pod template and a `preStop` hook that waits 5 seconds. Apply, then delete one `storefront` Pod and measure how long the deletion takes. Read the Events. Then compare with a container whose PID 1 ignores the termination signal.

**Check:** The live Pod shows the startup probe and the grace period, deleting a `storefront` Pod takes about five or six seconds, and the signal-ignoring container takes about 30 seconds to delete. Explain that endpoint removal and the `preStop` hook happen during termination, the kubelet sends `SIGTERM` after the hook, and it sends `SIGKILL` if the process is still running when the grace period ends.

<details><summary>Fields and commands</summary>

Add under container `web`:

~~~yaml
        startupProbe:
          httpGet: {path: /, port: 80}
          periodSeconds: 2
          failureThreshold: 30
        lifecycle:
          preStop:
            exec: {command: ["sh", "-c", "sleep 5"]}
~~~

Add under the Pod template's `spec`, at the same level as `containers`:

~~~yaml
      terminationGracePeriodSeconds: 30
~~~

~~~bash
kubectl apply -f storefront.yaml
kubectl rollout status deployment/storefront -n learn-k8s --timeout=180s
kubectl get pods -n learn-k8s -l app=storefront -o jsonpath='{.items[0].spec.terminationGracePeriodSeconds}{"\n"}'
POD=$(kubectl get pods -n learn-k8s -l app=storefront -o jsonpath='{.items[0].metadata.name}')
time kubectl delete pod "$POD" -n learn-k8s
kubectl get events -n learn-k8s --sort-by=.lastTimestamp | tail -15
kubectl run stopper -n learn-k8s --image=busybox:1.36 --restart=Never --command -- sh -c 'trap "" TERM; sleep 36000'
kubectl wait -n learn-k8s --for=condition=Ready pod/stopper --timeout=120s
time kubectl delete pod stopper -n learn-k8s
~~~

The startup probe holds off liveness and readiness checks until the app has started once, which protects slow applications from restart loops. The `preStop` pause gives Services and load balancers time to stop sending requests before the process receives `SIGTERM`; endpoint updates and the hook run concurrently. In the comparison Pod, the shell is PID 1 and ignores `SIGTERM`, so Kubernetes waits for the 30-second grace period before sending `SIGKILL`. Real applications should handle `SIGTERM` and finish in-flight requests. Avoid `--force --grace-period=0` except as a last resort.
</details>

### Task 2.12 — Keep release history readable and roll back to a chosen revision

**Starting state:** `storefront.yaml` uses `nginx:1.27-alpine` and three replicas are Ready in namespace `learn-k8s`.

**Do:** Label the current revision with the change cause `baseline: nginx 1.27-alpine`. Make two more releases from the file, recording a change cause after each: first `nginx:1.27`, then `nginx:1.26-alpine`. Read the rollout history, inspect one old revision's details, and roll back to the baseline revision by number. Make `storefront.yaml` match the live Deployment again and confirm there is no difference.

**Check:** `kubectl rollout history` shows readable change causes, the live image is `nginx:1.27-alpine` again, and `kubectl diff -f storefront.yaml` prints nothing.

<details><summary>Example</summary>

~~~bash
kubectl annotate deployment storefront -n learn-k8s kubernetes.io/change-cause="baseline: nginx 1.27-alpine" --overwrite
# Set image nginx:1.27 in storefront.yaml, then:
kubectl apply -f storefront.yaml
kubectl rollout status deployment/storefront -n learn-k8s --timeout=120s
kubectl annotate deployment storefront -n learn-k8s kubernetes.io/change-cause="try Debian-based nginx 1.27" --overwrite
# Set image nginx:1.26-alpine in storefront.yaml, then:
kubectl apply -f storefront.yaml
kubectl rollout status deployment/storefront -n learn-k8s --timeout=120s
kubectl annotate deployment storefront -n learn-k8s kubernetes.io/change-cause="try nginx 1.26-alpine" --overwrite
kubectl rollout history deployment/storefront -n learn-k8s
# Pick a revision number from the table, then inspect it and roll back to the baseline:
kubectl rollout history deployment/storefront -n learn-k8s --revision=REVISION_NUMBER
kubectl rollout undo deployment/storefront -n learn-k8s --to-revision=BASELINE_REVISION
kubectl rollout status deployment/storefront -n learn-k8s --timeout=120s
kubectl get deployment storefront -n learn-k8s -o jsonpath='{.spec.template.spec.containers[0].image}'; echo
# Set image nginx:1.27-alpine in storefront.yaml again, then:
kubectl diff -f storefront.yaml
kubectl get replicaset -n learn-k8s -l app=storefront
~~~

Revision numbers include earlier restarts and edits from previous tasks, so read them from the table rather than assuming they start at 1. Undoing to an old revision reuses that revision's ReplicaSet and renumbers it as the newest. History depends on retained ReplicaSets, controlled by `spec.revisionHistoryLimit` (default 10). In a Git-based workflow, put `kubernetes.io/change-cause` in the manifest's `metadata.annotations` so the file and the history stay together.
</details>

### Task 2.13 — Add a logging sidecar and read multi-container Pods

**Starting state:** Namespace `learn-k8s` exists. This task creates one Pod and does not change `storefront.yaml`.

**Do:** Save Pod `log-demo` with two `busybox:1.36` containers that share an `emptyDir` mounted at `/var/log/app`. Container `app` appends the output of `date` to `/var/log/app/app.log` every two seconds and writes nothing to standard output. Container `log-tail` follows that file with `tail -F` so its standard output carries the log lines. Read logs with no container selected, then for each container, then for all containers with prefixes. Check READY and the Pod's container list.

**Check:** The Pod shows `2/2` Ready, the default `kubectl logs` shows nothing from `app`, and the `log-tail` logs show timestamps.

<details><summary>Example</summary>

~~~yaml
apiVersion: v1
kind: Pod
metadata: {name: log-demo, namespace: learn-k8s}
spec:
  containers:
  - name: app
    image: busybox:1.36
    command: ["sh", "-c", "while true; do date >> /var/log/app/app.log; sleep 2; done"]
    volumeMounts: [{name: logs, mountPath: /var/log/app}]
  - name: log-tail
    image: busybox:1.36
    command: ["sh", "-c", "touch /var/log/app/app.log; tail -F /var/log/app/app.log"]
    volumeMounts: [{name: logs, mountPath: /var/log/app}]
  volumes:
  - name: logs
    emptyDir: {}
~~~

~~~bash
kubectl apply -f log-demo.yaml
kubectl wait -n learn-k8s --for=condition=Ready pod/log-demo --timeout=120s
kubectl get pod log-demo -n learn-k8s
kubectl logs log-demo -n learn-k8s
kubectl logs log-demo -n learn-k8s -c log-tail --tail=5
kubectl logs log-demo -n learn-k8s --all-containers=true --prefix=true --tail=5
kubectl exec -n learn-k8s log-demo -c app -- tail -n 3 /var/log/app/app.log
kubectl delete pod log-demo -n learn-k8s
~~~

When a Pod has several containers, `kubectl logs` picks the default one and prints a notice naming it; use `-c` for a specific container. Containers in a Pod share volumes and the network, which is what makes a sidecar useful for log shipping, proxies, and file adapters. Modern Kubernetes versions also offer native sidecars, which are init containers with `restartPolicy: Always`, that start before and outlive the main container's start-up. Prefer writing application logs to standard output when you can.
</details>

### Task 2.14 — Control Job retries, cleanup, and CronJob schedules

**Starting state:** The Job and CronJob from Task 2.7 exist in namespace `learn-k8s`. These objects are separate from `storefront.yaml`. Setting a CronJob time zone requires Kubernetes 1.27 or newer.

**Do:** Create Job `report-ttl` that prints `report generated`, retries at most once, stops if it runs longer than 120 seconds, and deletes itself 60 seconds after finishing. Watch it complete and disappear. Then suspend CronJob `inventory-hourly`, set its schedule time zone, and limit its retained history to one successful and one failed Job. Check that the CronJob reports it is suspended. Delete the CronJob when finished.

**Check:** `report-ttl` completes and later returns `NotFound`; the CronJob shows `SUSPEND` as `True` with the time zone and history limits in its live spec.

<details><summary>Example</summary>

Save as `report-ttl.yaml`:

~~~yaml
apiVersion: batch/v1
kind: Job
metadata: {name: report-ttl, namespace: learn-k8s}
spec:
  ttlSecondsAfterFinished: 60
  backoffLimit: 1
  activeDeadlineSeconds: 120
  template:
    spec:
      restartPolicy: Never
      containers:
      - name: report
        image: busybox:1.36
        command: ["sh", "-c", "echo report generated"]
~~~

~~~bash
kubectl apply -f report-ttl.yaml
kubectl wait -n learn-k8s --for=condition=Complete job/report-ttl --timeout=120s
kubectl logs -n learn-k8s job/report-ttl
sleep 75
kubectl get job report-ttl -n learn-k8s
kubectl patch cronjob inventory-hourly -n learn-k8s -p '{"spec":{"suspend":true,"timeZone":"America/New_York","successfulJobsHistoryLimit":1,"failedJobsHistoryLimit":1}}'
kubectl get cronjob inventory-hourly -n learn-k8s
kubectl get cronjob inventory-hourly -n learn-k8s -o jsonpath='{.spec.timeZone} {.spec.successfulJobsHistoryLimit} {.spec.failedJobsHistoryLimit}{"\n"}'
kubectl delete cronjob inventory-hourly -n learn-k8s
~~~

The final `kubectl get job` should report NotFound once the TTL controller removes the finished Job. Finished Jobs and their Pods otherwise stay until deleted, which fills a namespace. `backoffLimit` caps retries and `activeDeadlineSeconds` caps total runtime. Suspending a CronJob stops new scheduled runs without deleting it, which is the usual way to pause a recurring task during an incident. Without `timeZone`, the schedule uses the controller's time zone, which surprises people.
</details>

\newpage

## Level 3 — Diagnose incidents on the same app

Start with the healthy `storefront` from Level 2. Each lab seeds one failure; repair it before the next. Keep `storefront.yaml` and `content.yaml` as the good desired state. Run each setup, then diagnose the symptom before opening the answer. Event text can vary by cluster.

**Triage routine for every lab:** (1) `kubectl get pods -n learn-k8s` for status and restart counts. (2) `kubectl describe pod POD -n learn-k8s` and `kubectl get events -n learn-k8s --sort-by=.lastTimestamp` for scheduling, image, and probe messages. (3) `kubectl logs POD -n learn-k8s`, adding `--previous` for a container that already restarted. (4) Compare the live object (`kubectl get ... -o yaml`) with your saved file. (5) Fix the file, apply it, and verify from `client`. When no Pod exists to describe, read the Events of the owning ReplicaSet, Job, or StatefulSet instead.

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

**Setup:** In namespace `learn-k8s`, change only `readinessProbe.httpGet.path` in `storefront.yaml` to `/missing` and apply the file.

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

**Setup:** In namespace `learn-k8s`, create `runtime` and a small Deployment so the broken reference can be updated through its Pod template:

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

**Setup:** In namespace `learn-k8s`, save and apply the broken Deployment as `worker.yaml`:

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

**Setup:** In namespace `learn-k8s`, save and apply the Pod as `capacity-check.yaml`:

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

### Lab 3.9 — The image registry cannot be reached

**Setup:** In namespace `learn-k8s`, save and apply the Pod as `pull-check.yaml`:

~~~yaml
apiVersion: v1
kind: Pod
metadata: {name: pull-check, namespace: learn-k8s}
spec:
  containers:
  - name: box
    image: registry.invalid/team/box:1.0
    command: ["sleep", "36000"]
~~~

Run `kubectl apply -f pull-check.yaml` to create the failing Pod.

**Symptom:** The Pod never starts and shows `ErrImagePull` or `ImagePullBackOff`. Unlike Lab 3.7, the tag is not the problem. Read the Event text, classify the failure as a missing tag, an unreachable registry, or a rejected login, and repair it.

<details><summary>Diagnosis and repair</summary>

~~~bash
kubectl get pod pull-check -n learn-k8s
kubectl describe pod pull-check -n learn-k8s
# Set image to busybox:1.36 in pull-check.yaml, then:
kubectl apply -f pull-check.yaml
kubectl wait -n learn-k8s --for=condition=Ready pod/pull-check --timeout=120s
kubectl delete pod pull-check -n learn-k8s
~~~

The Events mention a host that cannot be resolved. Compare the three common pull failures: `not found` or `manifest unknown` means the repository exists but the tag does not (Lab 3.7); `no such host`, a timeout, or a TLS error means the registry name or network path is wrong; `unauthorized` or `pull access denied` means the registry needs credentials. For a private registry, create a secret with `kubectl create secret docker-registry regcred --docker-server=SERVER --docker-username=USER --docker-password=PASSWORD -n learn-k8s` and reference it from the Pod template:

~~~yaml
spec:
  imagePullSecrets:
  - name: regcred
~~~

The Secret must be in the same namespace as the Pod. The container image is one of the few Pod fields that can be updated in place, which is why applying the corrected file works here.
</details>

### Lab 3.10 — The container is killed for using too much memory

**Setup:** In namespace `learn-k8s`, save and apply the Deployment as `memory-check.yaml`:

~~~yaml
apiVersion: apps/v1
kind: Deployment
metadata: {name: memory-check, namespace: learn-k8s}
spec:
  replicas: 1
  selector: {matchLabels: {app: memory-check}}
  template:
    metadata: {labels: {app: memory-check}}
    spec:
      containers:
      - name: worker
        image: busybox:1.36
        command: ["sh", "-c", "echo starting; x=`head -c 40000000 /dev/zero | tr '\\0' a`; echo loaded; sleep 36000"]
        resources:
          requests: {cpu: 10m, memory: 16Mi}
          limits: {memory: 32Mi}
~~~

Run `kubectl apply -f memory-check.yaml` to create the failing worker.

**Symptom:** The Pod restarts and eventually shows `CrashLoopBackOff`, but its logs never reach `loaded`. Find the exact reason and exit code, then choose a repair.

<details><summary>Diagnosis and repair</summary>

~~~bash
kubectl get pods -n learn-k8s -l app=memory-check
kubectl describe pod -n learn-k8s -l app=memory-check
kubectl get pod -n learn-k8s -l app=memory-check -o jsonpath='{.items[0].status.containerStatuses[0].lastState.terminated.reason}'; echo
kubectl logs -n learn-k8s -l app=memory-check --previous
# Raise the memory request to 64Mi and the limit to 256Mi in memory-check.yaml, then:
kubectl apply -f memory-check.yaml
kubectl rollout status deployment/memory-check -n learn-k8s --timeout=120s
kubectl logs -n learn-k8s -l app=memory-check
~~~

The last terminated state shows `OOMKilled` with exit code 137, which is 128 plus signal 9. The kernel kills a container that exceeds its memory limit, and the logs stop at the last line printed before that. CPU limits only throttle, they do not kill. Distinguish this from a Pod evicted by node memory pressure, whose status says `Evicted`. Size limits from measured usage (`kubectl top pod` when Metrics Server is available) instead of guessing; if memory grows without bound after the raise, the application has a leak and a bigger limit only delays the restart.
</details>

### Lab 3.11 — Liveness checks keep restarting a healthy app

**Setup:** In namespace `learn-k8s`, save and apply the Deployment as `probe-check.yaml`:

~~~yaml
apiVersion: apps/v1
kind: Deployment
metadata: {name: probe-check, namespace: learn-k8s}
spec:
  replicas: 1
  selector: {matchLabels: {app: probe-check}}
  template:
    metadata: {labels: {app: probe-check}}
    spec:
      containers:
      - name: web
        image: nginx:1.27
        ports: [{containerPort: 80}]
        livenessProbe:
          httpGet: {path: /healthz, port: 80}
          initialDelaySeconds: 2
          periodSeconds: 5
          failureThreshold: 2
~~~

Run `kubectl apply -f probe-check.yaml` to create the failing Deployment.

**Symptom:** nginx starts normally, yet the restart count keeps rising about every fifteen seconds. Find what the kubelet is checking and repair the probe.

<details><summary>Diagnosis and repair</summary>

~~~bash
kubectl get pods -n learn-k8s -l app=probe-check
kubectl describe pod -n learn-k8s -l app=probe-check
kubectl logs -n learn-k8s -l app=probe-check --previous --tail=10
# Change the liveness path to / in probe-check.yaml, then:
kubectl apply -f probe-check.yaml
kubectl rollout status deployment/probe-check -n learn-k8s --timeout=120s
kubectl get pods -n learn-k8s -l app=probe-check
~~~

The Events report that the liveness probe failed with status 404 and that the container will be restarted. The previous logs show nginx answering `/healthz` with 404 to the kubelet's probe user agent, so the app is healthy but the check is wrong. Liveness restarts a container, readiness only removes it from Services (Lab 3.3), and a startup probe protects slow starts. Point probes at an endpoint that exists and reflects real health, and avoid thresholds so tight that a brief slowdown triggers restarts.
</details>

### Lab 3.12 — A Pod is Pending because of its node selector

**Setup:** In namespace `learn-k8s`, save and apply the Pod as `selector-check.yaml`:

~~~yaml
apiVersion: v1
kind: Pod
metadata: {name: selector-check, namespace: learn-k8s}
spec:
  nodeSelector: {disktype: ssd}
  containers:
  - name: box
    image: busybox:1.36
    command: ["sleep", "36000"]
~~~

Run `kubectl apply -f selector-check.yaml` to create the Pending Pod.

**Symptom:** The Pod stays Pending although the cluster has free capacity. Compare what the Pod asks for with what the nodes offer, then repair it without damaging the node.

<details><summary>Diagnosis and repair</summary>

~~~bash
kubectl get pod selector-check -n learn-k8s
kubectl describe pod selector-check -n learn-k8s
kubectl get nodes --show-labels
# Remove nodeSelector from selector-check.yaml, then recreate the Pod:
kubectl delete pod selector-check -n learn-k8s
kubectl apply -f selector-check.yaml
kubectl wait -n learn-k8s --for=condition=Ready pod/selector-check --timeout=120s
~~~

The scheduling Event says no node matched the Pod's node selector or affinity. This differs from Lab 3.6, where the message reports insufficient CPU or memory, and from a taint problem, where it names an untolerated taint (Task 4.12). Labels must match exactly. If a node truly has the required property, label the node instead (`kubectl label node NODE_NAME disktype=ssd`), but do not label nodes just to make a Pod schedule. Scheduling fields on a Pending Pod cannot be loosened in place, so recreate it from the corrected file.
</details>

### Lab 3.13 — A Job keeps failing

**Setup:** In namespace `learn-k8s`, save and apply the Job as `report-job.yaml`:

~~~yaml
apiVersion: batch/v1
kind: Job
metadata: {name: nightly-report, namespace: learn-k8s}
spec:
  backoffLimit: 2
  template:
    spec:
      restartPolicy: Never
      containers:
      - name: report
        image: busybox:1.36
        command: ["sh", "-c", "set -e; echo building report; cat /data/input.csv; echo done"]
~~~

Run `kubectl apply -f report-job.yaml` to create the failing Job.

**Symptom:** The Job never completes and its Pods show `Error`. Find why the Pods fail and why the Job stops creating new ones. For this lab, repair the command so it creates its own input file first.

<details><summary>Diagnosis and repair</summary>

~~~bash
kubectl get job,pods -n learn-k8s -l job-name=nightly-report
kubectl describe job nightly-report -n learn-k8s
kubectl logs -n learn-k8s -l job-name=nightly-report --prefix --tail=5
# Replace the command in report-job.yaml with:
#   ["sh", "-c", "set -e; echo building report; mkdir -p /data; echo id,total > /data/input.csv; cat /data/input.csv; echo done"]
kubectl delete job nightly-report -n learn-k8s
kubectl apply -f report-job.yaml
kubectl wait -n learn-k8s --for=condition=Complete job/nightly-report --timeout=120s
kubectl logs -n learn-k8s job/nightly-report
~~~

The logs show `cat` failing because the input file does not exist. After `backoffLimit` retries, the Job is marked Failed with a `BackoffLimitExceeded` reason and creates no more Pods. A Job's Pod template cannot be edited after creation, so delete the Job and recreate it from the corrected file. With `restartPolicy: OnFailure` the same Pod would restart its container instead of creating new Pods, which changes what `kubectl get pods` shows. In a real incident, the right fix is usually to supply the missing input (a mounted ConfigMap, volume, or upstream step), not to fabricate it.
</details>

### Lab 3.14 — A ResourceQuota blocks new Pods

**Setup:** Use a separate namespace so the main app is unaffected:

~~~bash
kubectl create namespace team-quota
kubectl create quota pod-limit -n team-quota --hard=pods=2
kubectl create deployment quota-app -n team-quota --image=nginx:1.27 --replicas=3
~~~

**Symptom:** The Deployment stays at two of three replicas, and there is no Pending Pod to describe. Find where the error is reported and fix the capacity problem as the quota owner would.

<details><summary>Diagnosis and repair</summary>

~~~bash
kubectl get deployment,replicaset,pods -n team-quota
kubectl describe replicaset -n team-quota
kubectl describe quota pod-limit -n team-quota
kubectl get events -n team-quota --sort-by=.lastTimestamp
kubectl patch resourcequota pod-limit -n team-quota -p '{"spec":{"hard":{"pods":"5"}}}'
kubectl rollout status deployment/quota-app -n team-quota --timeout=180s
kubectl delete namespace team-quota
~~~

The ReplicaSet Events show a `FailedCreate` message that the quota was exceeded, with the used and limited counts. When admission rejects a Pod, no Pod object exists, so look at the controller that tried to create it. Raising a quota is a policy decision; reducing `replicas` is the alternative. A quota on CPU or memory also rejects Pods that omit requests unless a LimitRange supplies defaults (Task 4.11). The controller retries with a delay, so allow some seconds after the change.
</details>

### Lab 3.15 — A delete never finishes

**Setup:** Create a ConfigMap that carries a finalizer nobody will clear, then delete it:

~~~bash
kubectl create configmap stuck-config -n learn-k8s --from-literal=a=b
kubectl patch configmap stuck-config -n learn-k8s --type=merge -p '{"metadata":{"finalizers":["practice.example/hold"]}}'
kubectl delete configmap stuck-config -n learn-k8s --wait=false
~~~

**Symptom:** `kubectl get configmap stuck-config -n learn-k8s` still returns the object after the delete. Find why, decide what would normally clear it, and then remove it safely.

<details><summary>Diagnosis and repair</summary>

~~~bash
kubectl get configmap stuck-config -n learn-k8s -o yaml
kubectl get configmap stuck-config -n learn-k8s -o jsonpath='{.metadata.deletionTimestamp} {.metadata.finalizers}{"\n"}'
kubectl patch configmap stuck-config -n learn-k8s --type=merge -p '{"metadata":{"finalizers":null}}'
kubectl get configmap stuck-config -n learn-k8s
~~~

The object has a `deletionTimestamp` and a non-empty `finalizers` list. A finalizer means a controller must finish cleanup before the API server removes the object; here no controller owns this practice finalizer. In a real cluster, first find which controller owns the finalizer and why it is not running or is failing, because removing a finalizer skips its cleanup and can leave external resources behind. The same pattern keeps namespaces, PersistentVolumeClaims in use (`kubernetes.io/pvc-protection`), and custom resources in `Terminating`. `--force --grace-period=0` does not remove finalizers.
</details>

### Lab 3.16 — Debug a container that has no shell

**Setup:** Start a Pod from a minimal image. This lab needs Kubernetes 1.25 or newer for ephemeral containers.

~~~bash
kubectl run nosh -n learn-k8s --image=registry.k8s.io/pause:3.9 --restart=Never
kubectl wait -n learn-k8s --for=condition=Ready pod/nosh --timeout=120s
kubectl exec -it -n learn-k8s nosh -- sh
~~~

**Symptom:** The Pod is Running, but the `exec` fails because the image contains no shell. From inside the Pod's network context, resolve `storefront` and request its page without changing the Pod's image or restarting it.

<details><summary>Diagnosis and repair</summary>

~~~bash
kubectl debug -it -n learn-k8s nosh --image=busybox:1.36 --target=nosh -- sh
# Inside the debug shell:
#   nslookup storefront
#   wget -qO- http://storefront/
#   hostname -i
#   ps
#   exit
kubectl get pod nosh -n learn-k8s -o jsonpath='{.spec.ephemeralContainers[*].name}{"\n"}'
kubectl delete pod nosh -n learn-k8s
~~~

An ephemeral container is added to a running Pod and shares its network namespace, so it sees the same IP and DNS. With `--target`, a runtime that supports it also shares the target's process namespace, so `ps` can show the app's processes. Ephemeral containers cannot be removed or restarted; deleting the Pod ends them. To experiment with a changed copy instead, `kubectl debug POD --copy-to=NEW_NAME` creates a separate Pod, and `kubectl debug node/NODE_NAME` opens a debugging Pod on a node. Prefer these over baking shells into production images.
</details>

After the labs, remove the leftovers so Level 4 starts clean:

~~~bash
kubectl delete deployment config-check worker memory-check probe-check -n learn-k8s --ignore-not-found
kubectl delete pod capacity-check pull-check selector-check nosh -n learn-k8s --ignore-not-found
kubectl delete job nightly-report -n learn-k8s --ignore-not-found
kubectl delete configmap runtime stuck-config -n learn-k8s --ignore-not-found
kubectl delete namespace team-quota --ignore-not-found
~~~

\newpage

## Level 4 — Handle routine operational requests

Continue with the repaired `storefront` in `learn-k8s`. These tasks ask for outcomes, so decide which objects and commands you need before opening the answer.

### Task 4.1 — Ship a content change without losing service

**Request:** In namespace `learn-k8s`, publish `Storefront v3` from `content.yaml`. Keep three ready replicas during the normal rollout and show that the client receives v3. Check your proposed change before applying it, then compare live configuration with both saved files afterward.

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
kubectl diff -f content.yaml
kubectl diff -f storefront.yaml
~~~

`kubectl diff` exits nonzero when changes exist: before the apply it previews the pending change, and after the rollout both file checks should print nothing, which confirms the live objects match your files. The ConfigMap mount updates eventually, but a controlled restart makes the v3 transition easy to observe. Verify ready endpoint addresses rather than only the number of EndpointSlice objects.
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
            args: ["get", "pods", "-n", "learn-k8s"]
~~~

~~~bash
kubectl apply -f reporter.yaml
kubectl create job pod-report-now -n learn-k8s --from=cronjob/pod-reporter
kubectl wait -n learn-k8s --for=condition=Complete job/pod-report-now --timeout=120s
kubectl logs -n learn-k8s job/pod-report-now
~~~

The ServiceAccount supplies the in-cluster identity. A Role and RoleBinding scope its permissions to this namespace. If the Job fails, check its Pod Events and logs before broadening permissions. The official kubectl image has `kubectl` as its entrypoint and contains no shell, so the manifest passes only arguments with `args`. Keep the image within one minor version of your cluster's API server (`kubectl version` shows both); if the Pod reports that it cannot execute the command, inspect the image's entrypoint before changing permissions.
</details>

### Task 4.3 — Allow only the intended client (optional cluster feature)

**Prerequisite:** A CNI that enforces NetworkPolicy. Some local clusters ignore NetworkPolicy: older kind releases do, while newer kindnet versions can enforce it, so test enforcement instead of assuming. For a new minikube cluster, `minikube start --cni=calico` is one way to enable enforcement. If your cluster cannot enforce policies, skip this task and continue with Task 4.4. **Request:** Save the example policy as `storefront-policy.yaml`. Only Pods in `learn-k8s` with `access=storefront` may connect to `storefront` on TCP 80. Demonstrate one allowed and one denied request.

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

**Setup:** In namespace `learn-k8s`, someone "tidied" the Service and changed its port from 80 to 8080 while leaving `targetPort` at 80. A JSON patch replaces the existing port; a strategic merge patch would add a second port entry instead.

~~~bash
kubectl patch service storefront -n learn-k8s --type=json -p '[{"op":"replace","path":"/spec/ports/0/port","value":8080}]'
~~~

**Request:** A teammate says `client` can no longer reach `storefront` at `http://storefront/`. Work from the symptom without assuming the cause: inspect namespace, Deployment, Pods, Service, and EndpointSlices; identify the failing link and decide whether to restore the Service's contract or change every client. Restore service. If you completed Task 4.3, also inspect its policy and keep the access restriction.

**Check:** `client` receives v3 from `http://storefront/`, your saved manifest and the live Service agree, and the Service has exactly one port. If Task 4.3 is active, `outsider` remains blocked.

<details><summary>Diagnosis and repair</summary>

~~~bash
kubectl get deployment,service -n learn-k8s
kubectl get pods -n learn-k8s -l app=storefront --show-labels
kubectl get service storefront -n learn-k8s -o yaml
kubectl get endpointslice -n learn-k8s -l kubernetes.io/service-name=storefront -o yaml
kubectl exec -n learn-k8s client -- wget -qO- -T3 http://storefront/
kubectl exec -n learn-k8s client -- wget -qO- -T3 http://storefront:8080/
kubectl patch service storefront -n learn-k8s --type=json -p '[{"op":"replace","path":"/spec/ports/0/port","value":80}]'
kubectl exec -n learn-k8s client -- wget -qO- -T3 http://storefront/
kubectl diff -f storefront.yaml
~~~

The Deployment, Pods, labels, and endpoints are healthy and the Service answers on 8080, which points at the Service's port definition rather than its selector (Lab 3.1) or `targetPort` (Lab 3.2). Other workloads depend on port 80, so restore it instead of updating every caller. `kubectl diff` should print nothing once the live Service and the saved file agree. If a NetworkPolicy is active, verify it separately after restoring the Service.
</details>

### Task 4.5 — Detect and repair manifest drift


**Starting state:** In namespace `learn-k8s`, the repaired `storefront` Deployment has three replicas, and `storefront.yaml` still declares three. This task works on a default kind cluster.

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

**Prerequisite:** An Ingress controller and a working IngressClass. On minikube, run `minikube addons enable ingress` and wait for the ingress controller Pod in `ingress-nginx` to become Ready. Confirm an IngressClass appears with `kubectl get ingressclass`. On another cluster, use its installed controller and class. Remove the practice NetworkPolicy from Task 4.3 before testing Ingress; it would otherwise block controller traffic. **Request:** In namespace `learn-k8s`, route requests for host `storefront.local` and path `/` to Service `storefront` on port 80. Send a request with the matching Host header to the controller and inspect its response. Keep the Ingress manifest with the app files.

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

**Prerequisite:** Metrics Server and a working `kubectl top pods -n learn-k8s` command. On minikube, run `minikube addons enable metrics-server`, wait for its Deployment to become available, and retry `kubectl top pods -n learn-k8s` until it reports values. On another cluster, use its installed Metrics Server. **Request:** In namespace `learn-k8s`, let `storefront` scale between two and five replicas at 60% average CPU utilization. Inspect the HPA's current metric and desired replica count. Explain what the 50m CPU request from Task 2.1 contributes to this calculation and why a quiet nginx app may remain at two replicas.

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

**Prerequisite:** A default StorageClass that provisions volumes; confirm with `kubectl get storageclass` before starting. On minikube, run `minikube addons enable default-storageclass` and `minikube addons enable storage-provisioner` if no default class exists. If the claim stays Pending, use `kubectl describe pvc notes-data -n learn-k8s` to find the cause. **Request:** In namespace `learn-k8s`, save the example claim and Pod as `notes.yaml`. Create PVC `notes-data` for 1Gi with `ReadWriteOnce`, mount it at `/data` in a BusyBox Pod, write a note, replace the Pod, and read the note from the replacement.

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

Copy the Pod part of `notes.yaml`, change its name to `notes-reader`, apply, wait for Ready, then run `kubectl exec -n learn-k8s notes-reader -- cat /data/note.txt`. A PVC survives Pod deletion. An `emptyDir` would lose the file when the Pod is deleted. Many local StorageClasses use `WaitForFirstConsumer`, so the claim legitimately shows Pending until a Pod that uses it is scheduled; Pending after the Pod is scheduled is the real problem.
</details>

### Task 4.9 — Package and release with Helm (optional: needs the `helm` CLI)

**Prerequisite:** Helm 3 or newer; check with `helm version`. **Request:** Create a starter chart named `webapp` and render and lint it before installing. Install it as release `demo` in `learn-k8s` with image tag `1.27` and two replicas, then upgrade it to three replicas using a values file. Next, attempt an upgrade with an image tag that does not exist, using a timeout so the failure is reported. Read the release history, roll back to the last good revision, and verify the running image. Uninstall the release when finished.

**Check:** `helm history` shows a failed revision followed by a rollback revision, the Pods run `nginx:1.27`, and `helm get values demo -n learn-k8s` shows your overrides.

<details><summary>One approach</summary>

Save as `values-prod.yaml`:

~~~yaml
replicaCount: 3
image:
  tag: "1.27"
~~~

~~~bash
helm create webapp
helm lint ./webapp
helm template demo ./webapp -n learn-k8s --set-string image.tag=1.27 --set replicaCount=2 | head -40
helm install demo ./webapp -n learn-k8s --set-string image.tag=1.27 --set replicaCount=2 --wait --timeout 120s
helm list -n learn-k8s
kubectl get deployment,service,pods -n learn-k8s -l app.kubernetes.io/instance=demo
helm upgrade demo ./webapp -n learn-k8s -f values-prod.yaml --wait --timeout 120s
helm upgrade demo ./webapp -n learn-k8s -f values-prod.yaml --set-string image.tag=does-not-exist --wait --timeout 60s
helm status demo -n learn-k8s
helm history demo -n learn-k8s
helm rollback demo 2 -n learn-k8s --wait --timeout 120s
helm history demo -n learn-k8s
helm get values demo -n learn-k8s
kubectl get pods -n learn-k8s -l app.kubernetes.io/instance=demo -o jsonpath='{.items[*].spec.containers[0].image}'; echo
helm uninstall demo -n learn-k8s
~~~

A chart is a template plus defaults; a release is one installation of it, tracked as numbered revisions stored as Secrets in the release namespace. The failed upgrade should time out and be recorded as revision 3, while old Pods keep serving under the default rolling update. Rolling back to revision 2 creates revision 4 rather than rewinding history. `helm template` and `helm lint` catch rendering mistakes before the cluster does. In pipelines, `helm upgrade --install` creates or upgrades in one command, and `--atomic` rolls back automatically when the upgrade fails. Release names and chart names decide the generated object names, so select objects by the `app.kubernetes.io/instance` label rather than guessing.
</details>

### Task 4.10 — Manage environment differences with Kustomize

**Prerequisite:** `kubectl` with built-in Kustomize (`kubectl kustomize --help`). **Request:** Keep one base for an app called `shop-web` (a Deployment, a Service, and a generated ConfigMap with `MODE=base` that the Deployment loads with `envFrom`) and two overlays: `dev` deploys to namespace `shop-dev` with `MODE=development`; `prod` deploys to `shop-prod` with three replicas, the `nginx:1.27-alpine` image, and `MODE=production`. Preview both overlays, apply both, and prove the differences. Then change the prod `MODE` value and show that the change rolls out the Pods without a manual restart.

**Check:** `shop-prod` runs three replicas of the alpine image with `MODE=production`, `shop-dev` runs one replica with `MODE=development`, and changing the prod value creates a new hashed ConfigMap and a new rollout.

<details><summary>One approach</summary>

~~~bash
kubectl create namespace shop-dev
kubectl create namespace shop-prod
mkdir -p shop/base shop/dev shop/prod
~~~

`shop/base/deployment.yaml`:

~~~yaml
apiVersion: apps/v1
kind: Deployment
metadata: {name: shop-web}
spec:
  replicas: 1
  selector: {matchLabels: {app: shop-web}}
  template:
    metadata: {labels: {app: shop-web}}
    spec:
      containers:
      - name: web
        image: nginx:1.27
        ports: [{containerPort: 80}]
        envFrom:
        - configMapRef: {name: shop-config}
        resources:
          requests: {cpu: 25m, memory: 32Mi}
~~~

`shop/base/service.yaml`:

~~~yaml
apiVersion: v1
kind: Service
metadata: {name: shop-web}
spec:
  selector: {app: shop-web}
  ports: [{port: 80, targetPort: 80}]
~~~

`shop/base/kustomization.yaml`:

~~~yaml
resources:
- deployment.yaml
- service.yaml
configMapGenerator:
- name: shop-config
  literals: [MODE=base]
~~~

`shop/dev/kustomization.yaml`:

~~~yaml
resources:
- ../base
namespace: shop-dev
labels:
- pairs: {env: dev}
configMapGenerator:
- name: shop-config
  behavior: merge
  literals: [MODE=development]
~~~

`shop/prod/kustomization.yaml`:

~~~yaml
resources:
- ../base
namespace: shop-prod
labels:
- pairs: {env: prod}
replicas:
- name: shop-web
  count: 3
images:
- name: nginx
  newTag: 1.27-alpine
configMapGenerator:
- name: shop-config
  behavior: merge
  literals: [MODE=production]
~~~

~~~bash
kubectl kustomize shop/dev
kubectl kustomize shop/prod
kubectl apply -k shop/dev
kubectl apply -k shop/prod
kubectl rollout status deployment/shop-web -n shop-dev --timeout=120s
kubectl rollout status deployment/shop-web -n shop-prod --timeout=120s
kubectl get deployment shop-web -n shop-prod -o jsonpath='{.spec.replicas} {.spec.template.spec.containers[0].image}'; echo
kubectl exec -n shop-prod deployment/shop-web -- printenv MODE
kubectl exec -n shop-dev deployment/shop-web -- printenv MODE
# Change MODE=production to MODE=production-v2 in shop/prod/kustomization.yaml, then:
kubectl diff -k shop/prod
kubectl apply -k shop/prod
kubectl rollout status deployment/shop-web -n shop-prod --timeout=120s
kubectl get configmap -n shop-prod
kubectl exec -n shop-prod deployment/shop-web -- printenv MODE
kubectl delete -k shop/dev
kubectl delete -k shop/prod
kubectl delete namespace shop-dev shop-prod
~~~

Kustomize renders manifests from a base plus overlays without templates; `kubectl kustomize` previews the result and `-k` applies it. A generated ConfigMap gets a content hash in its name and the Deployment reference is rewritten to match, so a changed value changes the Pod template and triggers a normal rolling update. The old generated ConfigMaps are not deleted automatically. `kubectl diff -k` exits nonzero when it finds changes.
</details>

### Task 4.11 — Set guardrails for a team namespace

**Request:** Create namespace `team-guardrails`. Allow at most four Pods and a combined 1 CPU and 1Gi of memory in requests (and 2 CPU and 2Gi in limits). Give any container that omits resources a default request of `50m` CPU and `64Mi` memory and a default limit of `200m` CPU and `128Mi` memory, and refuse any single container with a CPU limit above `500m` or memory limit above `512Mi`. Show that a Pod without resources receives the defaults, that an oversized Pod is rejected, and that the fifth Pod is rejected. Clean up the namespace afterward.

**Check:** The plain Pod shows the default requests and limits, `too-big` is rejected with a message naming the 500m maximum, one of the extra Pods is rejected for exceeding the Pod quota, and `kubectl describe quota` shows the used amounts.

<details><summary>One approach</summary>

Save as `guardrails.yaml`:

~~~yaml
apiVersion: v1
kind: Namespace
metadata: {name: team-guardrails}
---
apiVersion: v1
kind: ResourceQuota
metadata: {name: team-quota, namespace: team-guardrails}
spec:
  hard:
    pods: "4"
    requests.cpu: "1"
    requests.memory: 1Gi
    limits.cpu: "2"
    limits.memory: 2Gi
---
apiVersion: v1
kind: LimitRange
metadata: {name: team-defaults, namespace: team-guardrails}
spec:
  limits:
  - type: Container
    defaultRequest: {cpu: 50m, memory: 64Mi}
    default: {cpu: 200m, memory: 128Mi}
    max: {cpu: 500m, memory: 512Mi}
~~~

Save as `too-big.yaml`:

~~~yaml
apiVersion: v1
kind: Pod
metadata: {name: too-big, namespace: team-guardrails}
spec:
  containers:
  - name: box
    image: busybox:1.36
    command: ["sleep", "3600"]
    resources:
      requests: {cpu: 100m}
      limits: {cpu: 600m}
~~~

~~~bash
kubectl apply -f guardrails.yaml
kubectl describe quota team-quota -n team-guardrails
kubectl describe limitrange team-defaults -n team-guardrails
kubectl run plain -n team-guardrails --image=busybox:1.36 --restart=Never --command -- sleep 3600
kubectl get pod plain -n team-guardrails -o jsonpath='{.spec.containers[0].resources}'; echo
kubectl apply -f too-big.yaml
for i in 1 2 3 4; do kubectl run extra-$i -n team-guardrails --image=busybox:1.36 --restart=Never --command -- sleep 3600; done
kubectl describe quota team-quota -n team-guardrails
kubectl delete namespace team-guardrails
~~~

A ResourceQuota caps the total a namespace can use; a LimitRange sets per-container defaults and bounds. Once a quota covers CPU or memory, every Pod must declare those values, and the LimitRange defaults are what let simple Pods through. The fifth Pod fails at admission with a quota error when created directly, whereas a Deployment reports the same failure in its ReplicaSet Events (Lab 3.14).
</details>

### Task 4.12 — Place Pods deliberately: node labels, taints, and tolerations

**Starting state:** Any cluster, including a single-node one. Choose a node that already runs ordinary workloads (a worker node if you have one). **Request:** Label that node `workload=batch` and taint it `dedicated=batch:NoSchedule`. Create Pod `batch-runner` in `learn-k8s` that must run on nodes labeled `workload=batch`, without tolerating the taint, and explain why it stays Pending. Then add the matching toleration and show that it runs on that node. Remove the taint and label before doing anything else.

**Check:** The first Pod reports an untolerated taint, the second runs on the chosen node, and `kubectl describe node` no longer lists the taint afterward.

<details><summary>One approach</summary>

Save as `batch-runner.yaml`:

~~~yaml
apiVersion: v1
kind: Pod
metadata: {name: batch-runner, namespace: learn-k8s}
spec:
  nodeSelector: {workload: batch}
  containers:
  - name: box
    image: busybox:1.36
    command: ["sleep", "3600"]
~~~

~~~bash
kubectl get nodes
# Set NODE to the chosen node's name:
NODE=NODE_NAME
kubectl label node "$NODE" workload=batch
kubectl taint node "$NODE" dedicated=batch:NoSchedule
kubectl apply -f batch-runner.yaml
kubectl get pod batch-runner -n learn-k8s
kubectl describe pod batch-runner -n learn-k8s
~~~

Add this under the Pod's `spec` in `batch-runner.yaml`, then recreate the Pod:

~~~yaml
  tolerations:
  - key: dedicated
    operator: Equal
    value: batch
    effect: NoSchedule
~~~

~~~bash
kubectl delete pod batch-runner -n learn-k8s
kubectl apply -f batch-runner.yaml
kubectl wait -n learn-k8s --for=condition=Ready pod/batch-runner --timeout=120s
kubectl get pod batch-runner -n learn-k8s -o wide
kubectl delete pod batch-runner -n learn-k8s
kubectl taint node "$NODE" dedicated=batch:NoSchedule-
kubectl label node "$NODE" workload-
kubectl describe node "$NODE" | grep -i -A2 taints
~~~

A taint repels Pods; a toleration only permits scheduling and never forces it. A node selector or affinity attracts Pods to a node. Dedicated nodes normally need both: the taint keeps other workloads away and the selector steers the right workload in. Use `NoSchedule` for this exercise: `NoExecute` also evicts Pods already running on the node. On a one-node cluster, any new Pod without a toleration (including a rollout of `storefront`) cannot schedule while the taint exists, so complete the cleanup commands promptly.
</details>

### Task 4.13 — Take a node out of service safely (optional: two or more schedulable nodes)

**Prerequisite:** A cluster with at least two nodes that can run `storefront` Pods. With kind, create a separate cluster from a config that lists one `control-plane` and two `worker` nodes, then recreate the app from your saved files (`kubectl create namespace learn-k8s`, then apply `content.yaml` and `storefront.yaml`). Skip this task on a single-node cluster, because there is nowhere for evicted Pods to go. **Request:** Protect `storefront` with a PodDisruptionBudget that keeps at least two Pods available. Mark one worker as unschedulable, then drain it for maintenance and confirm that availability never fell below two, that no `storefront` Pod remains on that node, and that new Pods can use it again after maintenance.

**Check:** `kubectl get pdb` shows allowed disruptions during the drain, drained Pods are replaced on another node, and the node returns to `Ready` without `SchedulingDisabled`.

<details><summary>One approach</summary>

Save as `storefront-pdb.yaml`:

~~~yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata: {name: storefront, namespace: learn-k8s}
spec:
  minAvailable: 2
  selector:
    matchLabels: {app: storefront}
~~~

~~~bash
kubectl get nodes
kubectl apply -f storefront-pdb.yaml
kubectl get pdb storefront -n learn-k8s
kubectl get pods -n learn-k8s -o wide
# Set WORKER to a worker node that hosts storefront Pods:
WORKER=NODE_NAME
kubectl cordon "$WORKER"
kubectl get nodes
kubectl drain "$WORKER" --ignore-daemonsets --delete-emptydir-data
~~~

If the drain refuses because standalone Pods such as `client` have no controller, delete those practice Pods or add `--force`, understanding that they will not be recreated. While it runs, watch from another terminal with `kubectl get pods -n learn-k8s -o wide -w` and `kubectl get pdb -n learn-k8s -w`.

~~~bash
kubectl get pods -n learn-k8s -l app=storefront -o wide
kubectl get pdb storefront -n learn-k8s
kubectl uncordon "$WORKER"
kubectl get nodes
kubectl delete pdb storefront -n learn-k8s
~~~

`cordon` only stops new scheduling; `drain` cordons and then evicts Pods one by one through the eviction API, which honors PodDisruptionBudgets, so with three replicas and `minAvailable: 2` Kubernetes evicts one Pod and waits for its replacement to be Ready before the next. The budget protects against voluntary disruptions such as drains and does not stop `kubectl delete pod` or a node crash. `--disable-eviction` bypasses the budget and should be avoided. After `uncordon`, existing Pods do not move back automatically.
</details>

### Task 4.14 — Run replicas with stable names and their own storage (optional cluster feature)

**Prerequisite:** A default StorageClass, as in Task 4.8. **Request:** In namespace `learn-k8s`, save `queue.yaml` with a headless Service `queue` and a StatefulSet `queue` that runs two `busybox:1.36` replicas, each with its own 100Mi `ReadWriteOnce` volume at `/data` created from a claim template, and writes its hostname to `/data/id`. Show the Pod names, the PVCs, and the per-Pod DNS names from `client` (using your cluster's DNS suffix, commonly `cluster.local`). Write a note in `queue-0`, delete that Pod, and confirm the replacement has the same name and the note. Scale down to one replica and see what happens to the second volume. Clean up everything, including the claims.

**Check:** `queue-0` returns with its note, the example DNS name `queue-0.queue.learn-k8s.svc.cluster.local` resolves from `client` (substitute your cluster's DNS suffix if it differs), and `data-queue-1` still exists after scaling down.

<details><summary>One approach</summary>

~~~yaml
apiVersion: v1
kind: Service
metadata: {name: queue, namespace: learn-k8s}
spec:
  clusterIP: None
  selector: {app: queue}
  ports: [{name: tcp, port: 80}]
---
apiVersion: apps/v1
kind: StatefulSet
metadata: {name: queue, namespace: learn-k8s}
spec:
  serviceName: queue
  replicas: 2
  selector: {matchLabels: {app: queue}}
  template:
    metadata: {labels: {app: queue}}
    spec:
      containers:
      - name: worker
        image: busybox:1.36
        command: ["sh", "-c", "hostname > /data/id; sleep 36000"]
        volumeMounts: [{name: data, mountPath: /data}]
  volumeClaimTemplates:
  - metadata: {name: data}
    spec:
      accessModes: [ReadWriteOnce]
      resources: {requests: {storage: 100Mi}}
~~~

~~~bash
kubectl apply -f queue.yaml
kubectl rollout status statefulset/queue -n learn-k8s --timeout=180s
kubectl get pods,pvc -n learn-k8s
kubectl exec -n learn-k8s queue-0 -- sh -c 'echo kept > /data/note; cat /data/id'
kubectl exec -n learn-k8s client -- nslookup queue-0.queue.learn-k8s.svc.cluster.local
kubectl exec -n learn-k8s client -- nslookup queue
kubectl delete pod queue-0 -n learn-k8s
kubectl wait -n learn-k8s --for=condition=Ready pod/queue-0 --timeout=180s
kubectl exec -n learn-k8s queue-0 -- cat /data/note
kubectl scale statefulset queue -n learn-k8s --replicas=1
kubectl get pods,pvc -n learn-k8s
kubectl delete -f queue.yaml
kubectl delete pvc data-queue-0 data-queue-1 -n learn-k8s --ignore-not-found
~~~

A StatefulSet gives each Pod a stable ordinal name, starts them in order, and creates one claim per replica from `volumeClaimTemplates`. The headless Service gives each Pod its own DNS name. Deleting a Pod or scaling down does not delete its claim by default, which is safe for data but means claims accumulate until you remove them. Use a StatefulSet when identity or per-replica storage matters; for interchangeable replicas, a Deployment is simpler.
</details>

### Task 4.15 — Run one agent on every node and read Pod metadata

**Starting state:** Namespace `learn-k8s` exists. **Request:** Run a DaemonSet `node-agent` using `busybox:1.36` so one Pod runs on each eligible node. Each Pod must know its own node name, Pod name, and Pod IP through environment variables and expose its own labels as a file at `/etc/podinfo/labels`. Compare the DaemonSet's desired count with your node count, read each Pod's startup line, and explain why a control-plane node may be skipped.

**Check:** The DaemonSet reports a Ready Pod per eligible node, each log line names a different node, and the labels file includes `app=node-agent`.

<details><summary>One approach</summary>

~~~yaml
apiVersion: apps/v1
kind: DaemonSet
metadata: {name: node-agent, namespace: learn-k8s}
spec:
  selector: {matchLabels: {app: node-agent}}
  template:
    metadata: {labels: {app: node-agent, tier: agent}}
    spec:
      containers:
      - name: agent
        image: busybox:1.36
        command: ["sh", "-c", "echo agent on $NODE_NAME as $POD_NAME with ip $POD_IP; sleep 36000"]
        env:
        - name: NODE_NAME
          valueFrom: {fieldRef: {fieldPath: spec.nodeName}}
        - name: POD_NAME
          valueFrom: {fieldRef: {fieldPath: metadata.name}}
        - name: POD_IP
          valueFrom: {fieldRef: {fieldPath: status.podIP}}
        resources:
          requests: {cpu: 10m, memory: 16Mi}
        volumeMounts:
        - {name: podinfo, mountPath: /etc/podinfo}
      volumes:
      - name: podinfo
        downwardAPI:
          items:
          - {path: labels, fieldRef: {fieldPath: metadata.labels}}
~~~

~~~bash
kubectl apply -f node-agent.yaml
kubectl rollout status daemonset/node-agent -n learn-k8s --timeout=120s
kubectl get daemonset node-agent -n learn-k8s
kubectl get nodes
kubectl get pods -n learn-k8s -l app=node-agent -o wide
kubectl logs -n learn-k8s -l app=node-agent --prefix
kubectl exec -n learn-k8s daemonset/node-agent -- cat /etc/podinfo/labels
kubectl delete daemonset node-agent -n learn-k8s
~~~

A DaemonSet places one Pod per node that matches its scheduling rules, so it suits log collectors, monitoring agents, and network plugins. New nodes get a Pod automatically. Control-plane nodes usually carry a `NoSchedule` taint, so the agent skips them unless the Pod template tolerates `node-role.kubernetes.io/control-plane`. The downward API passes the Pod's own metadata to the container, either as environment variables or as files, so the application needs no Kubernetes API access to learn who it is.
</details>

After finishing, inspect `kubectl get all -n learn-k8s` and `kubectl get pvc -n learn-k8s`. Delete the disposable namespace only when you are done practicing and have checked the claim's reclaim policy.

Before you delete the namespace, remove what lives outside it or on the nodes: the Helm release from Task 4.9 (if you skipped the uninstall), namespaces `shop-dev`, `shop-prod`, and `team-guardrails`, node labels and taints from Task 4.12, a cordoned node from Task 4.13, and any PersistentVolumes with a `Retain` reclaim policy left by Tasks 4.8 and 4.14.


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
- In Level 3, inspect evidence for the symptom: Events for scheduling and image pulls, `--previous` logs and the last terminated state for restarts, ReplicaSet or Job Events when no Pod could be created, and selectors and EndpointSlices for Service routing.
- In Levels 5–6, note which topics cost you time and revisit those labs.

## Chapter Summary

| Level | Focus | Ready to move on when |
| --- | --- | --- |
| 1 — Core workloads | Namespace, Pod, Deployment, labels, Service, exec and cp, generated YAML, Service types | You can trace a request to the right Pods and keep a manifest in sync. |
| 2 — Application operations | Config and Secrets, resources, probes, init and sidecar containers, release history, Jobs | You can update the site and explain what changes in running Pods. |
| 3 — Troubleshooting | Reproducible failures: selectors, probes, images, memory, quotas, Jobs, finalizers, no-shell debugging | You identify causes from Events, logs, and live state before fixing them. |
| 4 — Operations requests | Release, RBAC, Helm, Kustomize, guardrails, placement, node drains, optional ingress/HPA/storage/StatefulSet | Your saved files and live site agree, and you can prove client behavior. |
| 5 — Timed tasks | CKAD speed | You consistently finish within each target. |
| 6 — Mock exams | Full simulation | You reach at least 12/17 on each mock as a personal practice benchmark. |

**Next:** Chapter 10 — CKAD Study & Exam Plan ties every chapter in this guide into one weight-proportional study schedule and a final exam-day checklist.
\newpage