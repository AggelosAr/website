# App instance: provisioning and deployment

The app instance is provisioned with my own setup scripts, which live in the
private app repository (`services/_setup/`). This page describes what they do.

## The setup scripts

A small provisioning tool written in Python, doing what Ansible or a prebuilt
Docker image or AMI would otherwise do, as explicit steps:

- **Step runner.** Each step is a shell or Python command with an optional
  rollback command. Steps run in order; if one fails, the runner rolls back the
  steps before it in reverse order. Each script has a menu of step groups
  (for example `setup`, `renew_https`, `clean_up`).
- **Nginx config generator.** The main `nginx.conf` and the site's server block
  are rendered from templates plus TOML settings (domain names, log paths,
  static directory, upstream). The generator checks that every placeholder in a
  template has a value in the settings, and the other way round, before
  writing anything, and keeps a backup of the previous configuration.
- **Settings** (domain names, the contact email for Let's Encrypt, app paths)
  come from an environment file that is not committed.

## Steps

### 1. Base packages (`server_setup/installer.py`)

On a fresh Amazon Linux 2023 instance, as root:

1. Install git, add a deploy key to GitHub and clone the app repository into
   `/var/www/app/`.
2. Run the server installer:
   - installs cronie and enables `crond`
   - installs [uv](https://docs.astral.sh/uv/) (Python and dependencies)
   - installs Nginx, and certbot with its Nginx and Route 53 plugins
   - adds the settings and the uv path to the shell environment

### 2. Nginx and HTTPS (`nginx/installer.py`)

- **setup**: renders the main `nginx.conf`, creates the log and static
  directories, renders the site's server block into `sites-available/` and
  enables it, gives the `nginx` user access with ACLs, runs `nginx -t`,
  restarts Nginx, enables the certbot renewal timer and collects the static
  files.
- **renew_https**: runs certbot for the site's domains, which issues the
  Let's Encrypt certificate and adds the HTTPS lines and the HTTP → HTTPS
  redirect to the server block.
- **clean_up**: tidies the configuration certbot edited, checks it with
  `nginx -t`, restarts Nginx and collects the static files again.

### 3. Static files

A shell script runs Django's `collectstatic` and moves the result to the
directory Nginx serves (`/var/www/html/static/<app>/`), replacing the previous
files.

### 4. Gunicorn

```bash
mkdir -p /var/log/gunicorn/
uv run gunicorn django_app.wsgi:application \
  --bind 127.0.0.1:8001 \
  --daemon \
  --workers 1 \
  --worker-class sync \
  --max-requests 500 \
  --max-requests-jitter 50 \
  --timeout 60 \
  --graceful-timeout 30 \
  --access-logfile /var/log/gunicorn/access.log \
  --error-logfile /var/log/gunicorn/error.log
```

`--max-requests` with jitter restarts the worker after about 500 requests,
so slow memory growth in a long-running process cannot build up.

## Deploying a change

1. `git pull` in the app directory on the instance.
2. Collect the static files again (step 3) if templates, CSS or JS changed.
3. Restart Gunicorn: `pkill -f gunicorn`, then start it again (step 4).

## Logs

```bash
sudo tail -f /var/www/log/nginx/<app>.access.log
sudo tail -f /var/www/log/nginx/<app>.error.log
tail -f /var/log/gunicorn/access.log
tail -f /var/log/gunicorn/error.log
```

## TODO

- [ ] Publish the setup scripts in this repository as code, not only as a
      description.
- [ ] Run Gunicorn as a systemd service instead of `--daemon`, so it restarts
      on failure and on reboot, and deploys become `systemctl restart`.
- [ ] Put the deploy steps (pull, collect static, restart) into one script.
