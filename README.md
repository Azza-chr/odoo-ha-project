# Odoo 17 High Availability Architecture

Mini-project for a High Availability (HA) setup of Odoo 17 ERP.
The system stays accessible even if one machine goes down, with no interruption for users.

## Technologies

- VirtualBox 7 + AlmaLinux 9.5
- Docker + Docker Compose
- HAProxy 2.8 (Load Balancer)
- Keepalived (Floating VIP)
- Odoo 17 (ERP)
- PostgreSQL 15 (Primary + Replica)

## Architecture

The project runs on two machines:

| Node | Role | IP |
|------|------|----|
| Azza | MASTER | 192.168.1.50 |
| Ghofrane | BACKUP | 192.168.1.XX |
| VIP | Entry point | 192.168.1.100 |

If the MASTER goes down, Keepalived automatically moves the VIP to the BACKUP node in less than 2 seconds.

## Project Structure

| File / Folder | Description |
|---------------|-------------|
| docker-compose.yml | Container definitions |
| haproxy.cfg | Load balancer configuration |
| haproxy/ | HAProxy config folder |
| keepalived/ | Keepalived MASTER config |

## How It Works

- Keepalived manages the floating VIP between the two nodes
- HAProxy distributes traffic between two Odoo instances in Round Robin
- PostgreSQL Primary receives all reads and writes
- PostgreSQL Replica syncs in real time via Streaming Replication
- If the Primary fails, the Replica can be promoted with one command

