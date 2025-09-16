# ocserv Installation Guide

ocserv is a free and open-source SSL VPN server. ocserv provides Cisco AnyConnect-compatible SSL VPN server, serving as an open-source alternative to Cisco ASA

## Table of Contents
1. [Prerequisites](#prerequisites)
2. [Supported Operating Systems](#supported-operating-systems)
3. [Installation](#installation)
4. [Configuration](#configuration)
5. [Service Management](#service-management)
6. [Troubleshooting](#troubleshooting)
7. [Security Considerations](#security-considerations)
8. [Performance Tuning](#performance-tuning)
9. [Backup and Restore](#backup-and-restore)
10. [System Requirements](#system-requirements)
11. [Support](#support)
12. [Contributing](#contributing)
13. [License](#license)
14. [Acknowledgments](#acknowledgments)
15. [Version History](#version-history)
16. [Appendices](#appendices)

## 1. Prerequisites

- **Hardware Requirements**:
  - CPU: 1 core minimum
  - RAM: 256MB minimum
  - Storage: 100MB for installation
  - Network: TCP/UDP 443
- **Operating System**: 
  - Linux: Any modern distribution (RHEL, Debian, Ubuntu, CentOS, Fedora, Arch, Alpine, openSUSE)
  - macOS: 10.14+ (Mojave or newer)
  - Windows: Windows Server 2016+ or Windows 10
  - FreeBSD: 11.0+
- **Network Requirements**:
  - Port 443 (default ocserv port)
  - UDP 443 for DTLS
- **Dependencies**:
  - See official documentation for specific requirements
- **System Access**: root or sudo privileges required


## 2. Supported Operating Systems

This guide supports installation on:
- RHEL 8/9 and derivatives (CentOS Stream, Rocky Linux, AlmaLinux)
- Debian 11/12
- Ubuntu 20.04/22.04/24.04 LTS
- Arch Linux (rolling release)
- Alpine Linux 3.18+
- openSUSE Leap 15.5+ / Tumbleweed
- SUSE Linux Enterprise Server (SLES) 15+
- macOS 12+ (Monterey and later) 
- FreeBSD 13+
- Windows 10/11/Server 2019+ (where applicable)

## 3. Installation

### RHEL/CentOS/Rocky Linux/AlmaLinux

```bash
# Install EPEL repository if needed
sudo dnf install -y epel-release

# Install ocserv
sudo dnf install -y ocserv

# Enable and start service
sudo systemctl enable --now ocserv

# Configure firewall
sudo firewall-cmd --permanent --add-port=443/tcp
sudo firewall-cmd --reload

# Verify installation
ocserv --version
```

### Debian/Ubuntu

```bash
# Update package index
sudo apt update

# Install ocserv
sudo apt install -y ocserv

# Enable and start service
sudo systemctl enable --now ocserv

# Configure firewall
sudo ufw allow 443

# Verify installation
ocserv --version
```

### Arch Linux

```bash
# Install ocserv
sudo pacman -S ocserv

# Enable and start service
sudo systemctl enable --now ocserv

# Verify installation
ocserv --version
```

### Alpine Linux

```bash
# Install ocserv
apk add --no-cache ocserv

# Enable and start service
rc-update add ocserv default
rc-service ocserv start

# Verify installation
ocserv --version
```

### openSUSE/SLES

```bash
# Install ocserv
sudo zypper install -y ocserv

# Enable and start service
sudo systemctl enable --now ocserv

# Configure firewall
sudo firewall-cmd --permanent --add-port=443/tcp
sudo firewall-cmd --reload

# Verify installation
ocserv --version
```

### macOS

```bash
# Using Homebrew
brew install ocserv

# Start service
brew services start ocserv

# Verify installation
ocserv --version
```

### FreeBSD

```bash
# Using pkg
pkg install ocserv

# Enable in rc.conf
echo 'ocserv_enable="YES"' >> /etc/rc.conf

# Start service
service ocserv start

# Verify installation
ocserv --version
```

### Windows

```bash
# Using Chocolatey
choco install ocserv

# Or using Scoop
scoop install ocserv

# Verify installation
ocserv --version
```

## Initial Configuration

### Basic Configuration

```bash
# Create configuration directory
sudo mkdir -p /etc/ocserv

# Set up basic configuration
# See official documentation for detailed configuration options

# Test configuration
ocserv --version
```

## 5. Service Management

### systemd (RHEL, Debian, Ubuntu, Arch, openSUSE)

```bash
# Enable service
sudo systemctl enable ocserv

# Start service
sudo systemctl start ocserv

# Stop service
sudo systemctl stop ocserv

# Restart service
sudo systemctl restart ocserv

# Check status
sudo systemctl status ocserv

# View logs
sudo journalctl -u ocserv -f
```

### OpenRC (Alpine Linux)

```bash
# Enable service
rc-update add ocserv default

# Start service
rc-service ocserv start

# Stop service
rc-service ocserv stop

# Restart service
rc-service ocserv restart

# Check status
rc-service ocserv status
```

### rc.d (FreeBSD)

```bash
# Enable in /etc/rc.conf
echo 'ocserv_enable="YES"' >> /etc/rc.conf

# Start service
service ocserv start

# Stop service
service ocserv stop

# Restart service
service ocserv restart

# Check status
service ocserv status
```

### launchd (macOS)

```bash
# Using Homebrew services
brew services start ocserv
brew services stop ocserv
brew services restart ocserv

# Check status
brew services list | grep ocserv
```

### Windows Service Manager

```powershell
# Start service
net start ocserv

# Stop service
net stop ocserv

# Using PowerShell
Start-Service ocserv
Stop-Service ocserv
Restart-Service ocserv

# Check status
Get-Service ocserv
```

## Advanced Configuration

See the official documentation for advanced configuration options.

## Reverse Proxy Setup

### nginx Configuration

```nginx
upstream ocserv_backend {
    server 127.0.0.1:443;
}

server {
    listen 80;
    server_name ocserv.example.com;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name ocserv.example.com;

    ssl_certificate /etc/ssl/certs/ocserv.example.com.crt;
    ssl_certificate_key /etc/ssl/private/ocserv.example.com.key;

    location / {
        proxy_pass http://ocserv_backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### Apache Configuration

```apache
<VirtualHost *:80>
    ServerName ocserv.example.com
    Redirect permanent / https://ocserv.example.com/
</VirtualHost>

<VirtualHost *:443>
    ServerName ocserv.example.com
    
    SSLEngine on
    SSLCertificateFile /etc/ssl/certs/ocserv.example.com.crt
    SSLCertificateKeyFile /etc/ssl/private/ocserv.example.com.key
    
    ProxyRequests Off
    ProxyPreserveHost On
    
    ProxyPass / http://127.0.0.1:443/
    ProxyPassReverse / http://127.0.0.1:443/
</VirtualHost>
```

### HAProxy Configuration

```haproxy
frontend ocserv_frontend
    bind *:80
    bind *:443 ssl crt /etc/ssl/certs/ocserv.pem
    redirect scheme https if !{ ssl_fc }
    default_backend ocserv_backend

backend ocserv_backend
    balance roundrobin
    server ocserv1 127.0.0.1:443 check
```

## Security Configuration

### Basic Security Setup

```bash
# Set appropriate permissions
sudo chown -R ocserv:ocserv /etc/ocserv
sudo chmod 750 /etc/ocserv

# Configure firewall
sudo firewall-cmd --permanent --add-port=443/tcp
sudo firewall-cmd --reload

# Enable SELinux policies (if applicable)
sudo setsebool -P httpd_can_network_connect on
```

## Database Setup

See official documentation for database configuration requirements.

## Performance Optimization

### System Tuning

```bash
# Basic system tuning
echo 'net.core.somaxconn = 65535' | sudo tee -a /etc/sysctl.conf
echo 'net.ipv4.tcp_max_syn_backlog = 65535' | sudo tee -a /etc/sysctl.conf
sudo sysctl -p
```

## Monitoring

### Basic Monitoring

```bash
# Check service status
sudo systemctl status ocserv

# View logs
sudo journalctl -u ocserv -f

# Monitor resource usage
top -p $(pgrep ocserv)
```

## 9. Backup and Restore

### Backup Script

```bash
#!/bin/bash
# Basic backup script
BACKUP_DIR="/backup/ocserv"
DATE=$(date +%Y%m%d_%H%M%S)

mkdir -p "$BACKUP_DIR"
tar -czf "$BACKUP_DIR/ocserv-backup-$DATE.tar.gz" /etc/ocserv /var/lib/ocserv

echo "Backup completed: $BACKUP_DIR/ocserv-backup-$DATE.tar.gz"
```

### Restore Procedure

```bash
# Stop service
sudo systemctl stop ocserv

# Restore from backup
tar -xzf /backup/ocserv/ocserv-backup-*.tar.gz -C /

# Start service
sudo systemctl start ocserv
```

## 6. Troubleshooting

### Common Issues

1. **Service won't start**:
```bash
# Check logs
sudo journalctl -u ocserv -n 100
sudo tail -f /var/log/ocserv/ocserv.log

# Check configuration
ocserv --version

# Check permissions
ls -la /etc/ocserv
```

2. **Connection issues**:
```bash
# Check if service is listening
sudo ss -tlnp | grep 443

# Test connectivity
telnet localhost 443

# Check firewall
sudo firewall-cmd --list-all
```

3. **Performance issues**:
```bash
# Check resource usage
top -p $(pgrep ocserv)

# Check disk I/O
iotop -p $(pgrep ocserv)

# Check connections
ss -an | grep 443
```

## Integration Examples

### Docker Compose Example

```yaml
version: '3.8'
services:
  ocserv:
    image: ocserv:latest
    ports:
      - "443:443"
    volumes:
      - ./config:/etc/ocserv
      - ./data:/var/lib/ocserv
    restart: unless-stopped
```

## Maintenance

### Update Procedures

```bash
# RHEL/CentOS/Rocky/AlmaLinux
sudo dnf update ocserv

# Debian/Ubuntu
sudo apt update && sudo apt upgrade ocserv

# Arch Linux
sudo pacman -Syu ocserv

# Alpine Linux
apk update && apk upgrade ocserv

# openSUSE
sudo zypper update ocserv

# FreeBSD
pkg update && pkg upgrade ocserv

# Always backup before updates
tar -czf /backup/ocserv-pre-update-$(date +%Y%m%d).tar.gz /etc/ocserv

# Restart after updates
sudo systemctl restart ocserv
```

### Regular Maintenance

```bash
# Log rotation
sudo logrotate -f /etc/logrotate.d/ocserv

# Clean old logs
find /var/log/ocserv -name "*.log" -mtime +30 -delete

# Check disk usage
du -sh /var/lib/ocserv
```

## Additional Resources

- Official Documentation: https://docs.ocserv.org/
- GitHub Repository: https://github.com/ocserv/ocserv
- Community Forum: https://forum.ocserv.org/
- Best Practices Guide: https://docs.ocserv.org/best-practices

---

**Note:** This guide is part of the [HowToMgr](https://howtomgr.github.io) collection. Always refer to official documentation for the most up-to-date information.
