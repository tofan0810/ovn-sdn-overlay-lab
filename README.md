# Building an SDN Overlay with OVN

Đồ án thực hành môn **Mạng Máy Tính Nâng Cao** — xây dựng mạng ảo hóa đa máy chủ (**SDN Overlay**) bằng **OVN (Open Virtual Network)** trên nền **Open vSwitch (OVS)** và đóng gói **Geneve**.

## Tổng quan kiến trúc

![Sơ đồ mạng OVN Overlay](images/Hinh1_Topo_OVN_TiengViet.png)

Hệ thống gồm 3 máy ảo Ubuntu (`central`, `host1`, `host2`) kết nối qua mạng Underlay (VMware Host-Only `ens37`) và 4 workload (`vm1`–`vm4`) mô phỏng bằng Linux Network Namespaces gắn trực tiếp vào OVS `br-int`.

### Quy hoạch hạ tầng (Underlay)

| Node | Vai trò OVN | NIC 1 (`ens33` - NAT) | NIC 2 (`ens37` - Underlay) | Workload / Giao diện |
| :--- | :--- | :--- | :--- | :--- |
| `central` | NB/SB DB, `ovn-northd`, `ovn-controller`, Gateway Chassis | `192.168.71.128` | `192.168.159.129` | `br-ex` (`172.16.0.1`) |
| `host1` | `ovn-controller` (Chassis) | `192.168.71.129` | `192.168.159.130` | `vm1`, `vm3` |
| `host2` | `ovn-controller` (Chassis) | `192.168.71.130` | `192.168.159.131` | `vm2`, `vm4` |

### Quy hoạch mạng logic (Overlay)

| Workload | Host | Logical Switch | MAC | IP |
| :--- | :--- | :--- | :--- | :--- |
| `vm1` | `host1` | `ls1` (`10.0.1.0/24`) | `00:00:00:00:01:10` | `10.0.1.10` |
| `vm2` | `host2` | `ls1` (`10.0.1.0/24`) | `00:00:00:00:01:20` | `10.0.1.20` |
| `vm3` | `host1` | `ls2` (`10.0.2.0/24`) | `00:00:00:00:02:10` | `10.0.2.10` |
| `vm4` | `host2` | `ls2` (`10.0.2.0/24`) | `00:00:00:00:02:20` | `10.0.2.20` (OVN Native DHCP) |

* **Logical Router `lr1`**: `10.0.1.1` (`ls1`), `10.0.2.1` (`ls2`), `172.16.0.100` (`public` — Gateway trên `central`).
* **NAT**: SNAT qua `172.16.0.100`; DNAT (Floating IP) `172.16.0.110` → `10.0.1.10` (`vm1`).
* **Load Balancer (`lb-web`)**: VIP `10.0.100.100:80` → Backend `10.0.1.10:80` (`vm1`), `10.0.1.20:80` (`vm2`).

---

## Các nội dung & Checkpoint đã hoàn thành

1. **Checkpoint 1 — Cài đặt & kết nối OVN**: Đăng ký 3 chassis vào Southbound DB, `ovn-controller` tự tạo `br-int` và thiết lập full-mesh Geneve tunnels.
2. **Checkpoint 2 — Logical Switch & Geneve Overlay**: Kết nối `vm1`–`vm2` khác host qua `ls1`, phân tích gói tin Geneve trong Wireshark (VNI, ingress/egress `tunnel_key`), kiểm thử MTU 1500 vs 1400.
3. **Checkpoint 3 — Distributed Routing, Gateway & NAT**: Định tuyến đông-tây (`vm1` ↔ `vm3`) trực tiếp trên `host1` với 0 gói Geneve; triển khai SNAT và DNAT (Floating IP) tại gateway chassis `central`.
4. **Checkpoint 4 — Distributed Firewall (Stateful ACL & Port Group)**: Áp dụng ACL trên `pg_web` (`vm3`): cho phép TCP `80` từ mọi nguồn, cho phép ICMP từ `vm1`, chặn và ghi log mọi lưu lượng IPv4 còn lại (`--log`, `from-lport`).
5. **Checkpoint 5 — Native DHCP & L4 Load Balancer**: Cấp phát IP động `10.0.2.20` cho `vm4` không cần DHCP server rời; cân bằng tải HTTP từ `vm4` qua VIP `10.0.100.100:80` và kiểm chứng bảng conntrack.
6. **Checkpoint 6 — Gỡ lỗi bằng `ovn-trace`**: Phân tích chi tiết từng stage của đường đi gói tin bị ACL chặn (`vm2` → `vm3:2222`).

---

## Cấu trúc thư mục

```text
ovn-sdn-overlay-lab/
├── README.md                                  # Tài liệu tổng quan đồ án
├── .gitignore                                 # Loại trừ file tạm và file đề gốc
├── 24127252-24127260-report.pdf               # Báo cáo hoàn chỉnh (PDF)
├── geneve.pcap                                # File bắt gói tin Geneve (Wireshark)
├── Huong_dan_giai_thich_chi_tiet_Lab2_OVN.md  # Ghi chú giải phẫu kiến trúc & từng câu lệnh
└── images/                                    # Toàn bộ ảnh chụp màn hình CP1–CP6 & sơ đồ topology
```

## Tài liệu & Minh chứng

* **Báo cáo chi tiết**: [24127252-24127260-report.pdf](24127252-24127260-report.pdf)
* **Ghi chú giải phẫu lệnh OVN**: [Huong_dan_giai_thich_chi_tiet_Lab2_OVN.md](Huong_dan_giai_thich_chi_tiet_Lab2_OVN.md)
* **File bắt gói tin Geneve**: [geneve.pcap](geneve.pcap)
