## Week 3: Container Orchestration with k3d

**Sprint 2 Kickoff**

### Overview

In this lab, you move the incident tracking application from Docker Compose into Kubernetes, running on a local k3d cluster on your team's VM. k3d creates k3s nodes as Docker containers, giving you a full Kubernetes environment without a separate cluster. You will use kompose to translate your Docker Compose file into Kubernetes manifests, identify and fix two problems in the generated output, and deploy a working application into the cluster. After completing this lab, you will have the incident tracker running in Kubernetes with fixed manifests committed to your repository, and the k3d setup added to your Ansible playbook.

### Learning Objectives

- Create a k3d cluster on your team's VM and obtain a working kubeconfig
- Translate a Docker Compose file to Kubernetes manifests using kompose
- Identify and fix insecure defaults in generated manifest output (plaintext credentials and Recreate strategy)
- Deploy a three-tier application to Kubernetes and verify all pods are healthy
- Extend the Ansible playbook with a k3d cluster setup role

### Prerequisites

- Week 2 complete: Docker Compose stack is running on your team's VM
- Docker daemon is running on your team's VM
- `kubectl`, `k3d`, and `kompose` are installed on your team's VM

### Team Port Assignments

Your Kubernetes cluster needs its own port, separate from the Docker Compose port you were assigned in Week 2, so both can run side by side. Your Kubernetes port is your Week 2 port plus 10. Use this port everywhere this lab says `<your Kubernetes port>`.

| Team Number | Docker Compose HOST_PORT (Week 2) | Kubernetes Port (Week 3) |
| ----------- | --------------------------------- | ------------------------ |
| 1           | 8081                              | 8091                     |
| 2           | 8082                              | 8092                     |
| 3           | 8083                              | 8093                     |
| 4           | 8084                              | 8094                     |
| 5           | 8085                              | 8095                     |
| 6           | 8086                              | 8096                     |
| 7           | 8087                              | 8097                     |

### Pulling This Week's Starter Content Into Your Team Repo

This repo (`inet4031-week03`) is instructor-provided starter/reference content for Week 3, not something you clone standalone. Pull only what you need into your team's single repo. The System Admin leads this step.

```bash
git clone https://github.com/INET4031-Labs/inet4031-week03.git temp-week03
rm -rf temp-week03/.git
mkdir -p manifests scripts
cp temp-week03/manifests/README.md temp-week03/manifests/MANIFESTS-CHECKLIST.md manifests/
cp -r temp-week03/docs/. docs/
cp -r temp-week03/scripts/. scripts/
rm -rf temp-week03
```

> **Why remove `temp-week03/.git` before copying anything in?** If you skip that step, you'd end up with a second, independent Git repository nested inside your team's repository. Git would track your team repo but ignore everything inside `temp-week03`, so none of the starter files would actually show up when you check `git status`.

`manifests/` is one of the shared root-level folders (like `ansible/`) rather than a `week-N/` folder, because Week 7 will come back and extend the same manifests. `docs/` merges into your root-level `docs/` folder. You will run `kompose convert` yourself and write the actual Deployment/Secret YAML in this session — none of that is provided.

### Sprint Review: Sprint 1

**Step 1.** Open your team's GitHub project board. Move all completed Sprint 1 items to Done. For any incomplete items, add a one-sentence note explaining what was not finished.

**Step 2.** As a team, fill out the What Went Well, What Could Be Better, and What We'll Do Differently Next Sprint sections of `docs/sprint-1-retrospective.md`. The Scrum Master facilitates and records the Team Contributions table. Copy your answers into the Google Doc under "Sprint 1 Close."

- What did you contribute to Sprint 1?
- What is the most important thing the team shipped?
- What would you do differently if Sprint 1 started again?

**Step 3.** Run the VM state checkpoint.

```bash
docker ps
docker compose -f week-2/docker-compose.yml ps
git log --oneline -5
```

Paste the output into your Google Doc under "Sprint 2 Kickoff -- Environment State."

### Sprint 2 Kickoff

**Step 4.** Assign Sprint 2 roles from your rotation schedule. Record the assignments.

**Step 5.** Create a Sprint 2 milestone on your GitHub project board. Add Week 3 deliverable items as issues before proceeding. The deliverables are listed at the bottom of the Wiki page.

### Sprint 2 Context

The Scrum Master owns the sprint board and keeps it updated. Pull tickets as you work. Coordinate so each role contributes to its section. **No single team member should complete the entire lab.**

- **System Admin:** leads Part 1 (k3d cluster creation) and Part 4 Ansible addition
- **Developers:** run the kompose translation and fix the generated manifests in Part 2, then deploy and verify the application in Part 3
- **QA:** runs all validation checks, is the final approver before deliverables are marked Done
- **Scrum Master:** leads the Sprint Review and Sprint 2 Kickoff (Steps 1–5), keeps the board current, resolves blockers, participates in at least one Part

---

**SCRUM MASTERS:** As your team works through this week's lab, take a look in your `docs/` folder to locate the `sprint-2-retrospective.md` file. Keep in mind what questions are being asked in the document and write down observations and answers as you go.

### Part 1: Create a k3d Cluster

> **Background:** k3d is a wrapper that runs k3s (a lightweight Kubernetes distribution) inside Docker containers. When you create a k3d cluster on your team's VM, k3d launches Docker containers that act as k3s nodes. Your VM's Docker daemon manages those node containers. This gives you a real Kubernetes API server and full `kubectl` access without needing separate machines or a cloud environment.

**Step 6.** Confirm k3d and kubectl are available on your team's VM.

```bash
k3d version
kubectl version --client
```

You should see version output starting with `k3d version` for k3d, and a `Client Version` line for kubectl. If either command is not found, check with the professor or TA before continuing.

**Step 7.** Create a k3d cluster. It uses its own host port (your Kubernetes port from the Team Port Assignments table), separate from your Docker Compose port, so both can run side by side without conflict. Replace `<your Kubernetes port>` and `<your team number>` below.

```bash
k3d cluster create <team-[your team number]> --agents 2 --port "<your Kubernetes port>:80@loadbalancer" --k3s-arg "--disable=traefik@server:0" --subnet 100.97.<your team number>.0/24
```
> k3s ships with Traefik pre-installed as its default ingress controller, and Traefik claims host port 80 on every cluster node via its own LoadBalancer Service. Later in this lab you'll expose your own nginx Service as a LoadBalancer on port 80 too. With Traefik still enabled, there's no free port left on any node for your Service to bind to, and it will sit stuck in Pending forever while your traffic silently gets swallowed by Traefik instead (returning a generic 404 page not found). Disabling Traefik at cluster creation avoids this collision entirely.

> **Why `--subnet`?** By default, Docker gives the k3d nodes addresses in a private range that the university VM's firewall treats as campus traffic and blocks from reaching the internet. Without internet access, the nodes can't download the images Kubernetes needs, and every pod gets stuck in `ContainerCreating`. `--subnet` puts the cluster on a range the firewall doesn't block. Each team uses its own team number so no two clusters share a range.

This takes one to two minutes. k3d creates three containers on your team's VM: one server node and two agent nodes.

**Step 8.** Verify all cluster nodes are ready.

```bash
kubectl get nodes
```

Expected output: three rows, all with `Ready` in the STATUS column.

```
NAME                  STATUS   ROLES                  AGE   VERSION
k3d-myapp-server-0    Ready    control-plane,master   2m    v1.x.x
k3d-myapp-agent-0     Ready    <none>                 2m    v1.x.x
k3d-myapp-agent-1     Ready    <none>                 2m    v1.x.x
```

If any node is `NotReady` after two minutes, run `kubectl describe node <node-name>` to see the error.

**Discussion (add to Google Doc):** k3d runs k3s nodes as Docker containers on your team's VM. What resource does this create competition for? What would you check first if the cluster nodes became `NotReady` unexpectedly? Your k3d cluster runs on your team's VM - what happens to the cluster if the VM restarts? Is this acceptable for this class? Would it be acceptable in production?

---

### Part 2: Translate Docker Compose to Kubernetes Manifests

> **Background:** kompose converts a Docker Compose file into Kubernetes YAML manifests. However, kompose generates output based on what it sees in the Compose file, carrying forward any problems present there. Two problems appear in almost every kompose output and must be fixed before the manifests are applied: plaintext environment variables and the Recreate deployment strategy.

**Step 9.** Confirm kompose is available on your team's VM.

```bash
kompose version
```

You should see a version number. If the command is not found, check with the professor or TA before continuing.

**Step 10.** Create a `manifests/` directory and run kompose against the Week 2 Docker Compose file.

Before converting, db and flask in week-2/docker-compose.yml need an expose: entry. Without it, kompose won't generate a Kubernetes Service for them. Without a Service, pods in the cluster can't resolve flask or db by name (that DNS resolution only comes from a Service, not a Deployment alone). Since nginx talks to flask:5000 and Flask talks to db:5432, skipping this will work fine locally with Docker Compose but silently break once you actually deploy to the cluster.

Add these to `week-2/docker-compose.yml`:
```yaml
  db:
    ...
    expose:
      - "5432"
  flask:
    ...
    expose:
      - "5000"
```

> **Why `expose:` and not `ports:`?** `expose:` tells kompose which port each service listens on without publishing that port on the VM. A `ports:` entry like `"5000:5000"` would claim port 5000 on the shared VM, so only one team's Docker Compose stack could start at a time.

Then generate the manifests:

```bash
mkdir -p manifests
cd manifests
kompose convert -f ../week-2/docker-compose.yml
```

You should see eight files created: a Deployment and Service for each of db, flask, and nginx, plus a PersistentVolumeClaim for db-data and a ConfigMap for the nginx config. If you only see three or four files (missing Services for db/flask), double check the expose: entries above were added before you ran kompose convert.

**Step 10a.** Confirm the labels kompose generated. By default, kompose labels every Deployment/Service (and the Pod template's matchLabels/selector) with io.kompose.service: , not app: . Later weeks assume app:-based labels: Week 4's OpenTofu kubernetes_deployment/kubernetes_service resources and Week 7's NetworkPolicies both select pods using app: flask, app: db, and app: nginx. If you leave the kompose defaults in place, those later selectors will silently fail to match your pods.

```bash
cd ..
grep -rl "io.kompose.service" manifests/
```

For every file that matches, replace the io.kompose.service label key with app — this one command does it everywhere at once (metadata.labels, spec.selector/spec.selector.matchLabels, and the Pod template's labels), across every generated file, regardless of what your services happen to be named:

```bash
sed -i 's/io\.kompose\.service:/app:/g' manifests/*.yaml
```

Verify no io.kompose.service labels remain anywhere in manifests/:
```bash
grep -r "io.kompose.service" manifests/ || echo "No io.kompose.service labels remaining"
```

**Step 11.** Before applying anything, examine the generated Deployments for your Flask and Postgres services.

```bash
cat manifests/flask-deployment.yaml
cat manifests/db-deployment.yaml
```

Find two problems:

1. **Plaintext credentials**: Look for `env:` blocks containing `POSTGRES_USER`, `POSTGRES_PASSWORD`, or `DATABASE_URL` with literal values. If present in plain text, they are visible to anyone who can read the manifest.

2. **Recreate strategy**: Look for `strategy: type: Recreate`. This takes the service offline completely before starting the new version during a rollout.

**Take a screenshot showing both issues. Add it to your team's Google Doc.**

**Discussion (add to Google Doc):** kompose translated your Compose file literally. If your Compose file had problems, they appear in the Kubernetes output unchanged. What does this tell you about treating automatically generated infrastructure code as production-ready without review? What assumptions did kompose make that were wrong, and why doesn't a translation tool automatically correct these?

**Step 12.** Fix Problem 1: Move plaintext credentials to a Kubernetes Secret. Create `manifests/flask-secret.yaml`.

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: flask-credentials
  namespace: default
type: Opaque
stringData:
  POSTGRES_USER: appuser
  POSTGRES_PASSWORD: changeme
  DATABASE_URL: postgresql://appuser:changeme@db:5432/statustracker
```

> **Note:** Kubernetes Secrets are base64-encoded but not encrypted at rest by default. In production, credentials come from a secrets manager. You will improve on this in Week 7.

**Step 13.** Update the Flask Deployment to use the Secret instead of inline environment variables. Find the `env:` block in `flask-deployment.yaml` and replace it with:

```yaml
        envFrom:
          - secretRef:
              name: flask-credentials
```

Remove any inline `env:` entries that reference database credentials.

**Step 14.** Apply the same fix to the PostgreSQL Deployment: create a separate Secret in a new file called `db-secret.yaml` with:
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-credentials
  namespace: default
type: Opaque
stringData:
  POSTGRES_DB: statustracker
  POSTGRES_USER: appuser
  POSTGRES_PASSWORD: changeme
  DATABASE_URL: postgresql://appuser:changeme@db:5432/statustracker
```

Then update `db-deployment.yaml` to use `envFrom`.

**Step 15.** Fix Problem 2: Change the deployment strategy. Open `db-deployment.yaml` and change:

```yaml
  strategy:
    type: Recreate
```

to:

```yaml
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
```

**Step 15a**. Fix the placeholder image reference. kompose couldn't build your Flask image, it just wrote a guess (image: flask) into flask-deployment.yaml. Point it at the image you actually built with docker compose build, and import that image into the k3d cluster's nodes (they run as separate containers and don't share your host's Docker image cache):
```bash
k3d image import week-2-flask:latest -c <team-[your team number]>
```

Then edit manifests/flask-deployment.yaml, change:
```yaml
          image: flask
```

to:
```yaml
          image: week-2-flask:latest
          imagePullPolicy: IfNotPresent
```

**Step 15b.** Fix two more issues kompose's translation introduced that will otherwise block traffic and crash-loop the database pod.

Expose nginx correctly. kompose always generates ClusterIP Services, which are only reachable from inside the cluster. Your k3d --port "<your Kubernetes port>:80@loadbalancer" mapping expects a LoadBalancer-type Service listening on port 80 to actually receive that traffic. Edit manifests/nginx-service.yaml, changing the following (kompose may show your team's Docker Compose port here instead of `8080`):

```yaml
spec:
  type: ClusterIP
  ports:
    - port: 8080
```
to:
```yaml
spec:
  type: LoadBalancer
  ports:
    - port: 80
      targetPort: 80
```

Fix the **Postgres liveness probe**. Look at manifests/db-deployment.yaml's livenessProbe. kompose translated your Compose CMD-SHELL healthcheck incorrectly, producing a single string instead of separate arguments:
```yaml
          livenessProbe:
            exec:
              command:
                - pg_isready -U appuser
```

Kubernetes `exec` probes don't run a shell, so it tries to execute a binary literally named pg_isready -U appuser, which doesn't exist, and the probe errors out repeatedly. Split it into separate array items:
```yaml
          livenessProbe:
            exec:
              command:
                - pg_isready
                - -U
                - appuser
```

**Step 15c.** Add in two additional Manifest files that weren't automatically generated by the kompose commands.

Two files may be missing from your manifests folder that weren't automatically generated alongside your other manifests. Take a look through the files that were generated and see if two files were generated: `flask-service.yaml` and `flask-deployment.yaml`.

flask-service.yaml:
```yaml
apiVersion: v1
kind: Service
metadata:
  annotations:
    kompose.cmd: kompose convert -f ../week-2/docker-compose.yml
    kompose.version: 1.38.0 (a8f5d1cbd)
  labels:
    app: flask
  name: flask
spec:
  ports:
    - name: "5000"
      port: 5000
      targetPort: 5000
  selector:
    app: flask
```

flask-deployment.yaml:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  annotations:
    kompose.cmd: kompose convert -f ../week-2/docker-compose.yml
    kompose.version: 1.38.0 (a8f5d1cbd)
  labels:
    app: flask
  name: flask
spec:
  replicas: 1
  selector:
    matchLabels:
      app: flask
  template:
    metadata:
      annotations:
        kompose.cmd: kompose convert -f ../week-2/docker-compose.yml
        kompose.version: 1.38.0 (a8f5d1cbd)
      labels:
        app: flask
    spec:
      containers:
        - envFrom:
            - secretRef:
                name: flask-credentials
          image: week-2-flask:latest
          imagePullPolicy: IfNotPresent
          livenessProbe:
            exec:
              command:
                - curl
                - -f
                - http://localhost:5000/health
            failureThreshold: 3
            periodSeconds: 10
            timeoutSeconds: 5
          name: flask
          ports:
            - containerPort: 5000
              protocol: TCP
      restartPolicy: Always
```

**Discussion (add to Google Doc):** RollingUpdate replaces pods gradually, keeping the old version running until the new one is healthy. In what production scenario would you intentionally choose Recreate over RollingUpdate, even knowing it causes downtime? You moved secrets from a `.env` file to Kubernetes Secrets. Kubernetes Secrets are base64-encoded by default, not encrypted. What does this mean for your security posture, and what would a production team do differently?

---

### Part 3: Deploy and Verify

**Step 16.** Apply the Secret manifests first.

```bash
kubectl apply -f manifests/flask-secret.yaml
kubectl apply -f manifests/db-secret.yaml
```

**Step 17.** Apply all remaining manifests.

```bash
kubectl apply -f manifests/
```

**Step 18.** Watch the pods come up.

```bash
kubectl get pods --watch
```

Wait until all pods show `Running`. Press `Ctrl+C` once they are stable.

**Take a screenshot of `kubectl get pods` showing all pods Running. Add it to your team's Google Doc.**

**Step 19.** Test the application through the LoadBalancer. **Use your team's Kubernetes port from the Team Port Assignments table.**

```bash
curl http://localhost:<your Kubernetes port>/health
```

Expected: a JSON response indicating the service is up.

**Step 20.** Demonstrate a rolling update by scaling the Flask Deployment.

```bash
kubectl scale deployment flask --replicas=2
kubectl get pods --watch
```

Watch the second pod come up without the first one going down. Press `Ctrl+C` when both pods are running.

**Take a screenshot of the rolling update in progress showing two Flask pods. Add it to your team's Google Doc.**

**Discussion (add to Google Doc):** If the PostgreSQL pod crashes, Kubernetes restarts it automatically. What does Kubernetes NOT recover automatically? What would a production team add to make PostgreSQL data safe?

---

### Part 4: Ansible Update

**Step 21.** Create the k3d-setup role in the Ansible directory.

```bash
mkdir -p ansible/roles/k3d-setup/tasks
```

**Step 22.** Create `ansible/roles/k3d-setup/tasks/main.yml`. Replace `<team-[your team number]>`, `<your Kubernetes port>` and `<your team number>` with the same values you used in Step 7.

```yaml
---
- name: Check if k3d is installed
  command: which k3d
  register: k3d_check
  failed_when: false
  changed_when: false

- name: Install k3d
  shell: curl -s https://raw.githubusercontent.com/k3d-io/k3d/main/install.sh | bash
  when: k3d_check.rc != 0

- name: Check if k3d cluster exists
  command: k3d cluster list
  register: cluster_list
  changed_when: false

- name: Create k3d cluster if not present
  command: k3d cluster create <team-[your team number]> --agents 2 --port "<your Kubernetes port>:80@loadbalancer" --k3s-arg "--disable=traefik@server:0" --subnet 100.97.<your team number>.0/24
  when: "'myapp' not in cluster_list.stdout"
```

**Step 23.** Add the k3d-setup role to `ansible/site.yml`.

```yaml
- name: Set up k3d cluster
  hosts: localhost
  connection: local
  become: yes
  environment:
    PATH: "/usr/local/bin:{{ ansible_env.PATH }}"
  roles:
    - k3d-setup
```

**Step 24.** Comment out "Deploy application stack" in the Ansible `site.yml` file.

Hover over the following and comment it out:
```yaml
# - name: Deploy application stack
#   hosts: localhost
#   connection: local
#   become: yes

#   roles:
#     - app-stack
```

Since we have our application living on a Kubernetes cluster, there isn't a need to have our application hosted through Docker.

> **Note:** Write and commit the role and playbook changes above, but **do not run** `ansible-playbook` on the lab VM. Because of how the university's lab environment is set up, running playbooks there causes problems. Writing them is still good practice, and your committed files will be reviewed.

**Step 25.** Commit all changes.

```bash
git add manifests/ ansible/ week-2/docker-compose.yml
git commit -m "feat: add k8s manifests with fixed credentials and strategy; add k3d-setup role"
git push origin main
```

---

### Storage Check

```bash
df -h
docker system df
```

> **Important:** k3d creates k3s node containers using a separate containerd image store. These images are NOT visible to `docker system df`. Running `docker system prune` will not reclaim this space. This is a distinct storage pool that grows as you pull Kubernetes-managed container images.

---

### Validation Checks

**QAs:** While you're running through the validation checks, ensure that you are checking them off in the "qa-report-2.md" file in the `docs/` directory of your repository and taking screenshots when necessary to put in your team's Google Docs.

#### Validation Check: k3d Cluster Is Running

```bash
k3d cluster list
```

Expected: one row showing myapp with SERVERS 1/1 and AGENTS 2/2 (all nodes up), for example:
```
NAME    SERVERS   AGENTS   LOADBALANCER
myapp   1/1       2/2      true
```

#### Validation Check: All Pods Running

```bash
kubectl get pods
```

Expected: all pods in `Running` state with `1/1` in READY.

#### Validation Check: Credentials Are in a Secret, Not a Deployment

```bash
kubectl get deployment flask -o jsonpath='{.spec.template.spec.containers[0].env}'
kubectl get deployment db -o jsonpath='{.spec.template.spec.containers[0].env}'
```

Expected output for both: No output or output showing only non-credential environment variables.

Also verify the Secret exists:

```bash
kubectl get secret flask-credentials
kubectl get secret db-credentials
```

#### Validation Check: RollingUpdate Strategy Applied

```bash
kubectl get deployment db -o jsonpath='{.spec.strategy.type}'
```

Expected output: `RollingUpdate`

#### Validation Check: Check Script Passes

```bash
chmod +x scripts/check-week3.sh
./scripts/check-week3.sh
```

**Take a screenshot of `./scripts/check-week3.sh` passing. Add it to your team's Google Doc.**

---

### Deliverables

- `manifests/` directory committed with all Kubernetes manifests (Deployments, Services, Secrets)
- Evidence of fixing plaintext env vars: Secret manifest present, Deployment uses `envFrom`
- Evidence of strategy change: `db-deployment.yaml` shows `RollingUpdate`
- `ansible/site.yml` updated with k3d-setup play
- `ansible/roles/k3d-setup/tasks/main.yml` committed
- `./scripts/check-week3.sh` runs clean

---

### Sprint Backlog: Preparing for Week 4

Before leaving today, the Scrum Master ensures the following tickets are open:

- Install and configure OpenTofu on your team's VM
- Write `main.tf` with Kubernetes provider and local backend
- Define Deployments and Services as OpenTofu resources
- Run `tofu plan` and `tofu apply`
- Add k3s resilience validation steps
- Add opentofu-setup role to `ansible/site.yml`
- Update Google Doc with Week 4 reflections and storage check

---