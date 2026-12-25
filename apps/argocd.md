# Argo CD
**Argo CD** is a declarative, GitOps continuous delivery tool for **[Kubernetes](kubernetes/kubernetes.md). It allows application definitions, configurations, and environments should be declarative and version controlled. Application deployment and lifecycle management should be automated, auditable, and easy to understand.

Documentation & Project Homepage: [Argo CD Docs](https://argo-cd.readthedocs.io/en/stable/)

---
## Installation

Recommended: install with the official **[Helm](../helm/helm.md)** chart, then let Argo CD manage its own install from Git ("self-managed"). The plain-manifest install (option B) is fine for a quick test cluster.

### Option A: Helm chart (self-managed)

1. Minimal `values.yaml`, with TLS terminated at **[Traefik](traefik/traefik.md)**:

```yaml
global:
  domain: argocd.example.com
crds:
  install: true
  keep: true                # a sync/uninstall never deletes the CRDs (and with them every Application)
configs:
  params:
    server.insecure: true   # argocd-server speaks plain HTTP, Traefik does TLS (= `argocd-server --insecure`)
server:
  ingress:
    enabled: false          # exposed with the Traefik IngressRoute below instead
```

2. Install the chart (pin the chart version):

```bash
helm repo add argo https://argoproj.github.io/argo-helm
helm repo update
helm search repo argo/argo-cd --versions | head     # pick a chart version
helm install argocd argo/argo-cd -n argocd --create-namespace \
  --version <chart-version> -f values.yaml
kubectl -n argocd get pods
```

3. Add a Traefik v3 IngressRoute. The second route sends gRPC (the `argocd` CLI) over h2c.

```yaml
apiVersion: traefik.io/v1alpha1          # Traefik v3 (v2 used traefik.containo.us/v1alpha1)
kind: IngressRoute
metadata:
  name: argocd-server
  namespace: argocd
spec:
  entryPoints:
    - websecure
  routes:
    - kind: Rule
      match: Host(`argocd.example.com`)
      priority: 10
      services:
        - name: argocd-server
          port: 80
    - kind: Rule
      match: Host(`argocd.example.com`) && Header(`Content-Type`, `application/grpc`)   # v3: Header(), not Headers()
      priority: 11
      services:
        - name: argocd-server
          port: 80
          scheme: h2c
  tls:
    certResolver: default
```

4. Hand the install over to Argo CD. Commit `values.yaml` (and the IngressRoute) to your GitOps repo, then apply this `Application`. It uses multiple sources: the chart from the Helm repo, plus `values.yaml` and extra manifests from Git.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: argocd
  namespace: argocd
spec:
  project: default
  destination:
    namespace: argocd
    server: https://kubernetes.default.svc
  sources:
    - repoURL: https://argoproj.github.io/argo-helm
      chart: argo-cd
      targetRevision: <chart-version>          # bump this in Git to upgrade
      helm:
        releaseName: argocd                    # must match the `helm install` name
        valueFiles:
          - $values/argocd/values.yaml
    - repoURL: https://github.com/<you>/<gitops-repo>
      targetRevision: main
      ref: values                              # makes $values point at this repo
    - repoURL: https://github.com/<you>/<gitops-repo>
      targetRevision: main
      path: argocd
      directory:
        include: "ingress.yml"                 # extra manifests next to values.yaml
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - ServerSideApply=true                   # Argo CD's own CRDs are too big for client-side apply
```

Once this app is `Synced`/`Healthy`, upgrades happen by changing `targetRevision` (or `values.yaml`) in Git. Don't run `helm upgrade` against the release any more, because Argo CD will revert it.

### Option B: plain manifests (quick test)

```bash
kubectl create namespace argocd
kubectl apply -n argocd --server-side -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

To run behind Traefik, disable the internal TLS by setting `server.insecure: "true"` in the `argocd-cmd-params-cm` ConfigMap, then restart the server:

```bash
kubectl -n argocd patch cm argocd-cmd-params-cm --type merge -p '{"data":{"server.insecure":"true"}}'
kubectl -n argocd rollout restart deploy argocd-server
```

Then add the IngressRoute from step 3 above.

---
## Get the admin password

For Argo CD v1.8 and earlier, the initial password is set to the name of the server pod, for Argo CD v1.9 and later, the initial password is available from a secret named `argocd-initial-admin-secret`.

```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
```

---
## API tokens

API tokens belong to a local account with the `apiKey` capability. The built-in `admin` account doesn't have it by default, and it's better to give each tool its own account with limited access anyway.

### 1. Add an account

Add the account and its permissions to the Helm `values.yaml`, then sync. If you already have a `policy.csv`, keep its existing lines and add these to it.

```yaml
configs:
  cm:
    accounts.mytool: apiKey              # apiKey = API tokens only, no password login
  rbac:
    policy.csv: |
      p, role:mytool, applications, get, */*, allow
      p, role:mytool, projects, get, *, allow
      g, mytool, role:mytool
```

For view-only access to everything, use the built-in read-only role instead:

```yaml
configs:
  rbac:
    policy.csv: |
      g, mytool, role:readonly
```

Without Helm, set the same `accounts.mytool` key in the `argocd-cm` ConfigMap and `policy.csv` in `argocd-rbac-cm`.

### 2. Log in with the CLI

```bash
argocd login argocd.example.com --grpc-web --username admin
argocd account list
```

### 3. Generate the token

```bash
argocd account generate-token --account mytool --id mytool-1 --expires-in 2160h
```

- The token is printed only once, so save it straight away.
- Without `--expires-in`, the token never expires (`2160h` = 90 days).
- `--id` is optional, but makes the token easier to identify later.

Or in the web UI: **Settings → Accounts → (account) → Generate New**.

### 4. Test the token

`read -rs` keeps the token out of your shell history:

```bash
read -rs ARGOCD_AUTH_TOKEN && export ARGOCD_AUTH_TOKEN   # paste the token, press Enter
curl -s -H "Authorization: Bearer $ARGOCD_AUTH_TOKEN" \
  "https://argocd.example.com/api/v1/applications?fields=items.metadata.name"
```

The `argocd` CLI also uses `ARGOCD_AUTH_TOKEN`. Unset it when you're done, or the CLI keeps using the token:

```bash
argocd app list --server argocd.example.com --grpc-web
unset ARGOCD_AUTH_TOKEN
```

### List or revoke tokens

```bash
argocd account get --account mytool
argocd account delete-token --account mytool <token-id>
```

---
## Configuration

### Add private GitHub Repositories

1. Create a github token: https://github.com/settings/tokens

2. Add new repository in ArgoCD via **[kubectl](kubernetes/kubectl) or the GUI

```yaml
apiVersion: v1  
kind: Secret  
metadata:  
  name: repo-private-1
  labels:  
    argocd.argoproj.io/secret-type: repository  
stringData:  
  url: https://github.com/xcad2k/private-repo 
  password: <github-token> 
  username: not-used
```

3. Verify new repository is connected

---

### Declarative Application and ApplicationSet

Apart from using the WebUI to add managed apps to ArgoCD, you can configure `Application`
and `ApplicationSet` resources. This enables you to define not only ArgoCD and your apps
as code, but also the definition which application you want to manage.
With apps defined as YAML via an `Application`, you can e.g. deploy the app within a CI/CD
pipeline that deploys your Argo instance.

There are two types of resources. `Application` and `ApplicationSet`. The main difference is,
that you can specify so called inline generators which allow you to template your Application
definition. If you manage multiple clusters with ArgoCD and you want to get an `Application`
deployed with cluster specific parameters you want to use an `ApplicationSet`.

Below, you find an example for an `Application` and an `ApplicationSet`.

**Application:**

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: guestbook
  namespace: argocd
spec:
  destination:
    namespace: default
    server: 'https://kubernetes.default.svc'
  source:
    path: kustomize-guestbook
    repoURL: 'https://github.com/argoproj/argocd-example-apps'
    targetRevision: HEAD
  project: default
  syncPolicy:
    automated:
      prune: false
      selfHeal: false
```

**ApplicationSet:**

```yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: guestbook
  namespace: argocd
spec:
  generators:
  - clusters: {} # This is a generator, specifically, a cluster generator.
  template: 
    # This is a template Argo CD Application, but with support for parameter substitution.
    metadata:
      name: '{{name}}-guestbook'
    spec:
      project: "default"
      source:
        repoURL: https://github.com/argoproj/argocd-example-apps/
        targetRevision: HEAD
        path: kustomize-guestbook
      destination:
        server: '{{server}}'
        namespace: default
```

## Further information

More examples and tutorials regarding ArgoCD can be found in the link list below:

- Basic tutorial for installation and configuration: [Let loose the squid - Deploy ArgoCD the declarative way](https://thedatabaseme.de/2022/06/05/let-loose-the-squid-deploy-argocd-the-declarative-way/)
- Writing ArgoCD Plugins: [ArgoCD Custom Plugins](https://dev.to/tylerauerbeck/argocd-custom-plugins-creating-a-custom-plugin-to-process-openshift-templates-4p5m)