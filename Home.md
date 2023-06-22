# Avalanche Node Setup and Configuration Guide

This guide provides step-by-step instructions for setting up and configuring an Avalanche node. 

## Table of Contents

- [Installation](#installation)
- [Service Monitoring](#service-monitoring)
- [Upgrade](#upgrade)
- [Chain Configuration](#chain-configuration)
- [Nginx Installation and Configuration](#nginx-installation-and-configuration)
- [Avalanche Health Check](#avalanche-health-check)
- [Network and Security](#network-and-security)

## Installation

Download and run the installation script.

```bash
wget -nd -m https://raw.githubusercontent.com/ava-labs/avalanche-docs/master/scripts/avalanchego-installer.sh
chmod 755 avalanchego-installer.sh
./avalanchego-installer.sh
```
> **Note**: This should be set on a public cloud for accessibility.

## Service Monitoring

You can check if the service is up and running by using the following command:

```bash
sudo systemctl status avalanchego
```

To view the service logs:

```bash
sudo journalctl -u avalanchego -f
```

## Upgrade

To upgrade, simply run the installation script again.

```bash
./avalanchego-installer.sh
```

### Set Automatic Upgrade using Crontab

You can set the Avalanche node to upgrade automatically using Crontab. Open Crontab with the following command:

```bash
crontab -e
```

Add the following line to schedule an automatic upgrade every day at 7 AM:

```bash
0 7 * * * /usr/bin/sh /home/ubuntu/avalanchego-installer.sh
```
> **Note**: Change "7" to another number to ensure nodes do not all upgrade at the same time.

## Chain Configuration

Open the Avalanche chain configuration file with this command:

```bash
sudo vi /home/ubuntu/.avalanchego/configs/chains/C/config.json
```

And add the following content:

```json
{
        "state-sync-enabled": true,
        "eth-apis": ["eth","eth-filter","net","web3","internal-eth","internal-blockchain","internal-transaction", "debug", "debug-tracer"]
}
```

## Nginx Installation and Configuration

First, install Nginx:

```bash
sudo apt-get install nginx
```

Next, open the Nginx configuration file:

```bash
sudo vim /etc/nginx/sites-enabled/default
```

Add the following content:

```nginx
server {

  listen 80;
  listen [::]:80;
  server_name localhost;

  location ^~ /ws {
      proxy_http_version 1.1;
      proxy_set_header Upgrade $http_upgrade;
      proxy_set_header Connection "upgrade";
      proxy_set_header X-Real-IP $remote_addr;
      proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
      proxy_set_header Host $http_host;
      proxy_set_header X-NginX-Proxy true;
      proxy_pass   http://127.0.0.1:9650/ext/bc/C/ws;
 }

  location ^~ /rpc {
      proxy_http_version 1.1;
      proxy_set_header Upgrade $http_upgrade;
      proxy_set_header Connection "upgrade";
      proxy_set_header X-Real-IP $remote_addr;
      proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
      proxy_set_header Host $http_host;
      proxy_set_header X-NginX-Proxy true;
      proxy_pass    http://127.0.0.1:9650/ext/bc/C/rpc;
  }
}
```

Check if the Nginx configuration is set up correctly:

```bash
sudo nginx -t
```

If the configuration test is successful, restart the Nginx service:

```bash
sudo service nginx restart
```

## Avalanche Health Check

Use the following command to check the health of the Avalanche service:

```bash
curl 127.0.0.1:9650/ext/health
```

You can monitor the ETA of bootstrapping with this command:

```bash
curl -X GET http://localhost:9650/ext/metrics | grep -2 avalanche_P_bs_eta_fetching_complete
```

## Network and Security

Configure your firewall or security group to allow traffic through the necessary ports. Here are the necessary rules:

1. Authorise TCP access from `75.101.218.210/32` on port `22`
2. Authorise TCP access from `all` on port `80`
3. Authorise TCP+UDP access from `all` on port `9650`
4. Authorise TCP+UDP access from `all` on port `9651`
5. Refuse all IPv4 traffic

> **Note**: The specific commands for configuring these rules will depend on your firewall or security group provider.