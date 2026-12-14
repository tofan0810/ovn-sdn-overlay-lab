# Hướng dẫn & Giải phẫu chi tiết Đồ án Lab 2: SDN Overlay với OVN

Tài liệu này giải thích **đồ án đang xây dựng cái gì** theo từng bước, đồng thời **giải phẫu chi tiết cú pháp và ý nghĩa của từng câu lệnh** trong bài lab.

---

## 1. Bức tranh toàn cảnh: Đồ án này làm gì?

Bạn đang có 3 máy ảo Ubuntu (`central`, `host1`, `host2`) nối với nhau qua mạng vật lý giả lập (**Underlay**). Nhiệm vụ của đồ án là dùng **OVN (Open Virtual Network)** để xây dựng một **mạng đám mây ảo (SDN Overlay)** chạy đè lên 3 máy đó, gồm 5 phần:

1. **Phần 1 — Cài đặt & Kết nối OVN:** Biến `central` thành "Tổng đài điều phối" (chứa cơ sở dữ liệu cấu hình và trình biên dịch), biến `host1` và `host2` thành "Nơi chạy máy ảo". Ba máy tự động tạo các đường hầm **Geneve** nối thông với nhau.
2. **Phần 2 — Switch ảo `ls1` & Đường hầm Geneve:** Tạo 2 "máy ảo con" nhẹ (`vm1` trên `host1`, `vm2` trên `host2`) bằng Linux network namespace. Dù nằm trên 2 máy vật lý khác nhau, nhờ đường hầm Geneve, chúng cắm chung vào 1 Switch ảo `ls1` (`10.0.1.0/24`) và ping được nhau.
3. **Phần 3 — Router ảo `lr1`, Gateway & NAT:** Tạo thêm Switch ảo `ls2` (`10.0.2.0/24`, chứa `vm3`), nối `ls1` và `ls2` qua **Router ảo `lr1`** (định tuyến phân tán). Sau đó giả lập một mạng bên ngoài (`172.16.0.0/24` trên `central`) và cấu hình **SNAT** (cho phép các VM đi ra ngoài bằng IP `172.16.0.100`) và **DNAT** (ánh xạ Floating IP `172.16.0.110` đi thẳng vào `vm1`).
4. **Phần 4 — Tường lửa phân tán (ACL):** Biến `vm3` thành Web Server, dùng **Port Group** và **ACL** để chỉ cho phép cổng TCP `80` từ mọi nơi và `ICMP (ping)` từ `vm1`, chặn toàn bộ lưu lượng IPv4 khác vào `vm3` (kể cả TCP `2222` và ping từ `vm2`).
5. **Phần 5 — Native DHCP & L4 Load Balancer:** Dùng tính năng **DHCP tích hợp sẵn** của OVN để cấp IP động `10.0.2.20` cho `vm4` (không cần dựng DHCP server riêng). Sau đó dựng **Load Balancer** với VIP `10.0.100.100:80` để tự động chia tải lưu lượng từ `ls2` sang 2 web server `vm1` và `vm2`.

### Sơ đồ mạng hoàn chỉnh sau Phần 5

```text
   [host1]                    [host2]                     [central]
  +---------+                +---------+             +-------------------+
  |   vm1   |                |   vm2   |             | Mạng ngoài giả lập|
  |10.0.1.10|                |10.0.1.20|             | br-ex: 172.16.0.1 |
  +----+----+                +----+----+             +---------+---------+
       |                          |                            |
  =====+=========[ ls1 ]==========+=====                       |
                    |                                          |
           [ lr1 (Router ảo + SNAT/DNAT) ]---------------------+
                    |                      (Gateway trên central: 172.16.0.100)
  =====+=========[ ls2 ]==========+=====
       |                          |
  +----+----+                +----+----+
  |   vm3   |                |   vm4   |
  |10.0.2.10|                |10.0.2.20| (xin IP qua DHCP của OVN)
  |(Web+ACL)|                |(gọi VIP)|
  +---------+                +---------+
```

### Quy hoạch IP thực tế trên máy VMware của bạn

| Node | NIC 1 (`ens33` - NAT Internet) | NIC 2 (`ens37` - Underlay) | Giá trị gốc trong đề (VirtualBox) |
| --- | --- | --- | --- |
| `central` | `192.168.71.128` | `192.168.159.129` | `enp0s8` / `192.168.56.10` |
| `host1` | `192.168.71.129` | `192.168.159.130` | `enp0s8` / `192.168.56.11` |
| `host2` | `192.168.71.130` | `192.168.159.131` | `enp0s8` / `192.168.56.12` |

---

## 2. Giải phẫu kiến trúc 4 thành phần của OVN

```text
[Bạn gõ ovn-nbctl] ---> (NB DB :6641) ---> [ovn-northd] ---> (SB DB :6642)
                                                                   |
                            +--------------------------------------+
                            v
                    [ovn-controller] (chạy trên từng host)
                            |
                            v
                      [OVS br-int] (cài luật OpenFlow & đường hầm Geneve)
```

- **Northbound DB (NB DB):** Cơ sở dữ liệu chứa **ý định logic** (tạo switch nào, router nào, luật firewall nào). Giao tiếp bằng lệnh **`ovn-nbctl`**.
- **`ovn-northd`:** Trình biên dịch chạy trên `central`, tự động đọc NB DB rồi dịch thành các luồng logic (**Logical Flows**) ghi vào Southbound DB.
- **Southbound DB (SB DB):** Cơ sở dữ liệu chứa **bản vẽ kỹ thuật** (Logical Flows, danh sách chassis, port đang gắn ở host nào). Giao tiếp bằng lệnh **`ovn-sbctl`**.
- **`ovn-controller`:** Agent chạy trên mọi host (`central`, `host1`, `host2`), đọc bản vẽ từ SB DB và dịch thành các quy tắc **OpenFlow** cài trực tiếp vào switch ảo `br-int` của Open vSwitch (OVS).

---

## 3. Giải phẫu chi tiết cú pháp lệnh theo từng Phần

### Phần 1 — Cài đặt và kết nối OVN

#### 1. Đặt hostname & Cài đặt gói
```bash
sudo hostnamectl set-hostname central
```
- `hostnamectl set-hostname <tên>`: Đổi tên máy (hostname) của hệ điều hành để phân biệt 3 node khi cấu hình và gỡ lỗi.

```bash
# [central]
sudo apt install -y ovn-central ovn-host openvswitch-switch tcpdump
# [host1] [host2]
sudo apt install -y ovn-host openvswitch-switch tcpdump curl netcat-openbsd isc-dhcp-client
```
- `ovn-central`: Cài đặt Northbound DB, Southbound DB và `ovn-northd` (chỉ chạy trên `central`).
- `ovn-host`: Cài đặt `ovn-controller` (chạy trên cả `host1`, `host2`, và cả `central` vì `central` kiêm vai trò gateway chassis).
- `openvswitch-switch`: Cài đặt Open vSwitch (OVS) — tầng Data Plane thực thi gói tin.
- `tcpdump`, `curl`, `netcat-openbsd`, `isc-dhcp-client`: Bộ công cụ bắt gói tin, gọi HTTP, test cổng TCP, và xin DHCP cho các bước kiểm thử ở Phần 2–5.

#### 2. Mở cổng kết nối cho NB DB và SB DB
```bash
sudo ovn-nbctl set-connection ptcp:6641:0.0.0.0
sudo ovn-sbctl set-connection ptcp:6642:0.0.0.0
sudo ss -ltnp | grep -E '6641|6642'
```
- `set-connection ptcp:<port>:<ip>`:
  - `ptcp`: **Passive TCP** — bảo cơ sở dữ liệu mở cổng TCP chờ kết nối đến.
  - `6641`: Cổng chuẩn của Northbound DB; `6642`: Cổng chuẩn của Southbound DB.
  - `0.0.0.0`: Lắng nghe trên mọi địa chỉ IP của máy `central` để `host1` và `host2` kết nối vào được.
- `ss -ltnp`: Liệt kê socket đang lắng nghe (`-l`: listening, `-t`: TCP, `-n`: hiện số port thay vì tên dịch vụ, `-p`: hiện tên tiến trình).

#### 3. Cấu hình `ovn-controller` trên mỗi host qua OVSDB
```bash
ENCAP_IP=192.168.159.130
NAME=host1
sudo ovs-vsctl set open_vswitch . \
  external_ids:ovn-remote=tcp:192.168.159.129:6642 \
  external_ids:ovn-encap-type=geneve \
  external_ids:ovn-encap-ip=$ENCAP_IP \
  external_ids:system-id=$NAME
sudo systemctl restart ovn-controller
```
- `ovs-vsctl set open_vswitch . <khóa>=<giá trị>`: Ghi tham số cấu hình vào bảng gốc (`open_vswitch`, dòng `.`) trong cơ sở dữ liệu cục bộ của OVS. `ovn-controller` sẽ đọc các giá trị trong cột `external_ids`:
  - `ovn-remote=tcp:192.168.159.129:6642`: Địa chỉ SB DB trên `central` mà `ovn-controller` phải kết nối tới.
  - `ovn-encap-type=geneve`: Giao thức đóng gói đường hầm Overlay (Geneve chạy trên UDP port `6081`).
  - `ovn-encap-ip=$ENCAP_IP`: Địa chỉ IP của chính node này trên mạng Underlay (`ens37`) dùng làm đầu cuối đường hầm.
  - `system-id=$NAME`: Tên định danh duy nhất của chassis trong OVN (`central`, `host1`, `host2`).

#### 4. Kiểm tra kết nối
- `sudo ovn-sbctl show`: Hiển thị toàn bộ các chassis đã đăng ký vào SB DB, IP đường hầm (`Encap geneve`) và các cổng (port) đang gắn trên từng chassis.
- `sudo ovs-vsctl show`: Hiển thị các bridge OVS cục bộ trên host. `ovn-controller` sẽ tự động tạo bridge tích hợp tên `br-int` và các cổng tunnel dạng `ovn-<tên>-0` (type `geneve`).

---

### Phần 2 — Logical Switch và Đường hầm Geneve

#### 1. Giải phẫu script `add-vm.sh` (tạo "VM" nhẹ bằng Network Namespace)
```bash
#!/bin/bash
# usage: sudo ./add-vm.sh <name> <ovn-lport> <mac> <ip/prefix|dhcp> [gateway]
set -e
NAME=$1; LPORT=$2; MAC=$3; IP=$4; GW=$5
ip netns add $NAME
ovs-vsctl add-port br-int $NAME -- set interface $NAME type=internal \
  external_ids:iface-id=$LPORT
ip link set $NAME netns $NAME
ip netns exec $NAME ip link set lo up
ip netns exec $NAME ip link set $NAME address $MAC mtu 1400 up
if [ "$IP" != "dhcp" ]; then
  ip netns exec $NAME ip addr add $IP dev $NAME
  [ -n "$GW" ] && ip netns exec $NAME ip route add default via $GW
fi
```
Giải thích từng dòng:
- `set -e`: Dừng script ngay lập tức nếu có bất kỳ lệnh nào báo lỗi.
- `NAME=$1; LPORT=$2; MAC=$3; IP=$4; GW=$5`: Nhận 5 tham số đầu vào khi gọi script (tên namespace, tên logical port trong OVN, địa chỉ MAC, IP/prefix hoặc chữ `dhcp`, và default gateway tùy chọn).
- `ip netns add $NAME`: Tạo một **network namespace** mới (một môi trường mạng độc lập hoàn toàn với bảng định tuyến và card mạng riêng, đóng vai trò như một VM).
- `ovs-vsctl add-port br-int $NAME -- set interface $NAME type=internal external_ids:iface-id=$LPORT`:
  - Tạo một cổng mạng ảo nội bộ (`type=internal`) tên `$NAME` gắn vào bridge `br-int` của OVS.
  - `external_ids:iface-id=$LPORT`: **Mắt xích quan trọng nhất!** Nói cho `ovn-controller` biết: *"Cổng vật lý `$NAME` này chính là hiện thân của Logical Port `$LPORT` đã khai báo trên NB DB"*. Khi khớp tên, `ovn-controller` sẽ tự động gắn (bind) port đó vào chassis này.
- `ip link set $NAME netns $NAME`: Đưa đầu dây của cổng `$NAME` vào bên trong "phòng" namespace `$NAME`.
- `ip netns exec $NAME ...`: Thực thi lệnh bên trong namespace `$NAME`.
  - `ip link set lo up`: Bật giao diện loopback (`127.0.0.1`).
  - `ip link set $NAME address $MAC mtu 1400 up`: Gán địa chỉ MAC giả lập, đặt **MTU = 1400** (thấp hơn mức chuẩn 1500 để chừa chỗ cho phần header đóng gói của Geneve khi đi qua mạng Underlay), và bật card mạng lên (`up`).
- `if [ "$IP" != "dhcp" ]; then ... fi`: Nếu tham số `$IP` không phải là `dhcp`, tiến hành gán IP tĩnh (`ip addr add`) và nếu có `$GW` thì thêm đường định tuyến mặc định (`ip route add default via $GW`).

#### 2. Khai báo Logical Switch và Logical Port (`ovn-nbctl`)
```bash
sudo ovn-nbctl ls-add ls1
sudo ovn-nbctl lsp-add ls1 ls1-vm1
sudo ovn-nbctl lsp-set-addresses     ls1-vm1 "00:00:00:00:01:10 10.0.1.10"
sudo ovn-nbctl lsp-set-port-security ls1-vm1 "00:00:00:00:01:10 10.0.1.10"
```
- `ls-add <tên_switch>`: Tạo một Logical Switch mới (tên `ls1`).
- `lsp-add <tên_switch> <tên_port>`: Tạo một Logical Switch Port (`ls1-vm1`) thuộc về switch `ls1`.
- `lsp-set-addresses <port> "<MAC> <IP>"`: Khai báo cho OVN biết cặp MAC và IP gắn với port này (OVN dùng thông tin này để tự trả lời ARP và định hướng gói tin mà không cần broadcast mù quáng).
- `lsp-set-port-security <port> "<MAC> <IP>"`: Bật bảo mật cổng — chỉ cho phép gói tin xuất phát từ port này nếu đúng cặp MAC/IP đã đăng ký (chống giả mạo IP/MAC spoofing).

#### 3. Kiểm thử & Soi bảng Southbound / OpenFlow
- `sudo tcpdump -i ens37 -nn -vv udp port 6081`: Bắt gói tin trên card Underlay (`ens37`), `-nn` không phân giải tên miền/port, `-vv` hiển thị rất chi tiết (để nhìn thấy VNI và Geneve option), lọc đúng giao thức Geneve (`udp port 6081`).
- `sudo tcpdump -i ens37 -nn -w ~/geneve.pcap udp port 6081 -c 20`: Ghi lại (`-w`) đúng 20 gói tin (`-c 20`) ra file `~/geneve.pcap` để mở bằng Wireshark.
- `sudo ovn-sbctl --columns=external_ids,tunnel_key list Datapath_Binding`: Xem bảng `Datapath_Binding` trong SB DB — giá trị `tunnel_key` của một switch/router chính là **VNI** được nhét vào header Geneve.
- `sudo ovn-sbctl --columns=logical_port,tunnel_key,chassis list Port_Binding`: Xem bảng `Port_Binding` — `tunnel_key` của từng port chính là giá trị nằm trong **Geneve Option (class `0x0102`)** để host nhận biết gói tin đến từ port nào và đi tới port nào.
- `sudo ovn-sbctl lflow-list ls1 | head -40`: Liệt kê 40 dòng đầu tiên của các **Logical Flow** thuộc switch `ls1` do `ovn-northd` sinh ra.
- `sudo ovs-ofctl dump-flows br-int`: Xem các quy tắc **OpenFlow** thực tế mà `ovn-controller` đã biên dịch và cài vào switch `br-int`.

---

### Phần 3 — Logical Router, Gateway và NAT

#### 1. Tạo Logical Router & Đấu nối vào Switch
```bash
sudo ovn-nbctl lr-add lr1
sudo ovn-nbctl lrp-add lr1 lr1-ls1 00:00:00:00:ff:01 10.0.1.1/24
sudo ovn-nbctl lrp-add lr1 lr1-ls2 00:00:00:00:ff:02 10.0.2.1/24

sudo ovn-nbctl lsp-add ls1 ls1-lr1 -- lsp-set-type ls1-lr1 router \
  -- lsp-set-addresses ls1-lr1 router -- lsp-set-options ls1-lr1 router-port=lr1-ls1
```
- `lr-add lr1`: Tạo Logical Router `lr1`.
- `lrp-add <router> <tên_router_port> <MAC> <IP/prefix>`: Tạo cổng trên router (`lr1-ls1`) với địa chỉ MAC và IP đóng vai trò Default Gateway cho subnet (`10.0.1.1/24`).
- Đấu nối Router với Switch bằng cặp lệnh `--` (chạy gộp nhiều lệnh `ovn-nbctl` trong một giao dịch):
  - `lsp-add ls1 ls1-lr1`: Tạo một port trên switch `ls1`.
  - `lsp-set-type ls1-lr1 router`: Đánh dấu port này thuộc loại kết nối tới router (không phải nối tới VM).
  - `lsp-set-addresses ls1-lr1 router`: Bảo OVN tự lấy địa chỉ MAC/IP từ port của router tương ứng.
  - `lsp-set-options ls1-lr1 router-port=lr1-ls1`: Chỉ định rõ đầu dây bên kia của `ls1-lr1` nối vào `lr1-ls1` trên `lr1`.

#### 2. Tạo cầu nối mạng ngoài trên `central` (`br-ex` & `localnet`)
```bash
# [central]
sudo ovs-vsctl add-br br-ex
sudo ovs-vsctl set open_vswitch . external_ids:ovn-bridge-mappings=physnet1:br-ex
sudo ip addr add 172.16.0.1/24 dev br-ex
sudo ip link set br-ex up
```
- `ovs-vsctl add-br br-ex`: Tạo một OVS bridge mới tên `br-ex` (External Bridge) đóng vai trò mạng vật lý bên ngoài giả lập.
- `external_ids:ovn-bridge-mappings=physnet1:br-ex`: Ánh xạ tên mạng logic `physnet1` vào bridge thật `br-ex` trên máy `central`.

```bash
# [central]
sudo ovn-nbctl ls-add public
sudo ovn-nbctl lsp-add public public-localnet -- lsp-set-type public-localnet localnet \
  -- lsp-set-addresses public-localnet unknown \
  -- lsp-set-options public-localnet network_name=physnet1
```
- Tạo switch `public` và gắn một port loại **`localnet`** (`lsp-set-type ... localnet`) với `network_name=physnet1`. Port `localnet` là cầu nối giúp `br-int` (mạng ảo OVN) đi xuyên ra `br-ex` (mạng ngoài).

#### 3. Gateway Chassis, Default Route & NAT
```bash
sudo ovn-nbctl lrp-add lr1 lr1-public 00:00:00:00:ff:03 172.16.0.100/24
sudo ovn-nbctl lrp-set-gateway-chassis lr1-public central 10
sudo ovn-nbctl lr-route-add lr1 0.0.0.0/0 172.16.0.1
```
- `lrp-set-gateway-chassis lr1-public central 10`: Gắn cố định (pin) cổng gateway `lr1-public` chạy trên chassis `central` với độ ưu tiên (priority) là `10`. Mọi lưu lượng ra/vào mạng ngoài và xử lý NAT đều tập trung về `central`.
- `lr-route-add lr1 0.0.0.0/0 172.16.0.1`: Thêm định tuyến mặc định (default route) trên `lr1`, đẩy mọi lưu lượng đi ra ngoài tới `172.16.0.1` (`br-ex`).

```bash
sudo ovn-nbctl lr-nat-add lr1 snat 172.16.0.100 10.0.0.0/16
sudo ovn-nbctl lr-nat-add lr1 dnat_and_snat 172.16.0.110 10.0.1.10
sudo ovn-nbctl lr-nat-list lr1
```
- `lr-nat-add <router> <loại_NAT> <External_IP> <Logical_IP>`:
  - `snat 172.16.0.100 10.0.0.0/16`: **Source NAT** — mọi gói tin có IP nguồn thuộc dải `10.0.0.0/16` khi đi ra ngoài qua gateway sẽ được đổi IP nguồn thành `172.16.0.100`.
  - `dnat_and_snat 172.16.0.110 10.0.1.10`: **Floating IP (1-to-1 NAT)** — chiều đi vào `172.16.0.110` sẽ được DNAT thành `10.0.1.10` (`vm1`), và chiều `vm1` đi ra sẽ được SNAT thành `172.16.0.110`.

---

### Phần 4 — ACL như một Tường lửa phân tán (Distributed Firewall)

#### 1. Tạo Port Group & Thêm luật ACL
```bash
sudo ovn-nbctl pg-add pg_web ls2-vm3
sudo ovn-nbctl --log --severity=warning --name=web-deny \
  acl-add pg_web to-lport 1000 'outport == @pg_web && ip4' drop
sudo ovn-nbctl acl-add pg_web to-lport 1001 \
  'outport == @pg_web && ip4 && tcp.dst == 80' allow-related
sudo ovn-nbctl acl-add pg_web to-lport 1001 \
  'outport == @pg_web && ip4 && icmp4 && ip4.src == 10.0.1.10' allow-related
```
Giải phẫu từng thành phần:
- `pg-add pg_web ls2-vm3`: Gom các port cần áp dụng chung luật bảo mật vào một nhóm (**Port Group**) tên `pg_web` (ở đây chứa `ls2-vm3`).
- Cấu trúc lệnh `acl-add`:
  `acl-add <entity> <direction> <priority> <match> <action>`
  - `<entity>`: Áp dụng lên `pg_web` (hoặc tên logical switch).
  - `<direction>`:
    - `to-lport`: Lọc lưu lượng **đi TỚI** logical port (tức là gói tin đi vào VM). Biểu thức match dùng `outport == @pg_web`.
    - `from-lport`: Lọc lưu lượng **đi TỪ** logical port ra (tức là gói tin từ VM gửi đi). Biểu thức match dùng `inport == ...`.
  - `<priority>`: Độ ưu tiên (số lớn hơn được xét **trước**). Ở đây `1001` (cho phép) được xét trước `1000` (chặn mặc định).
  - `<match>`: Biểu thức điều kiện (ví dụ: `tcp.dst == 80` là cổng đích TCP 80; `icmp4 && ip4.src == 10.0.1.10` là gói ping có IP nguồn từ `vm1`).
  - `<action>`:
    - `drop`: Vứt bỏ gói tin.
    - `allow-related`: Cho phép gói tin đi qua **và** lưu trạng thái vào **conntrack** (stateful) để tự động cho phép các gói tin phản hồi (return traffic) đi chiều ngược lại.
- `--log --severity=warning --name=web-deny`: Ghi log vào `/var/log/ovn/ovn-controller.log` trên host chứa port bị chặn (`host1`), gắn nhãn `web-deny` với mức cảnh báo `warning`.

#### 2. Kiểm tra Conntrack & Log
- `sudo grep web-deny /var/log/ovn/ovn-controller.log | tail -5`: Xem 5 dòng log cuối cùng của các gói tin bị luật `web-deny` chặn.
- `sudo ovs-appctl dpctl/dump-conntrack | grep 10.0.2.10`: Xem bảng theo dõi trạng thái kết nối (**conntrack**) trong kernel Linux trên `host1` liên quan tới IP `10.0.2.10`.

---

### Phần 5 — Native DHCP và L4 Load Balancer

#### 1. Tạo tùy chọn DHCP và gắn vào Port
```bash
DHCP=$(sudo ovn-nbctl create DHCP_Options cidr=10.0.2.0/24 \
  options='"lease_time"="3600" "router"="10.0.2.1" "server_id"="10.0.2.1" "server_mac"="00:00:00:00:ff:02"')
sudo ovn-nbctl lsp-set-dhcpv4-options ls2-vm4 $DHCP
```
- `ovn-nbctl create DHCP_Options ...`: Tạo một bản ghi cấu hình DHCP trong NB DB cho subnet `10.0.2.0/24` (thời hạn thuê 3600s, default gateway `10.0.2.1`, IP và MAC giả lập của DHCP server chính là cổng router `lr1-ls2`) và lưu UUID của bản ghi đó vào biến `$DHCP`.
- `lsp-set-dhcpv4-options ls2-vm4 $DHCP`: Gắn cấu hình DHCP vừa tạo vào port `ls2-vm4`. Khi `vm4` chạy `dhclient -v vm4`, `ovn-controller` ngay trên `host2` sẽ chặn gói DHCP Discover và tự trả lời IP `10.0.2.20` (đã khai báo qua `lsp-set-addresses`) mà không cần gói tin rời khỏi `host2`.

#### 2. Tạo Load Balancer (L4)
```bash
sudo ovn-nbctl lb-add lb-web 10.0.100.100:80 "10.0.1.10:80,10.0.1.20:80" tcp
sudo ovn-nbctl ls-lb-add ls2 lb-web
```
- `lb-add <tên_lb> <VIP:port> "<backend1:port,backend2:port>" <protocol>`: Tạo Load Balancer `lb-web` lắng nghe tại địa chỉ ảo (VIP) `10.0.100.100:80` cho giao thức `tcp`, phân phối lưu lượng tới 2 backend là `vm1` (`10.0.1.10:80`) và `vm2` (`10.0.1.20:80`).
- `ls-lb-add ls2 lb-web`: Gắn Load Balancer `lb-web` vào switch `ls2` (nơi chứa client `vm4`). OVN thực hiện cân bằng tải bằng cơ chế **conntrack DNAT** ngay tại host của client (`host2`).

---

### Gỡ lỗi & Dọn dẹp (Troubleshooting & Cleanup)

#### 1. Truy vết gói tin với `ovn-trace`
```bash
sudo ovn-trace --summary ls1 'inport == "ls1-vm2" && eth.src == 00:00:00:00:01:20 &&
  eth.dst == 00:00:00:00:ff:01 && ip4.src == 10.0.1.20 && ip4.dst == 10.0.2.10 &&
  ip.ttl == 64 && tcp && tcp.dst == 2222'
```
- `ovn-trace`: Công cụ mô phỏng đường đi của một gói tin giả định qua toàn bộ các bảng Logical Flow của OVN mà **không** cần gửi gói tin thật.
  - `--summary`: Hiển thị tóm tắt các bước đi qua switch/router và kết quả cuối cùng (ví dụ bị `drop` ở đâu).
  - `--detailed`: Hiển thị chi tiết từng bảng (table) và từng dòng logical flow đã khớp.
  - Tham số thứ nhất (`ls1`): Datapath nơi gói tin bắt đầu đi vào.
  - Chuỗi điều kiện trong ngoặc đơn `'...'`: Mô tả đầy đủ thông số của gói tin giả định (`inport`, MAC nguồn/đích, IP nguồn/đích, TTL, giao thức và cổng đích).

#### 2. Các lệnh dọn dẹp (Cleanup)
- `sudo ip netns del $v`: Xóa network namespace `$v`.
- `sudo ovs-vsctl --if-exists del-port br-int $v`: Xóa cổng `$v` khỏi `br-int` (chỉ xóa nếu tồn tại, tránh báo lỗi).
- `ovn-nbctl lb-del`, `pg-del`, `dhcp-options-del`, `lr-del`, `ls-del`: Xóa lần lượt Load Balancer, Port Group, DHCP Options, Logical Router và các Logical Switch khỏi NB DB.
- `sudo ovs-vsctl del-br br-ex`: Xóa bridge `br-ex` trên `central`.
