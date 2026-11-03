# ansible-template — Redis Sentinel và HAProxy

Ansible cài hai thành phần hạ tầng cho hệ thống chạy trên cụm Kubernetes, máy chủ Ubuntu 24.04, **cài trực tuyến** (máy chủ tự tải gói từ Internet):

| Thư mục | Cài gì | Số máy |
|---|---|---|
| [`redis/`](redis/) | Redis 7.4 (kho `packages.redis.io`, ghim dòng 7.4) + Sentinel. Cấu hình sẵn cho hàng đợi BullMQ (`noeviction`, AOF) | 3 |
| [`haproxy/`](haproxy/) | HAProxy (kho Ubuntu, 24.04 là dòng LTS 2.8), 2 máy chạy song song sau WAF (hoặc nhận thẳng từ Internet), giữ TLS và chia theo đường dẫn tới NodePort các dịch vụ Kubernetes (cụm không có Ingress) | 2 |
| [`vault/`](vault/) | HashiCorp Vault 2.2 (kho apt.releases.hashicorp.com, ghim dòng 2.2), 1 nút, lưu trữ Raft trên ổ `/u01`, TLS bằng CA nội bộ tự tạo; đặt chung máy Redis-1. Lưu biến môi trường, bí mật cho ứng dụng | 1 |

MariaDB không nằm ở đây (bên khác cài).

Có hai cách cài:

- **Qua SSH** (`setup`): Ansible trên máy điều khiển SSH vào từng máy chủ.
- **Không SSH** (`bundle`): dùng khi các máy không mở cổng 22 cho nhau, chỉ vào được từng máy qua Teleport. Ansible sinh sẵn cho mỗi máy một thư mục gồm tệp cấu hình và `install.sh`; chép lên từng máy rồi chạy. Xem mục [Cài không qua SSH](#cài-không-qua-ssh-bundle).

Không dùng VIP/keepalived.

## Mô hình

```mermaid

flowchart LR
   U["Internet"] -->|"HTTPS 443"| W["WAF (TLS *.example.com)"]
   W -->|"HTTPS 443, chỉ IP WAF"| H1
   W --> H2

   subgraph HA["HAProxy (2 máy chạy song song)"]
      direction TB
      H1["HAProxy-1"]
      H2["HAProxy-2"]
   end

   subgraph K8S["Kubernetes Cluster (NodePort, không Ingress)"]
      direction TB
      WEB["web"]
      API["API / Worker"]
      KC["Keycloak"]
   end

   H1 & H2 -->|"/"| WEB
   H1 & H2 -->|"/api /oauth2 /login/oauth2"| API
   H1 & H2 -->|"/auth"| KC

   APP -->|"REDIS_URL: IP master / TCP 6379"| R1

   subgraph REDIS["Redis Sentinel Cluster"]
      direction TB
      R1[("Redis Master + Sentinel")]
      R2[("Redis Replica-1 + Sentinel")]
      R3[("Redis Replica-2 + Sentinel")]

      R1 -->|"Replication"| R2
      R1 -->|"Replication"| R3
      R2 <-.->|"Sentinel Quorum"| R3
   end

   classDef active fill:#dcfce7,stroke:#16a34a,color:#166534
   classDef standby fill:#f1f5f9,stroke:#64748b,color:#334155
   classDef k8s fill:#dbeafe,stroke:#2563eb,color:#1e40af
   classDef redis fill:#fee2e2,stroke:#dc2626,color:#991b1b

   class H1,H2,R1 active
   class R2,R3 standby
   class I,APP k8s

```

**Redis.** Ba nút: 1 master và 2 replica, mỗi nút có một Sentinel (quorum 2). Ứng dụng hiện chỉ nhận **một** địa chỉ Redis (`REDIS_URL`), nên trỏ thẳng IP master (lần đầu là máy 1). Khi Sentinel chuyển master, phải đổi `REDIS_URL` sang IP master mới, cho tới khi ứng dụng hỗ trợ danh sách Sentinel.

**HAProxy.** Hai máy chạy song song, cấu hình giống nhau; DNS hoặc tường lửa trỏ vào IP của cả hai (hoặc một máy, máy kia dự phòng đổi tay).

## Chuẩn bị

1. Máy điều khiển cần `ansible-core` ≥ 2.15. Chỉ dùng module `ansible.builtin.*`, không cần collection nào khác.
   ```bash
   python3 -m venv ~/.venvs/ansible && ~/.venvs/ansible/bin/pip install ansible-core
   ```
2. Tạo `.env` từ mẫu, rồi thay mọi `${...}` bằng giá trị thật. **Không commit `.env`** (đã có trong `.gitignore`).
   ```bash
   cp .env.example .env && chmod 600 .env
   ```
   Tạo mật khẩu: `openssl rand -base64 32 | tr -d '/+='`. Chỉ dùng chữ, số và `. _ ~ -`, tối thiểu 16 ký tự. Các mật khẩu Redis phải khác nhau.
3. Chép khóa SSH lên máy chủ. Lần đầu sẽ hỏi mật khẩu SSH.
   ```bash
   scripts/setup-ssh-keys.sh
   ```
   Nếu `sudo` cần mật khẩu, đặt `ANSIBLE_BECOME_ASK_PASS=true` trong `.env`.

### Mạng — kiểm tra trước khi chạy

- SSH (22) từ máy chạy Ansible tới cả 5 máy.
- Redis: mở 6379 và 26379 giữa 3 máy Redis, và 6379 từ các nút Kubernetes tới IP nội bộ của cả 3 máy (master có thể đổi).
- HAProxy: mở 443 từ dải IP của WAF (hoặc 80, 443 từ Internet nếu không có WAF) tới cả hai máy; từ HAProxy tới NodePort của web, api, keycloak (và otel, nơi chứa bộ cài nếu có) trên các nút Kubernetes; 8404 (thống kê, `/metrics`) chỉ từ máy giám sát.
- Máy chủ ra được Internet: Redis cần `packages.redis.io`, cả hai nhóm cần kho Ubuntu.

## Chạy

```bash
scripts/run.sh redis preflight      # kiểm tra .env, SSH, card mạng, Internet, đĩa
scripts/run.sh redis setup          # cài + cấu hình + kiểm tra
scripts/run.sh redis verify         # chỉ kiểm tra lại

scripts/run.sh haproxy preflight
scripts/run.sh haproxy setup
scripts/run.sh haproxy verify
```

Mọi tham số sau tên playbook được chuyển thẳng cho `ansible-playbook`, ví dụ `--check --diff`, `--limit redis-2`, `-e redis_maxmemory=10gb`.

`setup` chạy lại được nhiều lần:

- **Redis.** Cấu hình áp **từng máy một** (`serial: 1`). Master được lấy theo Sentinel, nên chạy lại sau khi đã chuyển master không kéo master về máy 1. Đổi ACL được nạp nóng (`ACL LOAD`), không khởi động lại. `sentinel.conf` chỉ ghi lần đầu vì Sentinel tự ghi trạng thái vào tệp đó; muốn ghi lại thì thêm `-e redis_sentinel_reconfigure=true`.
- **HAProxy.** Cấu hình được kiểm tra (`haproxy -c`) trước khi thay. Áp bằng `reload`, không cắt kết nối đang chạy.

Gỡ để cài lại (qua SSH):

```bash
scripts/run.sh redis clear -e confirm_clear=yes                    # giữ dữ liệu
scripts/run.sh redis clear -e confirm_clear=yes -e clear_data=yes  # xóa cả dữ liệu, bản sao lưu
scripts/run.sh haproxy clear -e confirm_clear=yes
```

## Cài không qua SSH (bundle)

Dùng khi các máy không SSH được tới nhau (ví dụ chỉ vào từng máy qua Teleport). Ansible chạy **một lần trên máy của đồng chí**, không kết nối tới máy chủ nào; các máy chủ **không cần cài Ansible**.

1. Điền `.env` như mục Chuẩn bị. Để trống các biến SSH (`ANSIBLE_SSH_*`, `*_SSH_HOST`); IP nội bộ (`REDIS_n_IP`, `HAPROXY_n_IP`) vẫn bắt buộc.
2. Sinh gói:
   ```bash
   scripts/run.sh redis bundle
   ```
   ```bash
   scripts/run.sh haproxy bundle
   ```
   Kết quả nằm ở `bundle/redis/redis-1/`, `redis-2/`, `redis-3/`, `bundle/haproxy/haproxy-1/`, `haproxy-2/`. Mỗi thư mục gồm `install.sh`, `verify.sh` và `files/`.
3. Chép **đúng thư mục của máy nào lên máy đó**, ví dụ bằng `tsh scp -r bundle/redis/redis-1 root@<máy>:/root/` hoặc tải tệp lên qua giao diện web Teleport (nén `tar czf` trước cho tiện).
4. Trên từng máy, chạy bằng root:
   ```bash
   sudo bash install.sh
   ```
   Thứ tự Redis: **redis-1 (master) trước**, rồi redis-2, redis-3. Xong cả ba thì chạy `sudo bash verify.sh` trên một máy bất kỳ. Với HAProxy, chạy `install.sh` rồi `verify.sh` trên từng máy.
5. **Xóa thư mục gói trên máy chủ và trên máy mình sau khi cài.** Gói chứa mật khẩu và khóa TLS; `bundle/` đã có trong `.gitignore`.

Các máy Redis tự nối với nhau qua IP nội bộ (nhân bản cổng 6379, Sentinel cổng 26379). **Không cần SSH giữa các máy, nhưng hai cổng này phải mở giữa 3 máy Redis.** `install.sh` trên replica sẽ báo lỗi rõ ràng nếu không nối được master.

`install.sh` làm đúng các bước như `setup`: cài gói (ghim 7.4), tạo user và thư mục, sysctl, đặt cấu hình, bật dịch vụ, chờ đồng bộ, Sentinel, sao lưu. Chạy lại được nhiều lần; chỉ khởi động lại khi cấu hình đổi. Sửa `.env` thì sinh lại gói, chép lại và chạy lại `install.sh`.

### Chỉ `git clone` được lên máy chủ (không chép tệp được)

Gói chứa mật khẩu nên **không** đưa vào repo. Thay vào đó, sinh gói ngay trên từng máy:

1. Trên từng máy (root, qua terminal Teleport):
   ```bash
   git clone https://github.com/baodt278/ansible-template.git /root/ansible-template && cd /root/ansible-template
   ```
2. Tạo `.env` bằng cách **dán nội dung** `.env` đã điền sẵn trên máy mình (cùng một tệp cho cả 5 máy):
   ```bash
   cat > .env <<'EOF'
   ...dán nội dung .env vào đây...
   EOF
   chmod 600 .env
   ```
   Máy HAProxy dán thêm chứng chỉ, đúng đường dẫn ghi ở `HAPROXY_TLS_PEM_FILE` (ví dụ `/root/site.pem`): `cat > /root/site.pem <<'EOF'` … `EOF`, rồi `chmod 600 /root/site.pem`.
3. Cài. Script tự nhận ra máy này là máy nào (so IP máy với `REDIS_n_IP` / `HAPROXY_n_IP`), tự cài `ansible-core` từ kho Ubuntu nếu chưa có, sinh cấu hình cho riêng máy này rồi chạy `install.sh`:
   ```bash
   sudo scripts/install-here.sh redis
   ```
   Thứ tự Redis: máy redis-1 trước, rồi hai máy còn lại. Xong cả ba thì chạy trên một máy bất kỳ:
   ```bash
   sudo scripts/install-here.sh redis verify
   ```
   HAProxy: `sudo scripts/install-here.sh haproxy`, rồi `sudo scripts/install-here.sh haproxy verify` trên từng máy.
4. Cài xong, xóa bí mật trên máy chủ: `rm -rf /root/ansible-template/.env /root/ansible-template/bundle /root/site.pem`. Giữ bản `.env` gốc ở máy mình.

Đổi cấu hình sau này: `git pull`, dán lại `.env`, chạy lại `install-here.sh`; chỉ dịch vụ có cấu hình đổi mới khởi động lại.

Gói sinh cho lần cài đầu, coi máy `redis_initial_role: master` là master. Cụm đã chạy và Sentinel đã chuyển master thì khi sinh lại phải chỉ rõ master hiện tại: `scripts/run.sh redis bundle -e redis_current_master_ip=<IP>`.

## Nối ứng dụng

Đặt biến cho api và worker (Secret của Kubernetes):

```
REDIS_URL=redis://app:<REDIS_APP_PASSWORD>@<IP master>:6379
```

`<IP master>` lần đầu là `REDIS_1_IP`. `verify` in sẵn dòng này với đúng địa chỉ master hiện tại.

Người dùng ACL do playbook tạo. Mật khẩu lưu dạng băm SHA-256 trong `users.acl`.

| Người dùng | Dùng cho | Quyền |
|---|---|---|
| `default` | Người vận hành, sao lưu | Toàn quyền |
| `app` | API (Spring Session, Spring Data Redis), worker (BullMQ) | Mọi lệnh dữ liệu, Lua, pub/sub. Chặn `@admin` và `@dangerous` (FLUSHALL, KEYS, CONFIG, DEBUG, SHUTDOWN, ACL…), chỉ mở lại `INFO` và `CLIENT SETNAME/SETINFO/...` |
| `replicator` | Nhân bản giữa các nút | `PSYNC`, `REPLCONF`, `PING` |
| `sentinel-monitor` | Sentinel theo dõi, chuyển master | Theo danh sách quyền trong tài liệu Sentinel |
| `exporter` | redis_exporter (Prometheus) | `INFO`, `CONFIG GET`, `SLOWLOG`… Không đọc nội dung khóa |

Bước `verify` thử đúng các lệnh ứng dụng dùng, qua IP master: `PING`, `CLIENT SETNAME`, `INFO`, `SET`, `EVAL`, `PUBLISH`, `DEL`. Bước này cũng xác nhận `FLUSHALL` và `CONFIG SET` bị chặn.

Ứng dụng mới cần lệnh bị chặn: sửa `redis_app_acl_rules` trong [`redis/ansible/group_vars/all.yml`](redis/ansible/group_vars/all.yml), rồi chạy lại `setup`.

### Lưu ý cho BullMQ

- `maxmemory-policy noeviction` là bắt buộc. Đầy bộ nhớ thì lệnh ghi bị từ chối, thay vì âm thầm xóa việc trong hàng đợi. Nên cảnh báo từ 80% `maxmemory` (mặc định 8 GB trên máy 16 GB, chừa chỗ cho fork khi BGSAVE và viết lại AOF).
- `timeout 0`: không cắt kết nối rảnh, vì lệnh chặn của BullMQ có thể chờ lâu.
- `min-replicas-to-write 1`: master ngừng nhận ghi khi không còn replica nào theo kịp trong 10 giây, để hạn chế mất dữ liệu khi tách mạng. Hệ quả: nếu mất cùng lúc 2 replica thì hàng đợi dừng ghi. Đặt `-e redis_min_replicas_to_write=0` nếu ưu tiên sẵn sàng hơn.
- Khi Sentinel chuyển master, máy master cũ thành replica (chỉ đọc): ứng dụng ghi sẽ lỗi cho tới khi đổi `REDIS_URL` sang master mới. Nên theo dõi master bằng `SENTINEL get-master-addr-by-name` và cảnh báo khi đổi.

## HAProxy — chia đường dẫn, WAF

Cụm Kubernetes không có Ingress, nên HAProxy giữ TLS (`HAPROXY_TLS_PEM_FILE`: chứng chỉ + chuỗi trung gian + khóa riêng) và chia theo đường dẫn tới NodePort của từng dịch vụ trên các nút `HAPROXY_K8S_NODES`:

| Đường dẫn | Dịch vụ (biến NodePort) | Kiểm tra sức khỏe |
|---|---|---|
| `/api/*`, `/oauth2/*`, `/login/oauth2/*` | api (`HAPROXY_NODEPORT_API`) | `GET /actuator/health` = 200 |
| `/auth/*` (trừ `/auth/admin*`, `/auth/realms/master*`: chặn 404) | keycloak (`HAPROXY_NODEPORT_KEYCLOAK`) | TCP |
| `/otlp/*` | otel (`HAPROXY_NODEPORT_OTLP`, để trống thì trả 503) | TCP |
| `/ban-cai/*` | nơi chứa bộ cài máy tính (`HAPROXY_NODEPORT_BAN_CAI`, để trống thì trả 404) | TCP |
| còn lại | web (`HAPROXY_NODEPORT_WEB`) | `GET /` = 200 |

Nút nào không qua kiểm tra sức khỏe thì HAProxy tự bỏ qua. `verify` báo số nút UP của từng dịch vụ.

**Có WAF đứng trước** (`HAPROXY_WAF_RANGES` = dải IP WAF gọi về máy gốc):

- Chỉ các dải đó được vào 443; nguồn khác bị ngắt ngay khi kết nối, nên không ai đi vòng qua WAF được.
- Không mở cổng 80; WAF tự chuyển HTTP sang HTTPS.
- IP người dùng lấy từ địa chỉ **cuối cùng** trong `X-Forwarded-For`, tức địa chỉ WAF gắn vào. Phần đầu do trình duyệt tự đặt được nên không tin. HAProxy ghi lại `X-Forwarded-For` và `X-Real-IP` chỉ còn đúng IP đó.

**Không có WAF** (`HAPROXY_WAF_RANGES` để trống): người dùng vào thẳng, mở 80 → 443, IP người dùng là IP nguồn.

Cả hai trường hợp:

- HAProxy gắn `X-Forwarded-Proto: https`, `X-Forwarded-Host`, `X-Forwarded-Port`; Keycloak (`KC_PROXY_HEADERS=xforwarded`) và API (`forward-headers-strategy`) cần các tiêu đề này.
- Tiêu đề bảo mật (HSTS, `nosniff`, `X-Frame-Options`, `Referrer-Policy`, bỏ `Server`) áp cho mọi phản hồi, kể cả trang 404/503 do HAProxy tự sinh.

Một số giá trị đã chỉnh sẵn cho ứng dụng:

- `tune.bufsize 81920`, vì API nhận tiêu đề tới 64 KB.
- `timeout server 300s`, cho xuất và nhập Excel lớn.
- Giới hạn tốc độ theo IP đang **tắt**, vì nhiều đơn vị đi Internet qua chung một IP NAT. Bật bằng `haproxy_rate_limit_enabled: true`.

Thống kê và Prometheus chỉ nghe trên IP nội bộ của máy: `http://<HAPROXY_n_IP>:8404/stats` và `/metrics`, đăng nhập bằng `HAPROXY_STATS_USER/PASSWORD`.

## Vault — lưu biến môi trường, bí mật

Một nút (Raft) đặt chung máy Redis-1 (`VAULT_1_IP`), dữ liệu ở `/u01/vault/data`, sao lưu ở `/u01/vault/backup`, nhật ký kiểm toán ở `/logs/vault`. Muốn HA sau này: thêm 2 nút cùng cấu hình (node_id khác) rồi `vault operator raft join`, không phải chuyển dữ liệu.

**Cài** (trên Redis-1, root; `.env` chỉ cần 3 dòng `VAULT_`, không có mật khẩu):

```bash
cd /root/ansible-template && git pull && scripts/install-here.sh vault
```

Lần đầu kết quả báo **CHƯA KHỞI TẠO**. `install.sh` không tự khởi tạo, để khóa mở không bao giờ nằm trên đĩa máy chủ.

**Khởi tạo** (một lần duy nhất, trên Redis-1):

```bash
. /etc/profile.d/vault.sh
vault operator init -key-shares=5 -key-threshold=3
```

Lệnh in ra **5 khóa mở** và **token root**. Chép ngay ra nơi an toàn, chia cho 3–5 người giữ, rồi xóa khỏi màn hình. Mất quá 2 khóa là mất toàn bộ dữ liệu Vault.

**Mở khóa** (sau khởi tạo và **sau mỗi lần Vault hoặc máy khởi động lại**): chạy 3 lần, mỗi lần một khóa khác nhau.

```bash
vault operator unseal
```

**Sau khởi tạo** (đăng nhập bằng token root, làm một lần):

```bash
vault login
vault audit enable file file_path=/logs/vault/audit.log
vault secrets enable -path=kv kv-v2
vault policy write snapshot - <<'P'
path "sys/storage/raft/snapshot" { capabilities = ["read"] }
path "auth/token/renew-self" { capabilities = ["update"] }
P
vault token create -policy=snapshot -period=768h -orphan -field=token > /etc/vault.d/backup.token
chmod 600 /etc/vault.d/backup.token
/usr/local/sbin/vault-backup.sh
```

Từ đó sao lưu tự chạy 02:40 hằng ngày, giữ 14 ngày. Nên chép thêm bản sao lưu ra máy khác. Sau đó thu hồi token root (`vault token revoke <token root>`) và dùng tài khoản hoặc chính sách riêng cho từng người, từng ứng dụng.

**Lưu biến của ứng dụng**, ví dụ:

```bash
vault kv put kv/app/api REDIS_URL='redis://app:…@<IP master Redis>:6379' DB_PASSWORD='…'
```

Đưa vào Kubernetes bằng External Secrets Operator: trỏ `https://<VAULT_1_IP>:8200`, đưa nội dung `/etc/vault.d/tls/ca.crt` vào `caBundle`, xác thực bằng phương thức Kubernetes của Vault. Bí mật được chép thành Secret của cụm, nên pod đang chạy không phụ thuộc Vault còn sống hay không.

**Mở cổng (security group):** TCP 8200 vào Redis-1 từ 6 nút VKE và máy quản trị. 8201 chỉ cần khi có từ 2 nút.

**Kiểm tra:** `scripts/install-here.sh vault verify`. Các mục `CHÚ Ý` là việc còn phải làm tay (khởi tạo, mở khóa, token sao lưu).

**Chứng chỉ:** CA nội bộ hạn 10 năm, chứng chỉ Vault hạn 2 năm. Chạy lại cài đặt khi còn dưới 30 ngày là tự cấp lại; CA giữ nguyên, nên bên kết nối không phải đổi `ca.crt`.

## Cấu trúc

```
.env.example              # mẫu biến, ${...} điền sau
scripts/run.sh            # nạp .env rồi chạy playbook
scripts/install-here.sh   # chạy ngay trên máy chủ: nhận ra máy, sinh cấu hình, cài
scripts/setup-ssh-keys.sh
redis/ansible/
  inventory/hosts.yml     # 3 máy, đọc IP từ .env
  group_vars/all.yml      # mọi tham số Redis/Sentinel/ACL
  playbooks/{preflight,setup,verify,clear,bundle}.yml
  tasks/redis-*.yml
  templates/              # redis.conf, users.acl, sentinel.conf, unit systemd, sao lưu,
                          # install.sh / verify.sh của bundle
vault/ansible/            # Vault 1 nút: setup qua SSH đưa bundle lên rồi chạy chính install.sh
  templates/              # vault.hcl, tạo CA/chứng chỉ, sao lưu Raft, install.sh / verify.sh
haproxy/ansible/
  inventory/hosts.yml     # 2 máy
  group_vars/all.yml
  playbooks/{preflight,setup,verify,clear,bundle}.yml
  tasks/haproxy-*.yml
  templates/              # haproxy.cfg, install.sh / verify.sh của bundle
```

## Vận hành

| Việc | Lệnh (trên máy Redis) |
|---|---|
| Master hiện tại | `REDISCLI_AUTH=… redis-cli -p 26379 SENTINEL get-master-addr-by-name redis` |
| Chuyển master có chủ đích | `REDISCLI_AUTH=… redis-cli -p 26379 SENTINEL failover redis` |
| Trạng thái nhân bản | `REDISCLI_AUTH=… redis-cli INFO replication` |
| Sao lưu tay | `sudo /usr/local/sbin/redis-backup.sh` (tự chạy 02:20 hằng ngày, giữ 7 ngày ở `/data/redis-backup`) |
| Nhật ký | `/logs/redis/redis.log`, `/logs/redis/sentinel.log` |

Dịch vụ systemd: `redis`, `redis-sentinel` (`systemctl status redis redis-sentinel`); cấu hình `/etc/redis/redis-node.conf`, Sentinel `/data/redis-sentinel/sentinel.conf`. Unit `redis-server` của gói bị khóa (mask), tệp `/etc/redis/redis.conf` của gói không dùng.
