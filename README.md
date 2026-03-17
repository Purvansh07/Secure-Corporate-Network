# Secure Corporate Network

A corporate network simulation built in Cisco Packet Tracer. The network is segmented into three subnets — Admin, Employee, and Server — with Inter-VLAN routing handled by a Layer 3 switch and access control enforced using Extended ACLs.

---

## Network Design

| Subnet   | VLAN | Network           | Gateway       |
|----------|------|-------------------|---------------|
| Admin    | 10   | 192.168.10.0/24   | 192.168.10.1  |
| Employee | 20   | 192.168.20.0/24   | 192.168.20.1  |
| Server   | 30   | 192.168.30.0/24   | 192.168.30.1  |

---

## Access Control Policy

An Extended ACL (`EMPLOYEE_POLICY`) is applied inbound on VLAN 20. Employees are restricted to HTTP (80), HTTPS (443), and DNS (53) on the Server subnet only. All other traffic from Employee to Server is denied. Admins have unrestricted access.

---

## Verification

- Admin to Server — success
- Employee to Server (ICMP) — blocked by ACL
- Employee to Admin — success

---

## Tools

Cisco Packet Tracer, Cisco 3560-24PS L3 Switch, Extended Named ACLs, SVIs for Inter-VLAN Routing
