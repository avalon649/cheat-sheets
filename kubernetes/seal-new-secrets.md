# Seal a new Kubernetes secret with Sealed Secrets (kubeseal)

Replace `myapp` with your app. If your controller has another name or namespace, find it with:

```bash
kubectl get svc -A | grep sealed-secrets
```

## 1. Write `secret.yml`

Fill in the real values. **Never commit this file.**

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: myapp-env
  namespace: myapp       # must match the app's namespace
type: Opaque
stringData:              # plain text, no base64 needed
  API_KEY: "your-secret"
```

## 2. Protect it and make sure Git ignores it

The second command must print `secret.yml`. If it prints nothing, add the file to `.gitignore` first.

```bash
chmod 600 secret.yml
git check-ignore secret.yml
```

## 3. Seal it

```bash
kubeseal --controller-name sealed-secrets-controller \
  --controller-namespace sealed-secrets \
  --format yaml < secret.yml > myapp-env-sealed.yaml
```

## 4. Check that the cluster can decrypt it

```bash
kubeseal --controller-name sealed-secrets-controller \
  --controller-namespace sealed-secrets \
  --validate < myapp-env-sealed.yaml && echo OK
```

## 5. Commit only the sealed file

```bash
git add myapp-env-sealed.yaml
git commit -m "myapp: add sealed secret"
git push
```

Without GitOps, apply it yourself:

```bash
kubectl apply -f myapp-env-sealed.yaml
```

## 6. Restart the app so it loads the new values

```bash
kubectl -n myapp rollout restart deployment myapp
```

## Seal only one secret from a file that holds several

Needs Python with PyYAML.

```bash
python3 -c 'import yaml; print(yaml.safe_dump(next(d for d in yaml.safe_load_all(open("secret.yml")) if d and d["metadata"]["name"]=="myapp-env")))' \
  | kubeseal --controller-name sealed-secrets-controller \
      --controller-namespace sealed-secrets \
      --format yaml > myapp-env-sealed.yaml
```

### Without Python

Picks the secret by its position in the file, using `awk`. `tr` removes Windows line endings first.

```bash
tr -d '\r' < secret.yml | awk '/^---[ \t]*$/{n++;next} n==1' \
  | kubeseal --controller-name sealed-secrets-controller \
      --controller-namespace sealed-secrets --format yaml > homepage-env-sealed.yaml
```

`n==1` takes the secret after the first `---` line, `n==2` the one after the second, and so on. If the file doesn't start with `---`, use `n==0` for the first secret.

## Good to know

- To change a value, edit `secret.yml` and seal it again. The sealed file is replaced as a whole, so keep every key in `secret.yml`.
- A sealed secret only works for its own name and namespace. Seal it again if you rename or move it.
- Keep `secret.yml` somewhere safe. The sealed file can't be turned back into plain text without the cluster's private key.
