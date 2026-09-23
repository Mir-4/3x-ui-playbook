# Inventory

This playbook is intended for one personal VPS.

Create your local inventory from the example if you do not already have one:

```bash
cp -n inventories/hosts.example.yml inventories/hosts.yml
```

Edit `inventories/hosts.yml` with your server address and SSH settings. Git
ignores this file. Keep deployment values in an encrypted variables file:

```bash
ansible-vault create group_vars/webservers/vault.yaml
```

Minimum vaulted values:

```yaml
xui_panel_domain: "panel.example.com"
xui_reality_domain: "cdn.example.com"
certbot_email: "admin@example.com"

```

For an existing deployment, preserve its ports and paths in the vault when they
differ from the repository defaults. The playbook reuses REALITY keys from
`/etc/x-ui/ansible-managed-secrets.json`; you do not need to copy them locally.

Run:

```bash
ansible-playbook -i inventories/hosts.yml playbook.yaml --ask-vault-pass
```

If you store the Vault password in a local file, use:

```bash
ansible-playbook -i inventories/hosts.yml playbook.yaml \
  --vault-password-file vault-password-file
```

Keep `vault-password-file` readable only by your user with `chmod 600`.
The local inventory, `group_vars/webservers/vault.yaml`, `vault-password-file`,
and `secrets/` are ignored by Git. Back them up privately. Publish only the
example inventory; do not force-add deployment files or recovery backups.
