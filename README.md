# Umami on Dokku

This repository contains all the information needed to self-host an [Umami](https://umami.is) v3 instance on Dokku.

## Requirements

- Dokku 0.38.31 (cannot guarantee this works on older versions of Dokku)

## Installation

### Create the Dokku app

On your Dokku host, create an app for Umami

```bash
dokku apps:create umami
```

Make `main` the deploy branch

```bash
dokku git:set umami deploy-branch main
```

### Set up Postgres

Ensure that the Postgres plugin is installed

```bash
sudo dokku plugin:install https://github.com/dokku/dokku-postgres.git postgres
```

Create a Postgres service and link it to your Umami app. This sets `DATABASE_URL`.

```bash
dokku postgres:create umami-postgres
dokku postgres:link umami-postgres umami
```

### Configure Umami

Set a random secret

```bash
dokku config:set --no-restart umami APP_SECRET=$(openssl rand -hex 32)
```

Optionally, disable telemetry and set a key for encrypting two-factor auth secrets

```bash
dokku config:set --no-restart umami DISABLE_TELEMETRY=1 TWO_FACTOR_ENCRYPTION_KEY=$(openssl rand -hex 32)
```

Refer to the [Umami environment variables documentation](https://umami.is/docs/environment-variables) for other variables you can set.

### Configure ports

Umami listens on port 3000. Configure Dokku to forward requests from port 80 and 443 to Umami.

```bash
dokku ports:set umami http:80:3000 https:443:3000
```

### Configure domains and HTTPS/SSL

```bash
# Replace `umami.dokku.me` with your domain
dokku domains:set umami umami.dokku.me
```

Set up HTTPS/SSL with your preferred method, e.g. the [LetsEncrypt plugin](https://github.com/dokku/dokku-letsencrypt) or `dokku certs:add` with a Cloudflare Origin certificate.

### Deploy Umami to Dokku

Clone this repository to your local machine

```bash
git clone https://github.com/b-ggs/dokku-umami.git
cd dokku-umami
```

Add a new remote to the git repository pointing to your Dokku host

```bash
# Replace `dokku.me` with your Dokku host's domain or IP address
git remote add dokku dokku@dokku.me:umami
```

Push to your new `dokku` remote to start deploying Umami

```bash
git push dokku main
```

Database migrations run automatically on container start.

### Start using Umami!

Go to the address you've set for your Umami app and log in with the default credentials `admin` / `umami`. **Change the password immediately.**

## References

- [Umami installation documentation](https://umami.is/docs/install)
- [Umami environment variables](https://umami.is/docs/environment-variables)
