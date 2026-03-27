# Quiz Application - Deployment Summary
Generated: 2026-03-27T11:05:25Z

## 🐳 Docker Port Mappings

| Client | Hostname | Distribution | Internal Port | Docker Port | URL |
|--------|----------|--------------|---------------|-------------|-----|
| client1 | client1 | Ubuntu | 3000 | 3003 | http://localhost:3003 |
| client2 | client2 | Ubuntu | 3000 | 3004 | http://localhost:3004 |
| client3 | client3 | Rocky | 3000 | 3005 | http://localhost:3005 |
| client4 | client4 | Rocky | 3000 | 3006 | http://localhost:3006 |

## 🌐 Access URLs

- **Client 1 (Ubuntu)**: http://localhost:3003
- **Client 2 (Ubuntu)**: http://localhost:3004
- **Client 3 (Rocky)**: http://localhost:3005
- **Client 4 (Rocky)**: http://localhost:3006

## 📦 Application Details

- **Application Name**: quiz-ansible
- **Application User**: appuser
- **Application Path**: /opt/quiz-ansible
- **Build Directory**: /opt/quiz-ansible/dist
- **Server**: serve v14.2.6

## 🔧 Node.js Versions

- **Node.js**: v23.11.1
- **npm**: 10.9.2

## 🖥️ Systemd Status

- **Systemd Available**: ✅ Yes
### Systemd Service Commands

```bash
# Check status
systemctl status quiz-app

# Start service
systemctl start quiz-app

# Stop service
systemctl stop quiz-app

# Restart service
systemctl restart quiz-app

# View logs
journalctl -u quiz-app -f
```

## 📋 Deployment Information

- **Deployed On**: 2026-03-27T11:05:25Z
- **Deployed By**: Ansible
- **Inventory**: inventaire.ini
- **Role**: ansible-role-quiz-app
- **Launch Method**: Systemd
