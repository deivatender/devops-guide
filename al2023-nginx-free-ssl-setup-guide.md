# Nginx + Free SSL Setup on AWS EC2 (Amazon Linux 2023)

## Overview

Steps to install Nginx and secure it with a free, auto-renewing Let's Encrypt certificate (via Certbot) on an Amazon Linux 2023 (AL2023) EC2 instance, assuming a domain name already points to the instance's public IP.

## Requirements

1. EC2 instance running Amazon Linux 2023, with SSH access.
2. Security group allowing inbound TCP 80 (HTTP) and 443 (HTTPS) from the internet, and 22 (SSH) from your IP.
3. A domain (or subdomain) with a DNS A record pointed at the instance's public IP — already in place per your setup.
4. Sudo access on the instance.

## Steps

### 1. Update the system and install Nginx

```bash
sudo dnf update -y
sudo dnf install -y nginx
sudo systemctl enable --now nginx
```

Verify it's running:

```bash
sudo systemctl status nginx
```

Visiting `http://<public-IP-or-domain>` should now show the default Nginx welcome page.

### 2. Point DNS and confirm it resolves

Confirm the domain resolves to the instance before requesting a certificate (Let's Encrypt validates ownership over HTTP, so DNS must already be live):

```bash
dig +short yourdomain.com
```

This should return the EC2 instance's public IP.

### 3. Add a basic site config (if not using the default)

Create `/etc/nginx/conf.d/yourdomain.conf` (AL2023 uses `conf.d/`, not `sites-available/`):

```nginx
server {
    listen 80;
    server_name yourdomain.com www.yourdomain.com;

    location / {
        root /usr/share/nginx/html;
        index index.html;
    }
}
```

Adjust the `location` block if this is a reverse proxy in front of an app (see the earlier .NET/Nginx guide for the `proxy_pass` version). Test and reload:

```bash
sudo nginx -t
sudo systemctl reload nginx
```

### 4. Install Certbot

AL2023 (2023.3.20231211 and later) has Certbot in its own `dnf` repo:

```bash
sudo dnf install -y certbot python3-certbot-nginx
```

Verify:

```bash
certbot --version
```

If `dnf install certbot` fails (older AL2023 AMI without the package), use the fallback Python virtual-environment install instead:

```bash
sudo dnf install -y python3 python3-pip gcc augeas-devel augeas-libs
sudo python3 -m venv /opt/certbot
sudo /opt/certbot/bin/pip install --upgrade pip
sudo /opt/certbot/bin/pip install certbot certbot-nginx
sudo ln -s /opt/certbot/bin/certbot /usr/bin/certbot
```

### 5. Request and install the free certificate

```bash
sudo certbot --nginx -d yourdomain.com -d www.yourdomain.com
```

Certbot will:
- Ask for an email address (for renewal/expiry notices) and ask you to accept the Let's Encrypt terms of service.
- Automatically edit the Nginx config to add the `listen 443 ssl` block, certificate paths, and (optionally, if you accept the prompt) a redirect from HTTP to HTTPS.

Confirm HTTPS works:

```bash
curl -I https://yourdomain.com
```

### 6. Set up auto-renewal

If installed via `dnf`, a systemd timer is included — just enable it:

```bash
sudo systemctl enable --now certbot-renew.timer
sudo systemctl list-timers | grep certbot
```

If installed via the venv fallback, add a cron job instead, since there's no packaged timer:

```bash
echo "0 3 * * * root /opt/certbot/bin/certbot renew --quiet" | sudo tee /etc/cron.d/certbot-renew
```

Test the renewal process without actually renewing (dry run):

```bash
sudo certbot renew --dry-run
```

Let's Encrypt certificates are valid for 90 days; the timer/cron job checks daily and renews automatically once a cert is within 30 days of expiry.

### 7. Firewall / security group check

Amazon Linux 2023 does not run `firewalld` by default on standard EC2 AMIs, so no local firewall change is usually needed — but confirm the EC2 security group allows inbound 443 from the internet, or the certificate request and HTTPS traffic will both fail silently from the client's perspective.

## Assumptions

1. The instance is a standard AL2023 EC2 AMI (not a hardened/custom image with `firewalld` enabled — if it is, also run `sudo firewall-cmd --add-service=https --permanent && sudo firewall-cmd --reload`).
2. DNS is already correctly pointed at the instance, as confirmed.
3. Nginx is serving the site directly (static or reverse-proxy) rather than sitting behind an AWS Application Load Balancer. If an ALB is in front of this instance, TLS is typically terminated at the ALB instead, and this Certbot flow would not apply — flag that if it's actually the case, since the approach would differ significantly.

## Out of Scope

- Reverse-proxy configuration for a specific backend app (already covered separately for the .NET 10 setup).
- WAF, CloudFront, or ALB-based TLS termination.
- Multi-domain / wildcard certificate setup.
