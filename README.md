# mk-dualwan-failover-controller
# MikroTik Smart Failover 🚀

Intelligent Dual WAN failover script for MikroTik RouterOS v7+

## 🔥 Features

- Real connectivity monitoring (external ping)
- No `check-gateway` dependency
- Automatic primary link restoration
- Compatible with PPPoE, Static IP and L2TP environments
- Ideal for VPN and OSPF scenarios
- Prevents unnecessary link flapping

---

## 🧠 How It Works

The script:

1. Sends multiple pings to an external reliable host (default: 8.8.8.8)
2. If ping success < threshold → switch to backup route
3. If primary is restored → automatically revert
4. Uses route distance manipulation

---

## 📦 Requirements

- RouterOS v7+
- Two configured WAN routes
- Proper route comments:
  - PRIMARY_ROUTE
  - BACKUP_ROUTE

---

## ⚙️ Installation

1. Add the routes:

```rsc
/ip route
add dst-address=0.0.0.0/0 gateway=PRIMARY_GW distance=1 comment="PRIMARY_ROUTE"
add dst-address=0.0.0.0/0 gateway=BACKUP_GW distance=5 comment="BACKUP_ROUTE"
