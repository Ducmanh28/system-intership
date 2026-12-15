# Bài 01: Tổng quan các mô hình và công cụ triển khai OpenStack

Trong hạ tầng điện toán đám mây (*Cloud Infrastructure*), việc dựng thành công một cụm OpenStack chạy được mới chỉ là bước khởi đầu. Tùy thuộc vào quy mô tài nguyên, yêu cầu về tính sẵn sàng cao (*High Availability — HA*), khả năng mở rộng (*Scalability*), hiệu năng mạng/lưu trữ và năng lực tự động hóa của đội ngũ vận hành, OpenStack được thiết kế theo nhiều mô hình kiến trúc (*Deployment Topology*) và công cụ triển khai (*Deployment Tools*) khác nhau.

Bài viết này phân tích chuyên sâu cấu trúc từng lớp thành phần, luồng hoạt động  (Control Flow, Data Flow, Packet Flow) và cơ chế chịu lỗi của từng mô hình triển khai từ môi trường Lab nghiên cứu đến hạ tầng Production của Cloud Provider.

## 1. 4 lớp kiến trúc nền tảng của một cụm OpenStack

Trước khi phân chia lên các máy chủ vật lý, mọi cụm OpenStack đều được cấu thành từ **4 lớp chức năng** giao tiếp chặt chẽ với nhau:

1. **Lớp Hạ tầng nền (*Infrastructure Backend*):**
   * **MariaDB (`TCP 3306`):** Lưu trữ trạng thái bền vững (*persistent state*) của từng dịch vụ trong các database độc lập (`keystone`, `glance`, `placement`, `nova_api`, `nova`, `nova_cell0`, `neutron`, `cinder`).
   * **RabbitMQ (`AMQP TCP 5672`):** Bus truyền thông điệp bất đồng bộ (*Message Queue*) phục vụ cơ chế gọi thủ tục từ xa (**RPC** — `rpc.call` đồng bộ chờ phản hồi và `rpc.cast` bất đồng bộ) giữa tầng API/Scheduler với các Agent/Worker phía dưới.
   * **Memcached (`TCP 11211`):** Bộ nhớ đệm trong RAM lưu token xác thực Keystone và phiên làm việc Horizon để giảm tải truy vấn lặp lại vào MariaDB.
2. **Lớp Điều khiển (*Control Plane*):**
   * **Keystone (`TCP 5000`):** Xác thực danh tính (*Authentication*), phân quyền (*Authorization*) và cung cấp danh mục địa chỉ dịch vụ (*Service Catalog / Endpoints*).
   * **Placement (`TCP 8778`):** Theo dõi tồn kho tài nguyên vật lý (*Resource Provider Inventory*: `VCPU`, `MEMORY_MB`, `DISK_GB`) và ghi nhận giữ chỗ (*Allocation*).
   * **Glance (`TCP 9292`):** Quản lý danh mục và lưu trữ các bản mẫu hệ điều hành (*VM Images*).
   * **Nova Control (`TCP 8774`, `6080`):** Gồm `nova-api` (tiếp nhận REST API), `nova-scheduler` (lọc và chấm điểm chọn host), `nova-conductor` (trung gian truy vấn DB và điều phối workflow) và `nova-novncproxy` (cầu nối WebSocket cho màn hình console VM).
   * **Neutron Control (`TCP 9696`):** `neutron-server` tiếp nhận cấu hình mạng ảo (Network, Subnet, Port, Router, Floating IP, Security Group) và chuyển dịch xuống plugin ML2.
   * **Cinder Control (`TCP 8776`):** `cinder-api` và `cinder-scheduler` điều phối cấp phát ổ đĩa khối (*Block Volume*).
   * **Horizon (`TCP 80/443`):** Giao diện quản trị Web gọi trực tiếp xuống các REST API trên.
3. **Lớp Thực thi Ảo hóa & Mạng (*Compute & Network Data Plane*):**
   * **`nova-compute` + `libvirtd` + `QEMU/KVM`:** Trực tiếp khởi tạo, quản lý vòng đời tiến trình máy ảo (`qemu-system-x86_64`) và báo cáo tài nguyên host lên Placement.
   * **Network Data Plane (`OVS` hoặc `OVN`):** Chuyển mạch gói tin Layer 2/Layer 3, đóng gói đường hầm (*Overlay Tunnel* VXLAN/Geneve), thực thi NAT và tường lửa *Stateful Firewall* (`conntrack`) tại cổng mạng VM.
4. **Lớp Lưu trữ (*Storage Plane*):**
   * **`cinder-volume` + Storage Backend:** Trực tiếp cắt cấp phát ổ đĩa từ LVM, NFS, SAN hoặc Ceph RBD và kết nối tới Compute Node qua giao thức mạng (`iSCSI`, `FC`, `librbd`).

## 2. Phân tích 4 mô hình triển khai theo Topology
### 2.1. Mô hình All-in-One (1 Host duy nhất)

#### Cấu trúc & Phân bổ thành phần
Toàn bộ 4 lớp kiến trúc nêu trên được cài đặt và chạy đồng thời trên **1 máy chủ duy nhất** (ví dụ: `controller` — `172.16.66.60`).

```mermaid
flowchart TB
    subgraph HOST["Single Host: controller (172.16.66.60)"]
        direction TB
        subgraph L1["1. Infrastructure Backend"]
            DB[("MariaDB :3306")]
            MQ[["RabbitMQ :5672"]]
            MC["Memcached :11211"]
        end

        subgraph L2["2. Control Plane (APIs & Schedulers)"]
            KS["Keystone :5000"]
            PL["Placement :8778"]
            GL["Glance :9292"]
            NV_CTL["nova-api :8774<br/>nova-scheduler / nova-conductor"]
            NT_CTL["neutron-server :9696<br/>+ L3 / DHCP / Metadata Agents"]
            CD_CTL["cinder-api :8776 / cinder-scheduler"]
        end

        subgraph L3["3. Compute, Network & Storage Data Plane"]
            NV_CMP["nova-compute + libvirtd + QEMU/KVM"]
            OVS["Open vSwitch (br-int, br-ex)"]
            CD_VOL["cinder-volume (LVM VG: cinder-volumes)"]
        end

        L2 <-->|"127.0.0.1 (SQL / Cache)"| L1
        NV_CTL <-->|"127.0.0.1 (AMQP RPC)"| MQ
        NT_CTL <-->|"127.0.0.1 (AMQP RPC)"| MQ
        CD_CTL <-->|"127.0.0.1 (AMQP RPC)"| MQ
        MQ <-->|"127.0.0.1 (RPC)"| NV_CMP
        MQ <-->|"127.0.0.1 (RPC)"| OVS
        MQ <-->|"127.0.0.1 (RPC)"| CD_VOL
        NV_CMP ---|"tap device"| OVS
        NV_CMP ---|"Local LVM / Loopback"| CD_VOL
    end
```

#### Luồng hoạt động  (Tạo một VM có gắn Volume)
1. **Giao tiếp nội hạt (*Loopback Communication*):** Mọi cuộc gọi HTTP REST API, truy vấn SQL và bản tin AMQP đều đi qua địa chỉ nội bộ (`127.0.0.1` hoặc `172.16.66.60`). Không có lưu lượng gói tin mạng ảo nào rời khỏi card mạng vật lý để sang hypervisor khác.
2. **Luồng cấp phát Compute & Storage:**
   * `nova-api` xác thực token qua Keystone, kiểm tra Quota và gọi `nova-scheduler`.
   * `nova-scheduler` hỏi Placement (`GET /allocation_candidates`), nhận về duy nhất 1 ứng viên là chính host `controller`, thực hiện ghi giữ chỗ (`PUT /allocations/{vm_uuid}`).
   * `nova-conductor` gửi lệnh RPC qua RabbitMQ tới `nova-compute` (nằm trên cùng máy).
   * `nova-compute` tải image từ `/var/lib/glance/images` (cục bộ), gọi Neutron tạo port trên `br-int`, ánh xạ LV từ nhóm `cinder-volumes` qua `libvirt` và khởi chạy tiến trình QEMU.
3. **Luồng mạng gói tin:** VM gửi gói tin qua card ảo `tap` vào `br-int`, đi qua namespace `qrouter-<uuid>` (nằm ngay trên cùng host) để thực hiện SNAT/DNAT và đẩy thẳng ra cầu `br-ex` nối ra mạng vật lý.

#### Phân tích kỹ thuật & Hạn chế
* **Ưu điểm:** Tiết kiệm phần cứng tối đa, loại bỏ hoàn toàn các lỗi phức tạp về đồng bộ thời gian NTP, firewall liên node hay cấu hình tunnel VXLAN; lý tưởng để học sâu kiến trúc từng dịch vụ.
* **Hạn chế cốt lõi:**
  * **Single Point of Failure (SPOF):** Máy chủ vật lý/VM gặp sự cố đồng nghĩa toàn bộ Control Plane và toàn bộ VM đều chết theo.
  * **Tranh chấp tài nguyên (*Resource Contention*):** `mysqld`, `beam.smp` (RabbitMQ) và các tiến trình Python WSGI tranh chấp trực tiếp CPU, RAM và Disk IOPS với máy ảo của người dùng.
  * **Không thể thực hành nghiệp vụ cụm:** Không có host thứ hai để thực hiện *Cold Migration*, *Live Migration* hay *Evacuate*.

### 2.2. Mô hình Multi-Node cơ bản (1 Controller + N Compute / Storage)

#### Cấu trúc & Phân bổ thành phần
Mô hình này tách biệt hoàn toàn **tầng điều khiển** ra khỏi **tầng chạy máy ảo**. Xét trên hệ thống lab 3 máy chủ:
* **`controller` (`172.16.66.60`):** Chạy toàn bộ Infrastructure Backend, Control Plane, Network L3/DHCP tập trung và kiêm Storage Backend (`cinder-volume` + LVM iSCSI Target).
* **`compute59` (`172.16.66.59`) & `compute58` (`172.16.66.58`):** Chỉ cài đặt các thành phần nhẹ của Data Plane (`nova-compute`, `libvirtd/KVM`, `neutron-openvswitch-agent` hoặc `ovn-controller`, `open-iscsi`/`os-brick`). **Không cài MariaDB, RabbitMQ, Keystone hay các API server.**

```mermaid
flowchart LR
    subgraph CTRL["Controller Node (172.16.66.60)"]
        direction TB
        DB[("MariaDB :3306")]
        MQ[["RabbitMQ :5672"]]
        APIS["Keystone :5000 | Placement :8778 | Glance :9292<br/>nova-api :8774 | nova-scheduler | nova-conductor<br/>neutron-server :9696 | cinder-api :8776"]
        NET_CTL["L3 Agent (qrouter) + DHCP Agent (qdhcp)<br/>+ Metadata Agent + br-int + br-tun + br-ex"]
        STG_CTL["cinder-volume + tgt / lio<br/>(iSCSI Target :3260)"]
        APIS <--> DB
        APIS <--> MQ
    end

    subgraph COMP1["Compute Node 1 (172.16.66.59)"]
        direction TB
        NC1["nova-compute + libvirtd/KVM"]
        OVS1["OVS Agent + br-int + br-tun<br/>(VTEP IP: .59)"]
        ISCSI1["open-iscsi / os-brick"]
    end

    subgraph COMP2["Compute Node 2 (172.16.66.58)"]
        direction TB
        NC2["nova-compute + libvirtd/KVM"]
        OVS2["OVS Agent + br-int + br-tun<br/>(VTEP IP: .58)"]
        ISCSI2["open-iscsi / os-brick"]
    end

    MQ <-->|"AMQP RPC (TCP 5672)"| NC1
    MQ <-->|"AMQP RPC (TCP 5672)"| NC2
    MQ <-->|"AMQP RPC (TCP 5672)"| OVS1
    MQ <-->|"AMQP RPC (TCP 5672)"| OVS2
    NC1 -->|"HTTP GET Image (TCP 9292)"| APIS
    NC2 -->|"HTTP GET Image (TCP 9292)"| APIS
    OVS1 <==>|"VXLAN Tunnel (UDP 4789) - East-West"| OVS2
    OVS1 <==>|"VXLAN Tunnel (UDP 4789) - North-South"| NET_CTL
    STG_CTL -.->|"iSCSI Block I/O (TCP 3260)"| ISCSI1
    STG_CTL -.->|"iSCSI Block I/O (TCP 3260)"| ISCSI2
```

#### Luồng hoạt động chi tiết trong mô hình Multi-Node

1. **Luồng bảo mật Database thông qua `nova-conductor`:**
   * Trên `compute59` và `compute58`, file `/etc/nova/nova.conf` **tuyệt đối không có mục `[database]`**.
   * Khi `nova-compute` trên `.59` hoàn tất khởi động một VM và cần cập nhật trạng thái từ `BUILD` sang `ACTIVE`, nó gửi bản tin RPC tới `nova-conductor` trên `.60` qua RabbitMQ (`5672`). Chỉ `nova-conductor` mới có quyền ghi vào MariaDB. Nếu một Compute Node bị kẻ tấn công chiếm quyền điều khiển, kẻ tấn công không có thông tin đăng nhập trực tiếp vào cơ sở dữ liệu trung tâm.

2. **Luồng lưu lượng mạng Đông – Tây (*East-West Traffic*: VM1 trên `.59` ping VM2 trên `.58`):**
   * Gói tin từ VM1 đi qua card ảo `tap` vào cầu tích hợp `br-int` trên `.59`, được gắn thẻ VLAN nội bộ cục bộ (*Local VLAN ID*).
   * Gói tin chuyển sang cầu đường hầm `br-tun`, tại đây Open vSwitch thay thẻ VLAN cục bộ bằng **VNI (VXLAN Network Identifier)**, bọc thêm header **VXLAN (UDP port `4789`)** và header IP bên ngoài với nguồn là `172.16.66.59` và đích là `172.16.66.58`.
   * Gói tin đi thẳng qua switch vật lý từ `.59` sang `.58` (**không đi vòng qua Controller `.60`**). Tại `.58`, `br-tun` gỡ vỏ VXLAN, đổi lại Local VLAN ID trên `br-int` của `.58` và đẩy vào card mạng của VM2.

3. **Luồng lưu lượng mạng Bắc – Nam (*North-South Traffic*: VM1 trên `.59` đi Internet hoặc nhận Floating IP):**
   * Với kiến trúc ML2 + OVS L3 tập trung, Default Gateway của subnet nội bộ nằm trong namespace `qrouter-<uuid>` trên **Controller (`.60`)**.
   * Gói tin từ VM1 trên `.59` được đóng gói VXLAN gửi về `.60`. Trên `.60`, gói tin đi vào `qrouter-<uuid>`, thực hiện dịch địa chỉ **SNAT** (đổi IP nội bộ thành IP cổng ngoài của router) hoặc **DNAT 1-1** (nếu dùng Floating IP), rồi thoát ra ngoài qua cầu `br-ex`.

4. **Luồng dịch chuyển máy ảo giữa 2 Compute Node (`.59` $\leftrightarrow$ `.58`):**
   * **Cold Migration:** `nova-compute` trên `.59` tắt VM, sao chép toàn bộ thư mục `/var/lib/nova/instances/<uuid>/` sang `.58` qua SSH/SCP, cập nhật bản ghi `allocation` trên Placement và bật lại VM trên `.58`.
   * **Block Live Migration:** Hai tiến trình `libvirtd` trên `.59` và `.58` mở kênh truyền TCP trực tiếp (cổng `49152–49215`), vừa sao chép tuần tự các block đĩa qcow2, vừa đồng bộ lặp các trang nhớ RAM (*dirty memory pages*) cho tới khi sai khác đủ nhỏ thì tạm dừng VM vài mili-giây để chuyển quyền điều khiển sang `.58`.

#### Đánh giá & Điểm nghẽn còn tồn tại
* **Giải quyết được:** Tách biệt tài nguyên tính toán, dễ dàng mở rộng thêm Compute Node mới (`compute57`, `compute56`...) và hỗ trợ di chuyển VM để bảo trì từng máy chủ vật lý.
* **Điểm nghẽn (*Bottlenecks*) & Rủi ro:**
  * **Controller vẫn là SPOF:** Nếu node `.60` sập, toàn bộ API, lập lịch, DHCP, Metadata và định tuyến North-South qua `qrouter` đều ngưng trệ.
  * **iSCSI đơn lẻ trên `.60`:** Nếu ổ đĩa LVM trên `.60` gặp sự cố, toàn bộ volume của VM trên cả `.59` và `.58` đều mất kết nối I/O.

### 2.3. Mô hình High Availability — HA Multi-Controller (Chuẩn Production)

#### Cấu trúc & Phân bổ thành phần
Để đáp ứng cam kết SLA (99.95% – 99.99%) tại các Cloud Provider hoặc doanh nghiệp lớn, mọi điểm chết đơn (SPOF) đều bị loại bỏ:
* **Tầng Control Plane (Tối thiểu 3 Controller Nodes — số lẻ):** Chạy đồng thời ở chế độ **Active-Active** cho các dịch vụ không trạng thái (*Stateless APIs*) và đồng bộ cụm cho các dịch vụ có trạng thái (*Stateful Backend*).
* **Tầng Load Balancing & VIP:** **Keepalived** + **HAProxy** chạy trực tiếp trên cả 3 Controller.
* **Tầng Compute & Distributed Network:** Nhiều Compute Node chạy `nova-compute` và **OVN (`ovn-controller`)** — định tuyến phân tán ngay tại từng Compute Node thay vì dồn cổ chai về Controller.
* **Tầng Shared Distributed Storage:** Cụm **Ceph Storage** (tối thiểu 3 Monitor + 3 OSD Nodes) cung cấp lưu trữ khối phân tán qua giao thức RADOS (`librbd`).

```mermaid
flowchart TB
    CLIENT["Clients / Horizon / CLI / Compute Nodes"]

    subgraph VIP_ZONE["Tầng Cân bằng tải & Virtual IP (Active-Passive VRRP + Active-Active LB)"]
        VIP["Keepalived VIP: 172.16.66.100 (Internal) / Public VIP<br/>+ HAProxy Load Balancer (HTTP :5000/:8774/:9696, SQL :3306, AMQP :5672)"]
    end

    subgraph CTRL_HA["Cụm 3 Controller Nodes (Active-Active Control Plane)"]
        direction LR
        subgraph C1["Controller 1 (.61)"]
            API1["OpenStack APIs + Scheduler + Conductor"]
            DB1[("MariaDB Galera 1")]
            MQ1[["RabbitMQ Node 1"]]
            OVN1["OVN NB/SB DB (Raft 1) + northd"]
        end
        subgraph C2["Controller 2 (.62)"]
            API2["OpenStack APIs + Scheduler + Conductor"]
            DB2[("MariaDB Galera 2")]
            MQ2[["RabbitMQ Node 2"]]
            OVN2["OVN NB/SB DB (Raft 2) + northd"]
        end
        subgraph C3["Controller 3 (.63)"]
            API3["OpenStack APIs + Scheduler + Conductor"]
            DB3[("MariaDB Galera 3")]
            MQ3[["RabbitMQ Node 3"]]
            OVN3["OVN NB/SB DB (Raft 3) + northd"]
        end

        DB1 <-->|"Galera wsrep Sync"| DB2
        DB2 <-->|"Galera wsrep Sync"| DB3
        MQ1 <-->|"Raft Quorum Queues"| MQ2
        MQ2 <-->|"Raft Quorum Queues"| MQ3
    end

    subgraph DATA_PLANE["Tầng Compute & Lưu trữ Phân tán"]
        direction LR
        COMP1["Compute 1 (.59)<br/>nova-compute + ovn-controller"]
        COMP2["Compute 2 (.58)<br/>nova-compute + ovn-controller"]
        CEPH[("Ceph Storage Cluster (3+ MON / 3+ OSD)<br/>Pools: images (Glance) | volumes (Cinder) | vms (Nova)")]
    end

    CLIENT -->|"API Request"| VIP
    VIP --> API1
    VIP --> API2
    VIP --> API3
    COMP1 <-->|"API & RPC qua VIP"| VIP
    COMP2 <-->|"API & RPC qua VIP"| VIP
    COMP1 <==>|"librbd (Native RADOS - TCP 6789/6800+)"| CEPH
    COMP2 <==>|"librbd (Native RADOS - TCP 6789/6800+)"| CEPH
    CTRL_HA <==>|"Glance / Cinder librbd"| CEPH
```

#### Luồng hoạt động & Cơ chế tự phục hồi khi có sự cố (Failover Flow)

1. **Luồng định tuyến yêu cầu qua VIP & HAProxy:**
   * Toàn bộ endpoint trong Keystone (Public, Internal, Admin) và chuỗi kết nối `transport_url`, `database connection` đều trỏ về địa chỉ **Internal VIP (`172.16.66.100`)** thay vì IP vật lý của từng Controller.
   * **Keepalived** sử dụng giao thức **VRRP** (gửi gói tin quảng bá multicast/unicast mỗi 1 giây) để bầu chọn một node làm Master giữ địa chỉ VIP.
   * **HAProxy** tại node giữ VIP nhận kết nối và phân tải theo thuật toán `roundrobin` hoặc `leastconn` xuống cả 3 Controller.
   * **Kịch bản sập 1 Controller (ví dụ Controller 1 `.61` mất điện):**
     * Trong vòng **1–3 giây**, Keepalived trên Controller 2 (`.62`) không nhận được gói tin VRRP từ `.61`, lập tức chiếm quyền giữ địa chỉ VIP `172.16.66.100` và phát gói tin *Gratuitous ARP* cập nhật bảng MAC cho switch vật lý.
     * HAProxy trên `.62` phát hiện health-check tới `.61` thất bại và tự động loại `.61` khỏi danh sách backend. Toàn bộ giao dịch API và điều khiển cụm tiếp tục hoạt động bình thường.

2. **Luồng đồng bộ dữ liệu & Chống Split-brain (Quorum Mechanism):**
   * **MariaDB Galera Cluster:** Khi `nova-api` ghi một bản ghi tạo VM mới vào VIP SQL (`:3306`), HAProxy đẩy giao dịch tới một node Galera (ví dụ `.62`). Trước khi lệnh `COMMIT` trả về thành công, Galera nhân bản tập ghi (*writeset*) sang cả `.61` và `.63` để xác nhận không có xung đột khóa (*certification*).
   * **Nguyên tắc Quorum ($N/2 + 1$):** Với 3 node, cụm cần tối thiểu **2 node** sống để đạt quá bán (*Quorum*). Nếu 1 node chết, 2 node còn lại vẫn giữ Quorum và phục vụ ghi bình thường. Nếu 2 node chết (chỉ còn 1 node), node duy nhất còn lại tự động chuyển sang trạng thái *Non-Primary* (khóa quyền ghi) để ngăn chặn dữ liệu bị phân mảnh sai lệch (*Split-brain*).

3. **Luồng lưu trữ thống nhất trên Ceph RBD & Phục hồi VM (Evacuate):**
   * **Cơ chế Copy-on-Write (CoW) khi tạo VM:** Khi người dùng tạo VM từ image Ubuntu trên Glance, Ceph không copy toàn bộ file image 2GB sang pool `vms`, mà chỉ tạo một bản **Clone CoW** trỏ về snapshot gốc trong pool `images` chỉ trong **vài mili-giây**.
   * **Instant Live Migration:** Khi di chuyển VM đang chạy từ `.59` sang `.58`, cả hai node đều kết nối trực tiếp tới cùng một object RBD trên Ceph qua thư viện `librbd`. Nova chỉ cần đồng bộ trạng thái bộ nhớ RAM từ `.59` sang `.58` mà không cần di chuyển một byte ổ đĩa nào.
   * **Evacuate khi một Compute Node chết hẳn:** Giả sử `compute59` (`.59`) cháy bo mạch chủ và tắt ngấm. Quản trị viên (hoặc công cụ giám sát tự động như Masakari) chạy lệnh `openstack server evacuate <vm_uuid>`. Vì toàn bộ ổ đĩa của VM nằm an toàn trên cụm Ceph chứ không nằm trên ổ cứng của `.59`, `nova-compute` trên `compute58` (`.58`) lập tức sinh file XML Libvirt mới, gắn trực tiếp tới đúng RBD image đó trên Ceph và khởi động lại VM trên `.58`.

### 2.4. Mô hình Multi-Cell và Multi-Region (Quy mô lớn / Đa Data Center)

Khi quy mô hạ tầng vượt ngưỡng hàng trăm Compute Node hoặc trải rộng trên nhiều khu vực địa lý, một cụm HA đơn lẻ sẽ gặp giới hạn về băng thông Message Queue và khóa bảng Database. OpenStack giải quyết bằng hai mô hình mở rộng cấp cao:

#### 1. Kiến trúc Multi-Cell (`Nova Cells v2`) — Mở rộng trong cùng một Data Center
* **Vấn đề:** Khi một cụm có 500–1.000 Compute Node cùng bắn bản tin cập nhật trạng thái định kỳ (*periodic tasks*) vào một cụm RabbitMQ và một cụm MariaDB Galera duy nhất, tần suất ghi sẽ gây nghẽn cổ chai (*bottleneck*) nghiêm trọng.
* **Cấu trúc:** Chia các Compute Node thành nhiều nhóm độc lập gọi là **Cell** (`Cell 1`, `Cell 2`, `Cell N`).
  * **Tầng trên (*API / Top Level*):** Dùng chung một cụm Keystone, Glance, Placement, `nova-api`, `nova-scheduler` và database `nova_api` (chứa bảng `cell_mappings` ánh xạ VM thuộc Cell nào).
  * **Tầng dưới (*Cell Level*):** Mỗi Cell sở hữu một cụm **RabbitMQ riêng**, một database **`nova_cellX` riêng** và một nhóm **`nova-conductor` riêng** phục vụ riêng cho 100–200 Compute Node trong Cell đó.

```mermaid
flowchart TB
    subgraph TOP["Top Level (Shared Control Plane)"]
        API["nova-api + nova-scheduler + Placement"]
        APIDB[("nova_api DB<br/>(cell_mappings)")]
        API <--> APIDB
    end

    subgraph CELL1["Cell 1 (Compute 001 - 200)"]
        COND1["nova-conductor (Cell 1)"]
        MQ1[["RabbitMQ (Cell 1)"]]
        DB1[("nova_cell1 DB")]
        COMP_C1["Compute Nodes 001..200"]
        COND1 <--> DB1
        COND1 <--> MQ1
        MQ1 <--> COMP_C1
    end

    subgraph CELL2["Cell 2 (Compute 201 - 400)"]
        COND2["nova-conductor (Cell 2)"]
        MQ2[["RabbitMQ (Cell 2)"]]
        DB2[("nova_cell2 DB")]
        COMP_C2["Compute Nodes 201..400"]
        COND2 <--> DB2
        COND2 <--> MQ2
        MQ2 <--> COMP_C2
    end

    API -->|"RPC qua Cell 1 MQ"| MQ1
    API -->|"RPC qua Cell 2 MQ"| MQ2
```

#### 2. Kiến trúc Multi-Region — Mở rộng đa Trung tâm Dữ liệu (Multi-DC)
* **Cấu trúc:** Triển khai nhiều cụm OpenStack HA **hoàn toàn độc lập** tại các Data Center khác nhau về mặt địa lý (ví dụ: `Region-HN` tại Hà Nội và `Region-HCM` tại TP.HCM).
* **Điểm kết nối duy nhất:** Chỉ chia sẻ chung hệ thống định danh **Keystone** (có thể nhân bản DB hoặc dùng Federation) và giao diện **Horizon** (hiển thị menu chọn Region ở góc trên). Mỗi Region có hệ thống Nova, Neutron, Cinder, Glance, MariaDB và RabbitMQ riêng biệt.
* **Lợi ích:** Cô lập bán kính lỗi (*Blast Radius*) tuyệt đối — nếu một Data Center mất kết nối đường trục quốc gia hoặc gặp sự cố thiên tai, Region ở Data Center còn lại hoàn toàn không bị ảnh hưởng.

## 3. Phân loại theo công cụ triển khai (Deployment Tools)

Để hiện thực hóa các mô hình kiến trúc nêu trên, kỹ sư hạ tầng lựa chọn công cụ triển khai dựa trên sự cân bằng giữa tốc độ, mức độ tự động hóa và khả năng kiểm soát vòng đời:

| Công cụ / Phương pháp | Cơ chế đóng gói & Thực thi | Luồng triển khai & Quản lý cấu hình | Ưu điểm kỹ thuật | Nhược điểm & Giới hạn | Môi trường khuyến nghị |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1. Cài đặt thủ công (`apt` / `dnf`)** | Gói phần mềm `.deb`/`.rpm` từ Ubuntu Cloud Archive hoặc RDO; chạy bằng `systemd` trực tiếp trên OS host. | Sửa tay từng file `/etc/<service>/<service>.conf`, chạy `db_sync` và khởi động từng daemon trên từng node. | Hiểu sâu bản chất kiến trúc, quyền file, database schema, xung đột thư viện và cách bắt bệnh từ log gốc. | Tốn 3–6 giờ/cụm; dễ sai lệch cấu hình giữa các node; nâng cấp (*upgrade*) cực kỳ rủi ro. | **Học tập nền tảng, nghiên cứu kiến trúc lõi.** |
| **2. DevStack** | Clone trực tiếp mã nguồn Git mới nhất (`master`), cài thư viện Python vào hệ thống và chạy tiến trình trong `systemd`. | Khai báo toàn bộ biến trong một file `local.conf` duy nhất và chạy kịch bản `./stack.sh`. | Dựng nhanh toàn bộ cụm trên 1 máy từ mã nguồn mới nhất để test tính năng hoặc debug code. | Không hỗ trợ nâng cấp; trạng thái dễ hỏng sau khi reboot máy chủ; không phản ánh kiến trúc thật. | **OpenStack Developer, CI/CD, kiểm thử mã nguồn.** |
| **3. Kolla-Ansible** | Đóng gói mỗi tiến trình dịch vụ OpenStack thành một **OCI Container** (Docker/Podman) độc lập trên từng host. | Khai báo toàn bộ kiến trúc cụm trong file `inventory` và biến hệ thống trong `/etc/kolla/globals.yml`; Ansible tự render config và chạy container. | Triển khai nhanh (20–40 phút); cô lập thư viện Python tuyệt đối; tích hợp sẵn HA (Galera, RabbitMQ, VIP) và hỗ trợ *Zero-downtime Rolling Upgrade*. | Đòi hỏi kỹ sư làm chủ cả kiến trúc OpenStack lẫn Docker/Podman, mạng container và Jinja2 template của Ansible. | **Chuẩn công nghiệp (Staging & Production Cloud).** |
| **4. OpenStack-Ansible (OSA)** | Dùng Ansible Playbook kết hợp với **LXC (Linux Containers)** để cô lập từng dịch vụ thành các container hệ điều hành nhẹ. | Quản lý qua các file `openstack_user_config.yml` và `user_variables.yml`; Ansible tạo LXC container và cài dịch vụ bên trong. | Cô lập tiến trình cấp OS tốt, ổn định cao cho các hạ tầng lớn vận hành lâu năm. | Thời gian thực thi playbook chậm; kiến trúc mạng LXC phức tạp; cộng đồng hiện nay hẹp hơn Kolla-Ansible. | **Enterprise Production ưu tiên công nghệ LXC.** |
| **5. OpenStack-Helm / Sunbeam** | Đóng gói dịch vụ thành các Pod/StatefulSet chạy trên nền tảng điều phối **Kubernetes** (qua Helm Charts hoặc MicroK8s/Juju). | Quản lý toàn bộ vòng đời qua Helm values và Kubernetes Operator; tận dụng cơ chế tự phục hồi (*self-healing*) của K8s. | Đồng nhất công cụ vận hành cho tổ chức đã chuẩn hóa hạ tầng theo hướng Cloud-Native trên Kubernetes. | Độ phức tạp vận hành rất cao (lồng ảo hóa mạng và lưu trữ giữa K8s và OpenStack). | **Hạ tầng Cloud-Native chuẩn hóa trên Kubernetes.** |


## 4. Bảng đối chiếu & Các đánh đổi kỹ thuật (*Trade-offs*)

| Tiêu chí đánh giá | All-in-One (Cài tay) | Multi-Node (Cài tay) | Kolla-Ansible (Multi-Node) | Kolla-Ansible (HA + Ceph) |
| :--- | :--- | :--- | :--- | :--- |
| **Số lượng Host tối thiểu** | 1 Host | 3 Host (1 Ctrl + 2 Comp) | 3 Host (1 Ctrl + 2 Comp) | 6+ Host (3 Ctrl + 2 Comp + 3 Ceph) |
| **Đơn vị thực thi dịch vụ** | Tiến trình `systemd` | Tiến trình `systemd` | Docker / Podman Container | Docker / Podman Container |
| **Quản lý cấu hình** | Sửa tay từng file `/etc/` | Sửa tay trên từng máy | Tập trung qua `globals.yml` & `inventory` | Tập trung qua `globals.yml` & `inventory` |
| **Thời gian dựng cụm** | 2 – 4 giờ | 3 – 6 giờ | 20 – 40 phút | 45 – 90 phút |
| **Tính sẵn sàng cao (HA)** | Không (SPOF) | Không (1 Controller) | Không (1 Controller) | **Có (Active-Active + VIP + Quorum)** |
| **Dịch chuyển & Phục hồi VM** | Không | Cold & Block Live Migrate | Cold & Live Migrate | **Đầy đủ (Instant Live Migrate + Evacuate)** |
| **Khả năng mở rộng (*Scale-out*)** | Không | Khó (cài lại trên node mới) | Dễ (thêm IP vào `inventory`) | **Rất tốt (Scale độc lập từng tầng)** |
| **Nâng cấp phiên bản (*Upgrade*)** | Rất khó | Rất rủi ro | Dễ (`kolla-ansible upgrade`) | **Zero-downtime Rolling Upgrade** |

### Các bài toán đánh đổi kỹ thuật cốt lõi (*Engineering Trade-offs*)
1. **Độ sẵn sàng (HA) vs. Độ trễ đồng bộ và Chi phí phần cứng:**
   * Chuyển từ 1 Controller lên 3 Controller HA loại bỏ hoàn toàn thời gian chết khi bảo trì hoặc hỏng phần cứng, nhưng làm tăng gấp 3 chi phí tài nguyên tầng điều khiển và phát sinh độ trễ đồng bộ ghi của MariaDB Galera (*wsrep certification*). Vì vậy, mạng nội bộ giữa 3 Controller bắt buộc phải có băng thông cao và độ trễ thấp (tránh kéo dài 3 Controller qua các đường truyền WAN/VPN độ trễ cao).
2. **Local Storage (LVM) vs. Distributed Storage (Ceph RBD):**
   * LVM cục bộ cho tốc độ truy xuất I/O trực tiếp nhanh và dễ dựng trong lab, nhưng gắn chết dữ liệu vào một máy chủ vật lý (không hỗ trợ *Evacuate* khi host chết).
   * Ceph RBD đảm bảo dữ liệu được nhân bản (thường `size=3`, `min_size=2`) và dùng chung cho toàn cụm, nhưng tiêu tốn gấp 3 lần dung lượng đĩa thô (nếu dùng Replication) và đòi hỏi hạ tầng mạng tách biệt (tối thiểu 10GbE/25GbE cho Public Network và Cluster Replication Network) để tránh nghẽn cổ chai khi Ceph tự phục hồi (*Rebalancing/Recovery*).
3. **OVS truyền thống vs. OVN (*Open Virtual Network*):**
   * ML2 + OVS dễ đọc log và debug trực tiếp bằng các công cụ Linux quen thuộc (`ip netns`, `iptables`, `ovs-vsctl`), nhưng phụ thuộc vào nhiều agent rời rạc qua RabbitMQ và dễ tạo điểm nghẽn lưu lượng North-South tại node chạy L3 Agent.
   * ML2 + OVN loại bỏ hoàn toàn `l3-agent` và `dhcp-agent`, sử dụng cơ sở dữ liệu cụm Raft (`Northbound`/`Southbound DB`) và biên dịch quy tắc định tuyến phân tán xuống từng Compute Node, tối ưu hiệu năng cho cụm quy mô lớn nhưng đòi hỏi kỹ sư nắm vững công cụ chuyên biệt (`ovn-nbctl`, `ovn-sbctl`, `ovn-trace`).
