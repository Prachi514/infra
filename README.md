## Deployment guide — Terraform + Ansible

This guide documents the full steps to provision infrastructure using Terraform and deploy the project with Ansible. It consolidates the workflow notes and adds verification and troubleshooting tips. Replace placeholders like `<INSTANCE_IP>` with values from your environment.

---

## Quick contract
- Input: Terraform config in `terraform/`, Ansible playbooks in `ansible/`, SSH private key file `terra_admin_key.pem` (kept secure).
- Output: AWS instance(s) provisioned; application deployed; Nagios monitoring available at port `8090`.
- Success criteria: `terraform apply` completes, SSH to instance works, Ansible playbooks run without fatal errors, and the app + Nagios UI are reachable.

---

## Prerequisites
- Terraform installed (v0.12+ recommended).
- Ansible installed (on control machine or installed on the instance as your workflow requires).
- AWS credentials configured (env variables, profile, or IAM role).
- `terra_admin_key.pem` present locally and permission set to `600`.
- `git` available to clone repository on the instance (if required).

## 1 — Provision infrastructure (Terraform)

From the repository root (where `terraform/` lives):

```bash
cd terraform
terraform init
terraform validate
terraform plan -out=tfplan
terraform apply tfplan
```

Notes:
- Using `-out=tfplan` lets you review and apply the exact plan.
- After apply finishes, list outputs or use `terraform output -json` to automate IP extraction.

## 2 — Copy SSH key to the instance (optional)

Only do this if you have a valid reason — it's safer to provision the instance with the public key via Terraform.

```bash
chmod 600 terra_admin_key.pem
scp -i terra_admin_key.pem terra_admin_key.pem ubuntu@<INSTANCE_IP>:~/.ssh/terra_admin_key.pem
```

Security note: avoid copying private keys to remote machines when possible. If you copy it, remove it after use.

## 3 — SSH into the instance & prepare

```bash
ssh -i terra_admin_key.pem ubuntu@<INSTANCE_IP>
```

On the instance (example workflow from your notes):

```bash
git clone https://github.com/Prachi514/infra.git
cd infra
```

If the repo or paths differ, adjust accordingly.

## 4 — Install Ansible on the instance (if needed)

Your notes mention `setup-ansible.sh`. If you need Ansible installed on the instance, run:

```bash
chmod u+x setup-ansible.sh
./setup-ansible.sh
```

If you run Ansible from your control machine, skip this step and ensure the control machine has access to the hosts.

## 5 — Run the Ansible playbooks

From the folder with `inventory.ini` and playbooks:

```bash
ansible-playbook -i inventory.ini deploy.yml
ansible-playbook -i inventory.ini nagios.yml
```

If you must supply the SSH key explicitly:

```bash
ansible-playbook -i inventory.ini deploy.yml --private-key=~/path/to/terra_admin_key.pem
```

Use `-vvv` to increase verbosity when debugging.

## 6 — Verify the deployment

- Application: http://<INSTANCE_IP>
- Nagios UI: http://<INSTANCE_IP>:8090/nagios

If Nagios requires authentication, credentials are indicated at the top of `nagios.yml` in your repo (keep them secret).

## Helpful inspection & debug commands

Check connectivity and instance health:

```bash
ssh -i terra_admin_key.pem ubuntu@<INSTANCE_IP> 'hostname && uptime'
```

Tail logs (example locations):

```bash
sudo tail -n 200 /var/log/syslog
sudo tail -F /var/log/nginx/error.log
sudo journalctl -u your-service -f
```

Test Nagios endpoint from local machine:

```bash
curl -I http://<INSTANCE_IP>:8090/nagios
```

Terraform quick checks:

```bash
cd terraform
terraform show
terraform output -json
```

## Common pitfalls & fixes

- Terraform errors: validate AWS credentials, region and resource quotas; re-run `terraform plan` to inspect.
- SSH refused: confirm Security Group allows port 22 from your IP and that the public IP is correct.
- Ansible auth errors: ensure `inventory.ini` has correct `ansible_user` and `ansible_ssh_private_key_file` or pass `--private-key`.
- Services not starting: inspect logs and re-run failing tasks with `ansible-playbook -i inventory.ini deploy.yml -vvv`.

## Security best practices

- Do not copy private keys to instances unless strictly necessary.
- Provision the instance with the public key via Terraform (use `key_name` or cloud-init public keys).
- Do not commit `terra_admin_key.pem` to git.
- Restrict security group ingress to the minimum required IP ranges.

## Destroying the infra

To tear down resources created by Terraform:

```bash
cd terraform
terraform destroy
# or non-interactive
terraform destroy -auto-approve
```

## Quick checklist

```text
- [ ] Verify Terraform and AWS credentials
- [ ] terraform init && plan && apply
- [ ] Get instance IPs (terraform output)
- [ ] (Optional) scp ssh key if required
- [ ] ssh into instance and clone repo
- [ ] chmod +x setup-ansible.sh && ./setup-ansible.sh (if needed)
- [ ] ansible-playbook -i inventory.ini deploy.yml
- [ ] ansible-playbook -i inventory.ini nagios.yml
- [ ] Verify app at http://<INSTANCE_IP>
- [ ] Verify Nagios at http://<INSTANCE_IP>:8090/nagios
```

---

If you want, I can:
- Add an `inventory.ini.example` template to the repo.
- Add a small helper script to pull the Terraform public IP into the inventory automatically.

Pick one and I'll add it next.
