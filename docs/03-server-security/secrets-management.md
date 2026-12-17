# Secrets Management

## Purpose

Store and use credentials such as database passwords, API tokens, signing keys, and private certificates without exposing them in source control or logs.

## What is a secret?

Examples include:

- Database connection passwords.
- JWT signing keys.
- Payment-provider API keys.
- OAuth client secrets.
- SMTP credentials.
- Private TLS keys.
- Cloud access tokens.

A secret is not made safe simply by naming a file `.env`.

## Rules

1. Never commit real secrets to Git.
2. Never paste secrets into public issues, pull requests, screenshots, or logs.
3. Use different credentials for development, staging, and production.
4. Grant each credential the minimum required permissions.
5. Rotate credentials after suspected exposure.
6. Restrict who and what can read production secrets.
7. Keep backups of secret material only in approved, encrypted, access-controlled storage.
8. Prefer a dedicated secrets manager for larger or multi-server environments.

## Step 1 — Keep environment files out of Git

A project `.gitignore` should exclude environment files while allowing a safe example:

```gitignore
.env
.env.*
!.env.example
```

Check repository status:

```bash
git status --short
```

This is a preventive rule, not a guarantee. A secret may already be tracked or committed.

## Step 2 — Create a safe example file

In an application repository, provide `.env.example` with variable names and clearly fake placeholders only:

```dotenv
NODE_ENV=production
PORT=3000
DATABASE_URL=replace-with-your-secret-value
JWT_SECRET=replace-with-a-long-random-secret
```

Do not use a real production URL or credential in the example.

## Step 3 — Restrict access to a server-side environment file

If your deployment temporarily uses a file-based environment configuration, place it outside the public web root and restrict ownership and permissions.

Example only:

```bash
sudo install -o deploy -g deploy -m 600 /dev/null /home/deploy/app.env
```

This creates an empty file owned by `deploy` with owner read/write permissions. Adjust the account and path to match the service design.

Edit it using a secure method:

```bash
sudoedit /home/deploy/app.env
```

Do not put actual secret values in shell command arguments because they may be retained in shell history or exposed through process inspection.

## Step 4 — Understand service access

A service can only read a secret if its runtime identity and service configuration allow it. Avoid making secret files world-readable or placing them in directories served by Nginx.

For systemd services, consider supported environment-file or credential mechanisms and their access-control implications. Validate the service configuration and test that unauthorized users cannot read the secret.

## Step 5 — Rotate exposed secrets

If a secret is committed or otherwise exposed:

1. Revoke or rotate it at the issuing provider.
2. Update the production service using a controlled deployment.
3. Verify the old credential no longer works where appropriate.
4. Review access logs for suspicious use.
5. Remove the secret from current source files.
6. Assess Git history, forks, caches, CI logs, and backups; deleting the latest file does not erase prior exposure.

## Production recommendations

For larger deployments, use a dedicated secret-management solution with access policies, audit logs, rotation support, and secure delivery to workloads. Do not build a home-grown secrets platform from ad hoc shell scripts.

## Verification checklist

- [ ] No real secrets exist in the repository.
- [ ] `.env.example` contains only fake placeholders.
- [ ] Production secrets are outside the public web root.
- [ ] File permissions and ownership are restrictive.
- [ ] Only the required service identity can read each secret.
- [ ] Rotation procedure is documented.
