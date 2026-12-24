# OpenStack Learning & Operations Documentation

Kho tài liệu tổng hợp quá trình tìm hiểu, triển khai và vận hành **OpenStack** (từ kiến trúc nền tảng, cài đặt thủ công All-in-One / Multi-Node đến triển khai Production HA với **Kolla-Ansible**, **ML2/OVN**, **External Ceph**, **TLS**, **Octavia LBaaS**, **Horizon Dashboard** và **Day-2 Operations**).

> **Lưu ý:** Toàn bộ mật khẩu xuất hiện trong các file cấu hình và script là mật khẩu mẫu dùng cho môi trường Lab nội bộ.

---

## Cấu trúc tài liệu

| STT | Thư mục | Nội dung chính | Trạng thái |
| :-: | :--- | :--- | :---: |
| 00 | [00.Install](./00.Install/) | Cài đặt thủ công OpenStack All-in-One trên Ubuntu 24.04 (`0.Install.md`) & tự động hóa hạ tầng nền (`1.Auto_install.md`, `setup_openstack_prereqs.sh`) | Hoàn thiện |
| 01 | [01.Overview](./01.Overview/) | Điện toán đám mây, thuật ngữ, kiến trúc tổng quan OpenStack, tích hợp LDAP | Hoàn thiện |
| 02 | [02.KeyStone](./02.KeyStone/) | Identity v3, Fernet/JWS Token, Workflow, Policy & Secure RBAC, Logs, Config, CLI, Endpoints & Catalog | Hoàn thiện |
| 03 | [03.Placement](./03.Placement/) | Resource Providers, Traits, Aggregates, Workflow, Allocation API, Config/Logs, `osc-placement` CLI | Hoàn thiện |
| 04 | [04.Glance](./04.Glance/) | Kiến trúc Image Service v2, Multi-store Config, Logs, CLI, Metadata Image (`hw_*`, `os_*`, `img_*`) | Hoàn thiện |
| 05 | [05.Cinder](./05.Cinder/) | Block Storage, Config, Logs, CLI, Volume Types (QoS, Encryption, Multi-attach), Backends (LVM/Ceph/NFS), Backup | Hoàn thiện |
| 06 | [06.Neutron](./06.Neutron/) | Networking (ML2/OVN & ML2/OVS), Config, Logs, CLI, Traffic Flow, Floating IP & Security Group, OVN Database | Hoàn thiện |
| 07 | [07.Nova](./07.Nova/) | Compute (Cells v2), Config, Logs, CLI, Boot VM, Cloud-Init, noVNC, Migration & Evacuate, Conductor, Scheduler, Overcommit, Resize, Troubleshooting & Labs | Hoàn thiện |
| 08 | [08.Deploy](./08.Deploy/) | Kiến trúc triển khai Production, Manual Multi-Node (`01.MultiNode`), Kolla-Ansible (`02.Kolla_Ansible`: Lab 3-Host, 20 lỗi thực chiến, `07.Production_HA_OVN_Ceph_TLS.md`, `08.Day2_Operations.md`) | Hoàn thiện |
| 09 | [09.LoadBalancing](./09.LoadBalancing/) | Tổng quan 2 tầng LB (`01.Overview.md`), Control Plane HAProxy + Keepalived (`02.HAProxy_Keepalived.md`), Tenant LBaaS với **Octavia** (`03.Octavia_LBaaS.md`) | Hoàn thiện |
| 10 | [10.Horizon](./10.Horizon/) | OpenStack Dashboard: Overview, Install (Manual & Kolla), Config (`local_settings.py`), User Guide (Project/Admin/Identity), Logs, Troubleshooting & Lab thực hành kèm hình ảnh (`07.Lab.md`) | Hoàn thiện |

---

## Lộ trình thực hành đề xuất

1. **Nền tảng & Core Services (`00` → `07`):** Nắm vững luồng tương tác giữa Keystone, Placement, Glance, Cinder, Neutron (OVN/OVS) và Nova (Cells v2) trên Lab All-in-One.
2. **Triển khai Multi-Node & Kolla-Ansible (`08.Deploy`):** Thực hành dựng cụm 3 host thủ công để hiểu sâu từng file `.conf`, sau đó chuyển sang Kolla-Ansible (`02.Kolla_Ansible`) để chuẩn hóa quy trình triển khai Production HA (3 Controllers + OVN + External Ceph CoW + TLS).
3. **Load Balancing & Dashboard (`09.LoadBalancing`, `10.Horizon`):** Làm chủ cả tầng Control Plane (HAProxy + Keepalived VRRP + TLS Termination), tầng Tenant (Octavia Amphora & OVN Provider) và giao diện quản trị **Horizon** (Session Memcached HA, Reverse Proxy/CSRF, Troubleshooting & Lab).
4. **Vận hành Day-2 & Chaos Lab (`08.Day2_Operations.md`):** Thực hành kiểm thử Failover (VIP/Galera/RabbitMQ/OVN Raft), Rolling Compute Maintenance, Backup/Restore, Rolling Upgrade SLURP và giám sát bằng Prometheus/Grafana/OpenSearch.
