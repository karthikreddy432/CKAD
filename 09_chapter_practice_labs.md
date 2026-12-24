# Kubernetes learn-by-doing: core path

For kind on an 8 GB laptop. Work through the parts in order, write the YAML yourself, and attempt each task before opening the answer. Use namespace `learn-k8s` unless a task says otherwise.

**Setup:** `kind create cluster --name k8s-labs`. You need `kubectl`, `curl`, `helm` (Parts 4 and 6) and internet access for images.

**The client Pod:** it sleeps for 10 hours and does not restart. If it shows `Completed`, run `kubectl delete pod client -n learn-k8s` and create it again (Task 1.5).

## Part 1 — Run and expose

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

### Task 1.7 — Find and group objects with labels and output formats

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

### Task 1.8 — Work inside a running container

**Starting state:** Three Ready `storefront` Pods and the `client` Pod in namespace `learn-k8s`.

**Do:** First send a request for `/practice-404` from `client` and find which Pod logged it with `kubectl logs -l app=storefront --prefix --tail=30`. Then open an interactive shell in the `web` container of one `storefront` Pod and find the file that makes nginx listen on port 80. Run one command non-interactively with `kubectl exec`. Copy that nginx configuration file to your computer and copy a small local file into the Pod's `/tmp`. Follow the Pod's logs while `client` sends requests, then read only the last five minutes. Delete the Pod and check whether the copied file survived.

**Check:** You can name the Pod that logged the 404. Your local copy of the config contains the `listen` line, `/tmp/note.txt` existed in the Pod you copied it to, and it is missing from the replacement Pods.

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

The last command should fail because the file lived in the old container's filesystem. `-it` allocates an interactive terminal, `-c` selects a container (required when a Pod has more than one), and `--` separates kubectl flags from the command to run. `kubectl cp` needs `tar` inside the image; for images without a shell or `tar`, see Incident 5.12. Fix real problems in the image, manifest, or ConfigMap, because changes made inside a running container disappear when the Pod is replaced.
</details>

### Task 1.9 — Generate manifests and look up fields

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

### Task 1.10 — Choose a Service type and use named ports

**Starting state:** `storefront.yaml` from Task 1.6 with three replicas, and the `client` Pod in namespace `learn-k8s`.

**Do:** Give the container port in `storefront.yaml` the name `http` and apply it. Save `storefront-extra.yaml` with two more Services that select `app=storefront`: `storefront-nodeport` (type NodePort, `targetPort: http`) and `storefront-headless` (`clusterIP: None`). From `client`, request the page through a node's internal IP (`kubectl get nodes -o wide`) and the assigned node port. Compare the DNS answers for `storefront` and `storefront-headless`. Explain when you would choose ClusterIP, NodePort, LoadBalancer, headless, and ExternalName Services. Delete the two extra Services afterward.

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

ClusterIP is reachable only inside the cluster. NodePort opens the same port (30000–32767 by default) on every node on top of a ClusterIP. LoadBalancer asks a cloud provider or an add-on such as MetalLB for an external address and stays `<pending>` on a plain local cluster. A headless Service has no virtual IP, so DNS returns the Pod IPs directly; StatefulSets rely on this. ExternalName is a DNS alias to a name outside the cluster. Reaching a NodePort from your laptop depends on the cluster (kind needs port mappings; minikube offers `minikube service`), which is why this task tests from inside the cluster. A named port lets Services and probes refer to `http` so the number changes in one place.
</details>

## Part 2 — Configure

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

**Do:** Add `APP_MODE: practice` to the `storefront-content` ConfigMap. Inject only that key into container `web` as environment variable `APP_MODE`. Keep the `index.html` key and existing volume mount. Apply both files, then check the value in one Pod. Change the ConfigMap value to `review` and check that same Pod again. Restart the Deployment and check a new Pod.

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

### Task 2.4 — Keep credentials out of Pod YAML

**Do:** Create practice Secret `storefront-token` containing `token=practice-only` in `learn-k8s`. Add a Secret volume and mount to the existing Deployment document in `storefront.yaml`, keeping the ConfigMap mount. Roll out and verify that the file at `/run/storefront-token/token` is nonempty without printing its value. Explain what would happen if the Secret were missing.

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

### Task 2.5 — Inject settings and credentials as environment variables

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

`envFrom` imports every key at once. Newer Kubernetes versions accept most printable characters in variable names, while older ones skip invalid keys and record an Event. `--from-file=NAME` creates a key named after the file, which is how whole config files are stored, while `--from-env-file` creates one key per line. Environment variables are fixed when the container starts, so changed values need new Pods. Secret values are only base64-encoded in the API, so anyone allowed to read the Secret can decode them. Delete `env-demo` and `db-credentials` when finished; the ConfigMap is harmless to keep.
</details>

**Clean up:** these objects are not used again.

~~~bash
kubectl delete pod env-demo -n learn-k8s --ignore-not-found
kubectl delete configmap app-settings -n learn-k8s --ignore-not-found
kubectl delete secret db-credentials -n learn-k8s --ignore-not-found
~~~

## Part 3 — Operate

### Task 3.1 — Decide when a Pod should receive traffic

**Do:** In namespace `learn-k8s`, add readiness and liveness HTTP checks for `/` on port 80. Set readiness period to 5 seconds and liveness period to 10 seconds. Roll out. Temporarily change only the readiness path in your file to `/missing`, apply, and inspect old and new Pods plus EndpointSlices. Restore `/` and apply again. Explain why unready new Pods do not necessarily remove all Service backends during a rolling update.

**Check:** Three Pods are Ready after the fix, and a client request succeeds throughout the healthy state.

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
# Change the readiness path to /missing in storefront.yaml, then:
kubectl apply -f storefront.yaml
# This times out, which is expected:
kubectl rollout status deployment/storefront -n learn-k8s --timeout=30s
kubectl get pods -n learn-k8s -l app=storefront -o wide
kubectl describe pod -n learn-k8s -l app=storefront
kubectl get endpointslice -n learn-k8s -l kubernetes.io/service-name=storefront -o yaml
# Restore / in storefront.yaml and apply again.
kubectl apply -f storefront.yaml
kubectl rollout status deployment/storefront -n learn-k8s --timeout=120s
~~~

Readiness controls traffic; liveness restarts a container. A Deployment can retain old Ready Pods while a new revision is unready. For an app that takes a long time to start, add a startup probe before using aggressive liveness checks.
</details>

### Task 3.2 — Start slowly and stop gracefully

**Starting state:** `storefront.yaml` contains the probes from Task 3.1 and three Ready replicas in namespace `learn-k8s`.

**Do:** Add a startup probe on `/` port 80 that allows up to 60 seconds for the container to start (check every 2 seconds). Add `terminationGracePeriodSeconds: 30` to the Pod template and a `preStop` hook that waits 5 seconds. Apply, then delete one `storefront` Pod and measure how long the deletion takes. Read the Events. Then run a separate temporary Pod whose main process ignores `SIGTERM`, delete it, and compare the time.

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

### Task 3.3 — Release a new image, then roll back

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

### Task 3.4 — Keep release history readable and roll back to a chosen revision

**Starting state:** `storefront.yaml` uses `nginx:1.27-alpine` and three replicas are Ready in namespace `learn-k8s`.

**Do:** Annotate the Deployment so the current revision has the change cause `baseline: nginx 1.27-alpine`. Make two more releases from the file, recording a change cause after each: first `nginx:1.27`, then `nginx:1.26-alpine`. Read the rollout history, inspect one old revision's details, and roll back to the baseline revision by number. Make `storefront.yaml` match the live Deployment again and confirm there is no difference.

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

### Task 3.5 — Finish a one-off task and schedule it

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

### Task 3.6 — Control Job retries, cleanup, and CronJob schedules

**Starting state:** The Job and CronJob from Task 3.5 exist in namespace `learn-k8s`. These objects are separate from `storefront.yaml`. Setting a CronJob time zone requires Kubernetes 1.27 or newer.

**Do:** Create Job `report-ttl` that prints `report generated`, retries at most once, stops if it runs longer than 120 seconds, and deletes itself 60 seconds after finishing. Watch it complete and disappear. Then suspend CronJob `inventory-hourly`, set its `timeZone` (for example `America/New_York`), and limit its retained history to one successful and one failed Job. Check that the CronJob reports it is suspended. Delete the CronJob when finished.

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

**Clean up:** the practice Jobs are not used again.

~~~bash
kubectl delete job inventory-once inventory-now -n learn-k8s --ignore-not-found
~~~

### Task 3.7 — Wait for a dependency with an init container

**Starting state:** `storefront` and its Service are healthy in namespace `learn-k8s`. This task creates a separate Pod there and does not change `storefront.yaml`.

**Do:** Save `init-demo.yaml` for Pod `init-demo`. An init container `wait-for-api` (`busybox:1.36`) must keep requesting `http://storefront-api/` until it succeeds, saving the response to a shared `emptyDir`. The main container `app` then prints the saved page and sleeps. Apply it while the Service `storefront-api` does not exist and observe the Pod status and the init container's logs. Then create that Service on port 80 in front of the `storefront` Pods and watch the Pod continue.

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

### Task 3.8 — Add a logging sidecar and read multi-container Pods

**Starting state:** Namespace `learn-k8s` exists. This task creates one Pod and does not change `storefront.yaml`.

**Do:** Save Pod `log-demo` with an app container and a native sidecar (both `busybox:1.36`) that share an `emptyDir` mounted at `/var/log/app`. Container `app` appends the output of `date` to `/var/log/app/app.log` every two seconds and writes nothing to standard output. Container `log-tail` follows that file with `tail -F` so its standard output carries the log lines. Read logs with no container selected, then for each container, then for all containers with prefixes. Check READY and the Pod's container list.

**Check:** The Pod shows `2/2` Ready, the default `kubectl logs` shows nothing from `app`, and the `log-tail` logs show timestamps.

<details><summary>Example</summary>

~~~yaml
apiVersion: v1
kind: Pod
metadata: {name: log-demo, namespace: learn-k8s}
spec:
  initContainers:
  - name: log-tail
    image: busybox:1.36
    restartPolicy: Always   # makes this a native sidecar
    command: ["sh", "-c", "touch /var/log/app/app.log; tail -F /var/log/app/app.log"]
    volumeMounts: [{name: logs, mountPath: /var/log/app}]
  containers:
  - name: app
    image: busybox:1.36
    command: ["sh", "-c", "while true; do date >> /var/log/app/app.log; sleep 2; done"]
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

A native sidecar is an init container with `restartPolicy: Always`. It starts before the app, runs for the life of the Pod and stops after the app. Use `-c` to read a specific container. Prefer writing logs to standard output when you can.
</details>

### Task 3.9 — Run with limited privileges and writable scratch space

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
# The root mount should show "ro":
kubectl exec -n learn-k8s scratch-worker -- grep ' / ' /proc/mounts
kubectl describe pod scratch-worker -n learn-k8s
~~~

The second write should fail. A non-root user cannot write to `/root` anyway, so use the `ro` mount option to confirm the read-only filesystem. The writable `emptyDir` supplies scratch space while the image filesystem stays read-only. Delete the Pod when finished; its scratch data disappears with it.
</details>

**Clean up:** the practice Pod is not used again.

~~~bash
kubectl delete pod scratch-worker -n learn-k8s --ignore-not-found
~~~

### Task 3.10 — Measure resource use

**Do:** Install Metrics Server, then compare actual use of your Pods with their requests.

**Check:** `kubectl top pods` shows values.

<details><summary>Example</summary>

The `--kubelet-insecure-tls` flag is for local kind clusters only.

~~~bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
kubectl patch deployment metrics-server -n kube-system --type=json -p '[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]'
kubectl rollout status deployment/metrics-server -n kube-system
# Wait about a minute, then:
kubectl top nodes
kubectl top pods -n learn-k8s
# Compare with the requests:
kubectl get pods -n learn-k8s -o custom-columns='NAME:.metadata.name,CPU_REQ:.spec.containers[*].resources.requests.cpu,MEM_REQ:.spec.containers[*].resources.requests.memory'
~~~
</details>

### Task 3.11 — Autoscale under load

**Do:** Create Deployment `hpa-demo` (`nginx:1.27-alpine`, CPU request `10m`), expose it on port 80, and add a HorizontalPodAutoscaler for 1–4 replicas at 50% CPU. Generate load from a temporary BusyBox Pod, watch it scale, then stop the load. Needs Task 3.10.

**Check:** Replicas rise under load and fall a few minutes after it stops.

<details><summary>Example</summary>

~~~bash
kubectl create deployment hpa-demo -n learn-k8s --image=nginx:1.27-alpine
kubectl set resources deployment hpa-demo -n learn-k8s --requests=cpu=10m,memory=32Mi
kubectl expose deployment hpa-demo -n learn-k8s --port=80
kubectl autoscale deployment hpa-demo -n learn-k8s --cpu-percent=50 --min=1 --max=4
kubectl run load -n learn-k8s --image=busybox:1.36 --restart=Never -- sh -c 'while true; do wget -q -O /dev/null http://hpa-demo; done'
kubectl get hpa hpa-demo -n learn-k8s -w
# After it scales, press Ctrl+C, stop the load and watch again:
kubectl delete pod load -n learn-k8s
kubectl get hpa hpa-demo -n learn-k8s -w
# Cleanup:
kubectl delete hpa,service,deployment hpa-demo -n learn-k8s
~~~
</details>

**Clean up:** Metrics Server is not used again. This frees memory.

~~~bash
kubectl delete -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
~~~

## Part 4 — Persist and route

### Task 4.1 — Run a database with persistent storage

**Do:** Create Secret `db-auth` with key `password`. Run `postgres:17` as a one-replica StatefulSet `db` with a 1Gi volume claim mounted at `/var/lib/postgresql/data` and a headless Service `db` on port 5432. Set `POSTGRES_PASSWORD` from the Secret (use `practice-only`). Create table `notes(t text)`, insert a row, delete Pod `db-0`, and read the row again.

**Check:** The row survives and the claim is `Bound`.

<details><summary>Example</summary>

Save as `db.yaml`:

~~~yaml
apiVersion: v1
kind: Service
metadata: {name: db, namespace: learn-k8s}
spec:
  clusterIP: None
  selector: {app: db}
  ports: [{port: 5432}]
---
apiVersion: apps/v1
kind: StatefulSet
metadata: {name: db, namespace: learn-k8s}
spec:
  serviceName: db
  replicas: 1
  selector: {matchLabels: {app: db}}
  template:
    metadata: {labels: {app: db}}
    spec:
      containers:
      - name: postgres
        image: postgres:17
        env:
        - name: POSTGRES_PASSWORD
          valueFrom: {secretKeyRef: {name: db-auth, key: password}}
        readinessProbe:
          exec: {command: ["pg_isready", "-h", "127.0.0.1", "-U", "postgres"]}
        resources:
          requests: {cpu: 50m, memory: 128Mi}
          limits: {memory: 384Mi}
        volumeMounts: [{name: data, mountPath: /var/lib/postgresql/data}]
  volumeClaimTemplates:
  - metadata: {name: data}
    spec:
      accessModes: [ReadWriteOnce]
      resources: {requests: {storage: 1Gi}}
~~~

~~~bash
kubectl create secret generic db-auth -n learn-k8s --from-literal=password=practice-only
kubectl apply -f db.yaml
kubectl rollout status statefulset/db -n learn-k8s
kubectl exec -n learn-k8s db-0 -- psql -U postgres -c "create table notes(t text); insert into notes values ('kept');"
kubectl delete pod db-0 -n learn-k8s
kubectl rollout status statefulset/db -n learn-k8s
kubectl exec -n learn-k8s db-0 -- psql -U postgres -c "select * from notes;"
kubectl get pvc -n learn-k8s
~~~
</details>

### Task 4.2 — Scale the StatefulSet

**Do:** Scale `db` to two replicas, inspect Pod names and claims, then scale back to one.

**Check:** You see `db-0` and `db-1` with separate claims. The claim for `db-1` remains after scaling down. The two databases are independent, not replicated.

<details><summary>Example</summary>

~~~bash
kubectl scale statefulset db -n learn-k8s --replicas=2
kubectl rollout status statefulset/db -n learn-k8s
kubectl get pods,pvc -n learn-k8s
kubectl scale statefulset db -n learn-k8s --replicas=1
kubectl wait -n learn-k8s --for=delete pod/db-1 --timeout=120s
kubectl get pvc -n learn-k8s
kubectl delete pvc data-db-1 -n learn-k8s
~~~
</details>

### Task 4.3 — Follow a claim to its volume

**Do:** Find the PersistentVolume behind `data-db-0`, its StorageClass and its reclaim policy.

**Check:** You can say what happens to the volume when its claim is deleted.

<details><summary>Example</summary>

~~~bash
kubectl get storageclass
kubectl get pvc data-db-0 -n learn-k8s
kubectl get pv
kubectl describe pv "$(kubectl get pvc data-db-0 -n learn-k8s -o jsonpath='{.spec.volumeName}')"
~~~

With reclaim policy `Delete`, deleting the claim also removes the volume and its data once no Pod uses the claim. `Retain` keeps the volume for manual recovery. Do not delete `data-db-0` here.
</details>

### Task 4.4 — Connect a second tier

**Do:** From a temporary `postgres:17` Pod, use `psql` (password in `PGPASSWORD`) to reach the database by its Service name `db`, taking the password from the Secret.

**Check:** The query returns your row over the network.

<details><summary>Example</summary>

~~~bash
kubectl run db-client -n learn-k8s --image=postgres:17 --restart=Never --overrides='{"spec":{"containers":[{"name":"db-client","image":"postgres:17","command":["sleep","3600"],"env":[{"name":"PGPASSWORD","valueFrom":{"secretKeyRef":{"name":"db-auth","key":"password"}}}]}]}}'
kubectl wait -n learn-k8s --for=condition=Ready pod/db-client --timeout=180s
kubectl exec -n learn-k8s db-client -- psql -h db -U postgres -c "select * from notes;"
kubectl delete pod db-client -n learn-k8s
~~~
</details>

### Task 4.5 — Restrict access to the database

**Do:** Allow only Pods labelled `db-access=true` to reach `db` on port 5432. Test one allowed and one blocked `postgres:17` Pod with `pg_isready`, then remove the policy. This needs kind 0.24 or newer.

**Check:** The labelled Pod reports that the database accepts connections; the other gets no response.

<details><summary>Example</summary>

~~~bash
cat > db-policy.yaml <<'END'
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: {name: db-only, namespace: learn-k8s}
spec:
  podSelector: {matchLabels: {app: db}}
  policyTypes: [Ingress]
  ingress:
  - from:
    - podSelector: {matchLabels: {db-access: "true"}}
    ports:
    - {protocol: TCP, port: 5432}
END
kubectl apply -f db-policy.yaml
kubectl run np-ok -n learn-k8s --rm -i --restart=Never --image=postgres:17 --labels=db-access=true -- pg_isready -h db -t 5
kubectl run np-no -n learn-k8s --rm -i --restart=Never --image=postgres:17 -- pg_isready -h db -t 5
# Remove it, or later database incidents will be blocked:
kubectl delete -f db-policy.yaml
~~~
</details>

### Task 4.6 — Route HTTP with Ingress

**Do:** Install Traefik with Helm in namespace `traefik`. Create an Ingress `storefront` sending host `shop.local` to Service `storefront` port 80. Test through a port-forward from local port 8080 to the Traefik Service.

**Check:** The right host returns your page; another host returns 404.

<details><summary>Example</summary>

~~~bash
helm repo add traefik https://traefik.github.io/charts
helm install traefik traefik/traefik -n traefik --create-namespace
kubectl rollout status deployment/traefik -n traefik
kubectl create ingress storefront -n learn-k8s --class=traefik --rule="shop.local/*=storefront:80"
kubectl port-forward -n traefik service/traefik 8080:80
# In another terminal:
curl -H 'Host: shop.local' http://127.0.0.1:8080/
curl -i -H 'Host: other.local' http://127.0.0.1:8080/
~~~
</details>

**Clean up:** keep the database, Ingress and Traefik for Part 5. You can stop the port-forward until Incident 5.15.

## Part 5 — Break and fix

Start with a healthy `storefront` and a Ready `client` Pod. Titles are hidden so you diagnose from symptoms; run the setup without studying it. Triage: get → describe → events → logs (`--previous`) → compare with your YAML.

**Done when:** the symptom is gone, the Pods or claim involved are healthy, and you can state the cause in one sentence. After each incident, remove its practice objects, but keep anything a later incident needs; each **Clean up** note says what to remove.

### Incident 5.1

**Setup:** Run `kubectl patch service storefront -n learn-k8s -p '{"spec":{"selector":{"app":"missing"}}}'`.

**Symptom:** `client` cannot fetch `storefront`. The Deployment still has three Ready Pods. Find the cause and fix it.

<details><summary>Diagnosis and repair</summary>

Inspect `kubectl get service storefront -n learn-k8s -o yaml`, Pod labels, and `kubectl get endpointslice -n learn-k8s -l kubernetes.io/service-name=storefront -o yaml`. Restore the selector:

~~~bash
kubectl patch service storefront -n learn-k8s -p '{"spec":{"selector":{"app":"storefront"}}}'
kubectl exec -n learn-k8s client -- wget -qO- http://storefront/
~~~

DNS can resolve a Service with no ready backends. The selector must match the Pod template labels.
</details>

### Incident 5.2

**Setup:** Run `kubectl patch service storefront -n learn-k8s -p '{"spec":{"ports":[{"port":80,"targetPort":8081}]}}'`.

**Symptom:** The Service has ready endpoints but a client request to port 80 fails. Find the cause and fix it.

<details><summary>Diagnosis and repair</summary>

Inspect Service and EndpointSlice ports. Nginx listens on 80; changing a Service's `targetPort` does not make the container listen elsewhere.

~~~bash
kubectl get service storefront -n learn-k8s -o yaml
kubectl get endpointslice -n learn-k8s -l kubernetes.io/service-name=storefront -o yaml
kubectl patch service storefront -n learn-k8s -p '{"spec":{"ports":[{"port":80,"targetPort":80}]}}'
kubectl exec -n learn-k8s client -- wget -qO- http://storefront/
~~~
</details>

### Incident 5.3

**Setup:** In namespace `learn-k8s`, create ConfigMap `runtime` and a small Deployment:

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

**Symptom:** A new Pod reports a container configuration error. Find the cause and fix it.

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

**Clean up:** remove the practice objects after you solve it.

~~~bash
kubectl delete deployment config-check -n learn-k8s --ignore-not-found
kubectl delete configmap runtime -n learn-k8s --ignore-not-found
~~~

### Incident 5.4

**Setup:** In namespace `learn-k8s`, save and apply the Deployment as `worker.yaml`:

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

Run `kubectl apply -f worker.yaml` to create the worker.

**Symptom:** The worker restarts. Find the cause and fix it.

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

**Clean up:** remove the practice objects after you solve it.

~~~bash
kubectl delete deployment worker -n learn-k8s --ignore-not-found
~~~

### Incident 5.5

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

Run `kubectl apply -f capacity-check.yaml` to create the Pod.

**Symptom:** The Pod stays Pending. Find the reason and fix it.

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

**Clean up:** remove the practice objects after you solve it.

~~~bash
kubectl delete pod capacity-check -n learn-k8s --ignore-not-found
~~~

### Incident 5.6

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

Run `kubectl apply -f selector-check.yaml` to create the Pod.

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

The scheduling Event says no node matched the Pod's node selector or affinity. This differs from Incident 5.5, where the message reports insufficient CPU or memory, and from a taint problem, where it names an untolerated taint. Labels must match exactly. If a node truly has the required property, label the node instead (`kubectl label node NODE_NAME disktype=ssd`), but do not label nodes just to make a Pod schedule. Scheduling fields on a Pending Pod cannot be loosened in place, so recreate it from the corrected file.
</details>

**Clean up:** remove the practice objects after you solve it.

~~~bash
kubectl delete pod selector-check -n learn-k8s --ignore-not-found
~~~

### Incident 5.7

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

Run `kubectl apply -f pull-check.yaml` to create the Pod.

**Symptom:** The Pod never starts and shows `ErrImagePull` or `ImagePullBackOff`. Read the Event text, classify the failure as a missing tag, an unreachable registry, or a rejected login, then fix it so the Pod runs (use `busybox:1.36`).

<details><summary>Diagnosis and repair</summary>

~~~bash
kubectl get pod pull-check -n learn-k8s
kubectl describe pod pull-check -n learn-k8s
# Set image to busybox:1.36 in pull-check.yaml, then:
kubectl apply -f pull-check.yaml
kubectl wait -n learn-k8s --for=condition=Ready pod/pull-check --timeout=120s
kubectl delete pod pull-check -n learn-k8s
~~~

The Events mention a host that cannot be resolved. Compare the three common pull failures: `not found` or `manifest unknown` means the repository exists but the tag does not (Part 3, rollouts); `no such host`, a timeout, or a TLS error means the registry name or network path is wrong; `unauthorized` or `pull access denied` means the registry needs credentials. For a private registry, create a secret with `kubectl create secret docker-registry regcred --docker-server=SERVER --docker-username=USER --docker-password=PASSWORD -n learn-k8s` and reference it from the Pod template:

~~~yaml
spec:
  imagePullSecrets:
  - name: regcred
~~~

The Secret must be in the same namespace as the Pod. The container image is one of the few Pod fields that can be updated in place, which is why applying the corrected file works here.
</details>

### Incident 5.8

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

Run `kubectl apply -f memory-check.yaml` to create the worker.

**Symptom:** The Pod restarts and eventually shows `CrashLoopBackOff`, but its logs never reach `loaded`. Find the exact reason and exit code, then fix it so the logs reach `loaded` and the Pod stays running.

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

**Clean up:** remove the practice objects after you solve it.

~~~bash
kubectl delete deployment memory-check -n learn-k8s --ignore-not-found
~~~

### Incident 5.9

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

Run `kubectl apply -f probe-check.yaml` to create the Deployment.

**Symptom:** nginx starts normally, yet the restart count keeps rising about every fifteen seconds. Find the cause and fix it.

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

The Events report that the liveness probe failed with status 404 and that the container will be restarted. The previous logs show nginx answering `/healthz` with 404 to the kubelet's probe user agent, so the app is healthy but the check is wrong. Liveness restarts a container, readiness only removes it from Services (Part 3, probes), and a startup probe protects slow starts. Point probes at an endpoint that exists and reflects real health, and avoid thresholds so tight that a brief slowdown triggers restarts.
</details>

**Clean up:** remove the practice objects after you solve it.

~~~bash
kubectl delete deployment probe-check -n learn-k8s --ignore-not-found
~~~

### Incident 5.10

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

Run `kubectl apply -f report-job.yaml` to create the Job.

**Symptom:** The Job never completes and its Pods show `Error`. Find why the Pods fail and why the Job stops creating new ones. Fix it so the Job completes without any external file.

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

**Clean up:** remove the practice objects after you solve it.

~~~bash
kubectl delete job nightly-report -n learn-k8s --ignore-not-found
~~~

### Incident 5.11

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

The ReplicaSet Events show a `FailedCreate` message that the quota was exceeded, with the used and limited counts. When admission rejects a Pod, no Pod object exists, so look at the controller that tried to create it. Raising a quota is a policy decision; reducing `replicas` is the alternative. A quota on CPU or memory also rejects Pods that omit requests unless a LimitRange supplies defaults. The controller retries with a delay, so allow some seconds after the change.
</details>

### Incident 5.12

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

### Incident 5.13 (optional)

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

### Incident 5.14

**Setup:** Save the manifest as `cache.yaml` and apply it:

~~~bash
cat > cache.yaml <<'END'
apiVersion: v1
kind: PersistentVolumeClaim
metadata: {name: cache, namespace: learn-k8s}
spec:
  storageClassName: fast
  accessModes: [ReadWriteOnce]
  resources: {requests: {storage: 100Mi}}
---
apiVersion: v1
kind: Pod
metadata: {name: cache-user, namespace: learn-k8s}
spec:
  containers:
  - name: box
    image: busybox:1.36
    command: ["sleep", "3600"]
    volumeMounts: [{name: cache, mountPath: /cache}]
  volumes:
  - name: cache
    persistentVolumeClaim: {claimName: cache}
END
kubectl apply -f cache.yaml
~~~

**Symptom:** The Pod stays Pending. Find the reason and fix it.

<details><summary>Diagnosis and repair</summary>

`kubectl describe pvc cache -n learn-k8s` shows that StorageClass `fast` does not exist. Run `kubectl get storageclass`. The class cannot be changed on an existing claim, so delete the Pod and claim, change it to `standard`, and apply again.

~~~bash
kubectl delete -f cache.yaml
sed -i 's/storageClassName: fast/storageClassName: standard/' cache.yaml
kubectl apply -f cache.yaml
kubectl wait -n learn-k8s --for=condition=Ready pod/cache-user --timeout=120s
~~~
</details>

**Clean up:** remove the practice objects after you solve it.

~~~bash
kubectl delete pod cache-user -n learn-k8s --ignore-not-found
kubectl delete pvc cache -n learn-k8s --ignore-not-found
~~~

### Incident 5.15

**Setup:** With the Task 4.6 port-forward running:

~~~bash
kubectl patch service storefront -n learn-k8s -p '{"spec":{"selector":{"app":"nothing"}}}'
~~~

**Symptom:** Requests through the Ingress fail. Note the status code and trace Ingress → Service → EndpointSlice → Pods, then fix the fault.

<details><summary>Diagnosis and repair</summary>

Expect 503 (some controllers or settings give 404). The Service has no endpoints. Restore the selector:

~~~bash
kubectl get endpointslice -n learn-k8s -l kubernetes.io/service-name=storefront
kubectl patch service storefront -n learn-k8s -p '{"spec":{"selector":{"app":"storefront"}}}'
curl -i -H 'Host: shop.local' http://127.0.0.1:8080/
~~~
</details>

**Clean up:** the Ingress and Traefik are not used again. Stop the port-forward, then run:

~~~bash
kubectl delete ingress storefront -n learn-k8s --ignore-not-found
helm uninstall traefik -n traefik
kubectl delete namespace traefik
~~~

### Incident 5.16

**Setup:**

~~~bash
kubectl create serviceaccount viewer -n learn-k8s
kubectl create role viewer -n learn-k8s --verb=get,list --resource=pods
kubectl create rolebinding viewer -n learn-k8s --role=viewer --serviceaccount=learn-k8s:viewer
kubectl get deployments -n learn-k8s --as=system:serviceaccount:learn-k8s:viewer
~~~

**Symptom:** The last command returns `Forbidden`. Let ServiceAccount `viewer` get and list Deployments in `learn-k8s`, and nothing more.

<details><summary>Diagnosis and repair</summary>

Deployments are in the `apps` API group and the Role covers only Pods.

~~~bash
kubectl create role deploy-viewer -n learn-k8s --verb=get,list --resource=deployments.apps
kubectl create rolebinding deploy-viewer -n learn-k8s --role=deploy-viewer --serviceaccount=learn-k8s:viewer
kubectl auth can-i list deployments -n learn-k8s --as=system:serviceaccount:learn-k8s:viewer
~~~
</details>

**Clean up:** remove the practice objects after you solve it.

~~~bash
kubectl delete rolebinding viewer deploy-viewer -n learn-k8s --ignore-not-found
kubectl delete role viewer deploy-viewer -n learn-k8s --ignore-not-found
kubectl delete serviceaccount viewer -n learn-k8s --ignore-not-found
~~~

### Incident 5.17

**Setup:** Needs the database from Task 4.1. Run this without studying it:

~~~bash
cat > report-app.yaml <<'END'
apiVersion: apps/v1
kind: Deployment
metadata: {name: report-app, namespace: learn-k8s}
spec:
  selector: {matchLabels: {app: report-app}}
  template:
    metadata: {labels: {app: report-app}}
    spec:
      containers:
      - name: app
        image: postgres:17
        command: ["sh", "-c", "psql -h db -U postgres -c 'select 1' && sleep 36000"]
        env:
        - name: PGPASSWORD
          value: wrong-password
END
kubectl apply -f report-app.yaml
~~~

**Symptom:** The app keeps restarting. Find why it cannot use the database and fix it without changing the database.

<details><summary>Diagnosis and repair</summary>

`kubectl logs -n learn-k8s -l app=report-app --previous` shows that password authentication failed. Take the password from the Secret.

~~~bash
sed -i 's/value: wrong-password/valueFrom: {secretKeyRef: {name: db-auth, key: password}}/' report-app.yaml
kubectl apply -f report-app.yaml
kubectl rollout status deployment/report-app -n learn-k8s --timeout=120s
kubectl logs -n learn-k8s -l app=report-app
~~~
</details>

**Clean up:** remove the practice objects after you solve it.

~~~bash
kubectl delete deployment report-app -n learn-k8s --ignore-not-found
~~~

### Incident 5.18

**Setup:** Needs the database from Task 4.1. Run this without studying it:

~~~bash
cat > orders-app.yaml <<'END'
apiVersion: apps/v1
kind: Deployment
metadata: {name: orders-app, namespace: learn-k8s}
spec:
  selector: {matchLabels: {app: orders-app}}
  template:
    metadata: {labels: {app: orders-app}}
    spec:
      containers:
      - name: app
        image: postgres:17
        command: ["sh", "-c", "psql -h database -U postgres -c 'select 1' && sleep 36000"]
        env:
        - name: PGPASSWORD
          valueFrom: {secretKeyRef: {name: db-auth, key: password}}
END
kubectl apply -f orders-app.yaml
~~~

**Symptom:** The app keeps restarting. Find why it cannot use the database and fix it without changing the database.

<details><summary>Diagnosis and repair</summary>

`kubectl logs -n learn-k8s -l app=orders-app --previous` shows that host `database` cannot be resolved. `kubectl get service -n learn-k8s` shows the Service is `db`.

~~~bash
sed -i 's/-h database/-h db/' orders-app.yaml
kubectl apply -f orders-app.yaml
kubectl rollout status deployment/orders-app -n learn-k8s --timeout=120s
kubectl logs -n learn-k8s -l app=orders-app
~~~
</details>

**Clean up:** the app and database are not used again. Deleting the claim erases the data.

~~~bash
kubectl delete deployment orders-app -n learn-k8s --ignore-not-found
kubectl delete statefulset,service db -n learn-k8s --ignore-not-found
kubectl delete secret db-auth -n learn-k8s --ignore-not-found
kubectl delete pvc data-db-0 -n learn-k8s --ignore-not-found
~~~

## Part 6 — Package with Helm

Do this after Parts 1–5. It uses its own namespace, `learn-helm`, so it does not disturb your other objects. Helm runs on your laptop as a command-line tool.

### Task 6.1 — Turn an app into a chart

**Do:** Write a chart `web-chart` with a Deployment (`nginx:1.27-alpine`) and a Service. Make replica count and image tag configurable. Check the rendered YAML, then install it as release `web` in namespace `learn-helm`.

**Check:** `helm list` shows `web` as deployed and two Pods are Ready.

<details><summary>Example</summary>

~~~bash
mkdir -p web-chart/templates
cat > web-chart/Chart.yaml <<'END'
apiVersion: v2
name: web-chart
version: 0.1.0
END
cat > web-chart/values.yaml <<'END'
replicas: 2
tag: 1.27-alpine
END
cat > web-chart/templates/app.yaml <<'END'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ .Release.Name }}
spec:
  replicas: {{ .Values.replicas }}
  selector:
    matchLabels: {app: {{ .Release.Name }}}
  template:
    metadata:
      labels: {app: {{ .Release.Name }}}
    spec:
      containers:
      - name: web
        image: "nginx:{{ .Values.tag }}"
        readinessProbe:
          httpGet: {path: /, port: 80}
---
apiVersion: v1
kind: Service
metadata:
  name: {{ .Release.Name }}
spec:
  selector: {app: {{ .Release.Name }}}
  ports:
  - port: 80
END
helm lint web-chart
helm template web web-chart
helm install web web-chart -n learn-helm --create-namespace --wait
helm list -n learn-helm
kubectl get pods,service -n learn-helm
~~~
</details>

### Task 6.2 — Upgrade and roll back

**Do:** Using a file `values-prod.yaml`, upgrade to three replicas. Read the release history, then return to revision 1.

**Check:** Replicas go to three and back to two, and the history records the rollback as a new revision.

<details><summary>Example</summary>

~~~bash
echo 'replicas: 3' > values-prod.yaml
helm upgrade web web-chart -n learn-helm -f values-prod.yaml --wait
helm get values web -n learn-helm
helm history web -n learn-helm
helm rollback web 1 -n learn-helm --wait
helm history web -n learn-helm
kubectl get deployment web -n learn-helm
~~~
</details>

### Incident 6.3

**Setup:**

~~~bash
helm upgrade web web-chart -n learn-helm --set tag=no-such-tag --wait --timeout 60s
~~~

**Symptom:** The upgrade fails. Find the reason and return the release to a working state.

<details><summary>Diagnosis and repair</summary>

The new Pod cannot pull its image. Old Pods keep serving during the rolling update.

~~~bash
helm history web -n learn-helm
kubectl get pods -n learn-helm
kubectl describe pod -n learn-helm -l app=web
helm rollback web -n learn-helm --wait
~~~
</details>

### Cleanup for Part 6

~~~bash
helm uninstall web -n learn-helm
kubectl delete namespace learn-helm
~~~

### Final cleanup

~~~bash
kind delete cluster --name k8s-labs
~~~
