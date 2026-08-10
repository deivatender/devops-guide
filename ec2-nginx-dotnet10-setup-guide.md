# Deployment Setup Guide: ASP.NET Core (.NET 10) on AWS EC2 with Nginx

## Overview

This guide covers deploying an ASP.NET Core application running on the .NET 10 runtime to an AWS EC2 instance, with Nginx configured as a reverse proxy in front of Kestrel, and the application managed as a systemd service. It assumes Ubuntu Server (22.04 or 24.04 LTS) as the EC2 AMI, which is the most common baseline for this stack on client projects.

Assumptions used throughout this guide (adjust names/paths to match the actual project):
- App name: `myapp`
- Deployment path: `/var/www/myapp`
- App binds to `http://127.0.0.1:5000` internally; Nginx handles the public-facing port 80/443
- Ubuntu 22.04 or 24.04 LTS

## Requirements

1. An EC2 instance (Ubuntu 22.04/24.04 LTS) with SSH access and a security group allowing inbound TCP 22 (SSH), 80 (HTTP), and 443 (HTTPS).
2. A published build of the ASP.NET Core application (self-contained or framework-dependent) targeting .NET 10.
3. Sudo/root access on the instance.
4. A domain name pointed at the instance's public IP (only required if configuring HTTPS with a real certificate).
5. Nginx and the .NET 10 ASP.NET Core runtime installed on the instance.

## Technical Approach

### 1. Provision and secure the EC2 instance

1. Launch an EC2 instance using an Ubuntu 22.04 or 24.04 LTS AMI.
2. Attach a security group allowing inbound 22, 80, and 443 only from required sources.
3. SSH into the instance and update packages:

   ```bash
   sudo apt-get update && sudo apt-get upgrade -y
   ```

### 2. Install the .NET 10 ASP.NET Core runtime

Ubuntu 24.04 and newer ship .NET packages directly in the standard Ubuntu feeds, so no separate Microsoft package repository setup is needed:

```bash
sudo apt-get update
sudo apt-get install -y aspnetcore-runtime-10.0
```

On Ubuntu 22.04, .NET 10 is only available via the backports PPA, so add it first:

```bash
sudo add-apt-repository ppa:dotnet/backports
sudo apt-get update
sudo apt-get install -y aspnetcore-runtime-10.0
```

Verify the install:

```bash
dotnet --list-runtimes
```

Note: if the application is published as self-contained (includes its own runtime), this step can be skipped — only the OS-level dependencies (`libicu`, `libssl`) are needed in that case.

### 3. Deploy the application files

1. Create the deployment directory and set ownership to the service account (`www-data` is used below, matching Nginx's default user):

   ```bash
   sudo mkdir -p /var/www/myapp
   sudo chown -R www-data:www-data /var/www/myapp
   ```

2. Copy the published output (from `dotnet publish`) to `/var/www/myapp` — via `scp`, an artifact from CI/CD, or a deployment tool such as `rsync`.

### 4. Configure the app as a systemd service

Create `/etc/systemd/system/kestrel-myapp.service`:

```ini
[Unit]
Description=myapp - ASP.NET Core (.NET 10) application
After=network.target

[Service]
WorkingDirectory=/var/www/myapp
ExecStart=/usr/bin/dotnet /var/www/myapp/myapp.dll
Restart=always
RestartSec=10
KillSignal=SIGINT
TimeoutStopSec=90
SyslogIdentifier=myapp
User=www-data
Environment=ASPNETCORE_ENVIRONMENT=Production
Environment=ASPNETCORE_URLS=http://127.0.0.1:5000
Environment=DOTNET_NOLOGO=true

[Install]
WantedBy=multi-user.target
```

Notes:
- Replace `myapp.dll` with the actual entry-point assembly name.
- `ASPNETCORE_URLS` fixes the Kestrel binding so it matches the Nginx `proxy_pass` target below; adjust the port if it conflicts with another service on the box.
- Running as `www-data` (a non-privileged account) instead of root is a deliberate security choice — flag any deviation from this in review.

Enable and start the service:

```bash
sudo systemctl daemon-reload
sudo systemctl enable kestrel-myapp.service
sudo systemctl start kestrel-myapp.service
sudo systemctl status kestrel-myapp.service
```

Tail logs when troubleshooting:

```bash
sudo journalctl -fu kestrel-myapp.service
```

### 5. Install and configure Nginx

Install Nginx:

```bash
sudo apt-get install -y nginx
```

Create the site config at `/etc/nginx/sites-available/myapp`:

```nginx
map $http_connection $connection_upgrade {
    "~*Upgrade" $http_connection;
    default keep-alive;
}

server {
    listen 80;
    server_name myapp.example.com;

    location / {
        proxy_pass          http://127.0.0.1:5000;
        proxy_http_version  1.1;
        proxy_set_header    Upgrade $http_upgrade;
        proxy_set_header    Connection $connection_upgrade;
        proxy_set_header    Host $host;
        proxy_set_header    X-Real-IP $remote_addr;
        proxy_set_header    X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header    X-Forwarded-Proto $scheme;
        proxy_cache_bypass  $http_upgrade;
    }
}
```

Enable the site and reload Nginx:

```bash
sudo ln -s /etc/nginx/sites-available/myapp /etc/nginx/sites-enabled/myapp
sudo rm -f /etc/nginx/sites-enabled/default
sudo nginx -t
sudo systemctl reload nginx
```

### 6. Enable the ForwardedHeaders middleware in the app

Because Nginx terminates the client connection and forwards to Kestrel over plain HTTP, the app needs to trust the `X-Forwarded-*` headers to see the correct client IP and scheme. In `Program.cs`:

```csharp
using Microsoft.AspNetCore.HttpOverrides;

var app = builder.Build();

app.UseForwardedHeaders(new ForwardedHeadersOptions
{
    ForwardedHeaders = ForwardedHeaders.XForwardedFor | ForwardedHeaders.XForwardedProto
});
```

If Nginx is not on the same host as the app (e.g., behind a load balancer), also set `KnownProxies` or `KnownNetworks` to the proxy's address — leaving this wide open on a public-facing box is a security risk worth flagging.

### 7. Add HTTPS (recommended for any production or client-facing site)

Use Certbot for a free, auto-renewing Let's Encrypt certificate:

```bash
sudo apt-get install -y certbot python3-certbot-nginx
sudo certbot --nginx -d myapp.example.com
```

Certbot rewrites the Nginx site config to add the `listen 443 ssl` block and certificate paths automatically, and sets up a renewal timer.

### 8. Harden Nginx (recommended baseline)

Add to the `server` block or an included `proxy.conf`:

```nginx
server_tokens off;
client_max_body_size 10m;
proxy_connect_timeout 90;
proxy_send_timeout 90;
proxy_read_timeout 90;
add_header X-Frame-Options DENY;
add_header X-Content-Type-Options nosniff;
```

Consider adding a `limit_req_zone` for basic rate limiting on public endpoints, and a catch-all default server that returns `444` for requests with an unrecognized `Host` header, to reduce exposure to scanners hitting the raw IP.

## Assumptions

1. Ubuntu 22.04 or 24.04 LTS is the target OS; commands differ slightly on Amazon Linux 2023 (which uses `dnf` and a different .NET package source).
2. The application listens on a single internal port (5000) and does not require WebSocket-heavy traffic beyond what the sample config's `Upgrade`/`Connection` headers support.
3. TLS termination happens at Nginx, not at Kestrel or an upstream AWS load balancer. If an ALB is already terminating TLS in front of the EC2 instance, the Nginx HTTPS/Certbot steps are unnecessary and should be replaced with ALB target group + security group configuration instead.
4. The deployment is a single-instance setup, not behind an Auto Scaling Group. Multi-instance deployments would additionally need a load balancer and shared configuration/log strategy.

## Out of Scope

- CI/CD pipeline configuration for automating the publish/deploy step.
- Database, Redis, or other backing-service provisioning.
- Auto Scaling Group / load balancer setup for multi-instance deployments.
- Monitoring/alerting setup (CloudWatch, etc.).

## Sources

- [Install .NET on Ubuntu — Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/core/install/linux-ubuntu-install)
- [Host ASP.NET Core on Linux with Nginx — Microsoft Learn](https://learn.microsoft.com/en-us/aspnet/core/host-and-deploy/linux-nginx?view=aspnetcore-10.0)
