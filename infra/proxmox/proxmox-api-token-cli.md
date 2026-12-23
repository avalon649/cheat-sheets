# Proxmox API Token (CLI)

Create a read-only Proxmox API token from the command line, and undo it again. The [Homepage](https://gethomepage.dev) dashboard is used as the example here; for another app, replace `homepage` with its name. For the Web UI steps, see [Proxmox API Authentication](proxmox-api.md).

Run the `pveum` commands as root on the Proxmox host. In a cluster, run them on one node only. For standalone hosts, repeat them on each one; every host gives you a different secret.

> Keep the single quotes around `'homepage@pve!homepage'`, because the shell can treat `!` as history expansion.

## Create the token

1. Create a dedicated user. It needs no password, since it is only used through the token:

```sh
pveum user add homepage@pve --comment "Homepage dashboard (read-only)"
```

2. Give the user read-only access:

```sh
pveum acl modify / --users homepage@pve --roles PVEAuditor
```

3. Create the token. The secret is shown **only once**, so copy it now:

```sh
pveum user token add homepage@pve homepage --privsep 1
```

4. Give the token read-only access too:

```sh
pveum acl modify / --tokens 'homepage@pve!homepage' --roles PVEAuditor
```

Steps 2 and 4 are both needed. With privilege separation on, a token only gets permissions that both the token and its user have.

## Check the token

Show the token's effective permissions:

```sh
pveum user token permissions homepage@pve homepage
```

Test it against the API. `read` keeps the secret out of the shell history:

```sh
read -rs SECRET
curl -k -H "Authorization: PVEAPIToken=homepage@pve"'!'"homepage=$SECRET" \
  https://localhost:8006/api2/json/cluster/resources
unset SECRET
```

The output should list your nodes and VMs. An empty `data` list usually means that one of the permissions is missing.

## Example: use the token in Homepage

Add the widget to `services.yaml`:

```yaml
- Infrastructure:
    - Proxmox:
        href: https://your-proxmox-url:8006
        widget:
          type: proxmox
          url: https://your-proxmox-url:8006
          username: homepage@pve!homepage
          password: "{{HOMEPAGE_VAR_PROXMOX_SECRET}}"
          node: pve # optional, leave out for the cluster average
```

Set `HOMEPAGE_VAR_PROXMOX_SECRET` as an environment variable on the Homepage container, so the secret stays out of Git.

## Replace a lost or leaked secret

A secret cannot be shown again. Delete the token, then repeat steps 3 and 4:

```sh
pveum user token delete homepage@pve homepage
```

## Undo everything

1. Remove the token from the app that uses it. For Homepage, that is the widget in `services.yaml` and the `HOMEPAGE_VAR_PROXMOX_SECRET` variable on the container.

2. Remove the permissions, the token and the user, in this order:

```sh
pveum acl delete / --tokens 'homepage@pve!homepage' --roles PVEAuditor
pveum user token delete homepage@pve homepage
pveum acl delete / --users homepage@pve --roles PVEAuditor
pveum user delete homepage@pve
```

3. Check that nothing is left. This should print no output:

```sh
pveum user list | grep homepage
pveum acl list | grep homepage
```
