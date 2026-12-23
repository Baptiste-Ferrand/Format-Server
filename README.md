# Format-Server

Configuration du Raspberry Pi (`ssh.coak.fr`) avec Ansible : système, pare-feu, **k3s** et **Argo CD**.
Les applications ne sont pas ici : elles sont déployées par Argo CD depuis le dépôt
[rpi-gitops](https://github.com/Baptiste-Ferrand/rpi-gitops).

> La V1 (Docker Compose + Traefik + monitoring + Watchtower) est conservée par le tag `v1.0.0`.

## Répartition des rôles

| Outil | Responsabilité |
|---|---|
| **Ansible** (ce dépôt) | Configuration du Pi, installation de k3s et d'Argo CD, application racine GitOps |
| **Argo CD** ([rpi-gitops](https://github.com/Baptiste-Ferrand/rpi-gitops)) | Applications et leurs dépendances dans Kubernetes |

## Rôles Ansible

| Rôle | Contenu |
|---|---|
| `base` | Paquets, durcissement SSH, clés autorisées, sudo, journald, services inutiles masqués, modules noyau, redémarrage si nécessaire |
| `firewall` | nftables (IPv4 + IPv6) : seuls 22, 80 et 443 sont ouverts sur `eth0`. Table dédiée : les règles de k3s ne sont jamais effacées |
| `k3s` | k3s (version figée), Traefik intégré configuré pour Let's Encrypt (TLS challenge) et la redirection HTTP → HTTPS, kubeconfig pour `user` |
| `sealed_secrets` | Clé de chiffrement de Sealed Secrets (stockée dans le vault), installée avant le contrôleur : un Pi reconstruit relit tous les secrets chiffrés de rpi-gitops |
| `argocd` | Chart Helm Argo CD appliqué par k3s, accès `https://argocd.coak.fr`, application racine pointant vers `rpi-gitops/apps` |

Variables non secrètes : `group_vars/rpi.yml` et `roles/*/defaults/main.yml`.
Secrets : `host_vars/ssh.coak.fr.yml`, chiffré avec Ansible Vault (`acme_email`, `argocd_admin_password_bcrypt`, `sealed_secrets_tls_crt`/`sealed_secrets_tls_key`, ...).

## CI/CD (GitHub Actions)

| Événement | Workflow | Action |
|---|---|---|
| Pull Request vers `main` | `ci.yml` | yamllint, vérification de syntaxe, ansible-lint (aucun accès au Pi) |
| Lancement manuel depuis `main` | `Deploy.yml` | Exécute Ansible sur le Pi. Options : `dry_run` (`--check --diff`), `tags` (rôles à exécuter) |

La fusion sur `main` ne déploie rien : le déploiement est toujours lancé à la main
(Actions → *Ansible Deploy* → *Run workflow*).

Secrets GitHub requis :

| Secret | Contenu |
|---|---|
| `SSH_PRIVATE_KEY` | Clé privée SSH `runner` |
| `VAULT_PASSWORD` | Mot de passe Ansible Vault |
| `SSH_KNOWN_HOSTS` | Clé d'hôte du Pi, par exemple la sortie de `ssh-keyscan -t ed25519 ssh.coak.fr` |

## Exécuter depuis un PC (développement)

```bash
uv venv --python 3.13 .venv
uv pip install --python .venv/bin/python -r requirements.txt
.venv/bin/ansible-galaxy collection install -r requirements.yml
export PATH=$PWD/.venv/bin:$PATH

# Mot de passe du Vault dans un fichier hors du dépôt (chmod 600)
export ANSIBLE_VAULT_PASSWORD_FILE=~/.ansible/vault_pass.txt

ansible-playbook playbooks/site.yml --check --diff   # simulation
ansible-playbook playbooks/site.yml                  # application
ansible-playbook playbooks/site.yml --tags k3s       # un seul rôle
```

Vérifications identiques à la CI : `yamllint . && ansible-playbook playbooks/site.yml --syntax-check && ansible-lint`.

## Accès au cluster

`kubectl` est disponible sur le Pi pour `user`. Depuis un PC, sans exposer l'API Kubernetes :

```bash
ssh -L 6443:127.0.0.1:6443 user@ssh.coak.fr   # puis utiliser une copie de ~/.kube/config du Pi
```
