# gitea_deployment

Self-hosted Gitea with PostgreSQL on AWS, deployed end to end from code: Terraform creates the server, Ansible configures it, GitHub Actions redeploys on every push.

## How it works

1. **Terraform** creates an EC2 instance (t3.small, il-central-1) with an Elastic IP, a key pair and a security group.
2. **Ansible** configures the server in roles: `common` (packages) → `docker` → `nginx` (reverse proxy, port 80 → Gitea on 3000) → `gitea` (Docker Compose with Gitea + PostgreSQL) → `scripts`.
3. **Health check:** a cron job runs every 5 minutes, restarts the containers if Gitea is down, and logs to `/var/log/health_check.log`.
4. **CI/CD:** a push to `demo` runs the Ansible playbook against the server from GitHub Actions.

## Run it

```bash
cd terraform && terraform init && terraform apply
cd ../ansible && GITEA_DB_PASSWORD=<password> ansible-playbook -i inventory.ini site.yml
```

Set the server IP in `ansible/inventory.ini`. For CI, add these repository secrets: `SSH_KEY`, `SERVER_IP`, `GITEA_DB_PASSWORD`.

## Known limitations

- SSH (22) and Gitea (3000) are open to `0.0.0.0/0`; SSH should be limited to a single IP and 3000 closed behind Nginx.
- No TLS: Nginx serves plain HTTP.

The infrastructure is torn down to avoid AWS costs; the code is kept as a reference.
