# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 目录结构

```
cloud-infra/
├── terraform/              # Terraform 配置（main.tf / vpc.tf / ecs.tf / rg.tf / dns.tf、terraform.tfvars、state、.terraform、scripts/generate_key.sh）
├── ansible/                # Ansible 配置（inventory / playbooks / group_vars / scripts/）
├── keys/                   # SSH 密钥对（generate_key.sh 生成，generate_inventory.sh 引用）
├── logs/                   # deploy-all.sh 日志
├── deploy-all.sh           # 一键部署编排脚本（在项目根目录执行）
└── requirement.txt         # 原始需求文档
```

## Project Overview

This is a Terraform project that provisions Alibaba Cloud (Alicloud) resources (all Terraform configuration lives in `terraform/`):

- **Resource Group** (`terraform/rg.tf`) — Resource group via `alicloud_resource_manager_resource_group`, name from input parameter.
- **Provider** (`terraform/main.tf`) — Alicloud provider, `alicloud_region` (地域) required.
- **VPC** (`terraform/vpc.tf`) — VPC, two VSwitches (public subnet `public_devices.cidr` for 公网设备, internal subnet `internal_devices.cidr` for 内网设备), security group (SSH/HTTP/HTTPS/ICMP ingress rules + `allow_stun` 3478/udp for NetBird STUN), **内网子网独立路由表**（`0.0.0.0/0` → 堡垒机 ENI 做 NAT 转发，公网子网保持默认路由表直连互联网网关），and source/dest check disable on the bastion ENI. Subnets can reach each other via the VPC's built-in local route.
- **ECS** (`terraform/ecs.tf`) — Dynamic N instances (Ubuntu 24.04 via `data.alicloud_images`), placed in the public or internal subnet by group, with `public_ip = true` devices getting a public IP (10Mbps). Exactly one `is_bastion = true` device (must have `public_ip = true`) acts as the NAT gateway. SSH key pairs auto-generated locally via `data.external` calling `scripts/generate_key.sh`, one key pair per ECS.

## Scripts

脚本按调用方拆分存放：`terraform/scripts/`（被 Terraform `data.external` 调用）与 `ansible/scripts/`（被 Ansible playbook 上传到目标 ECS 执行）：

| Script | Called By | Purpose |
|--------|-----------|---------|
| `terraform/scripts/generate_key.sh` | Terraform `data.external.ssh_key` | Generates SSH key pair locally in `keys/` if not already present; returns public key to Terraform |
| `ansible/scripts/get_setup_key.sh` | Ansible playbook `setup-netbird-agent.yml`（delegate_to 在**堡垒机**上执行）/ `setup-netbird.yml`（堡垒机侧验证 admin 登录，`--no-key`） | 通过管理服务内嵌 Dex IDP 的设备码流程（无需浏览器）获取 setup key，每台 ECS 独立一个、名称 = 主机名；依赖 curl + python3；账号可用 `EMAIL`/`PASSWORD` 环境变量或 `-e netbird_setup_email`/`-e netbird_setup_password` 覆盖；`--no-key` 只验证登录（走到 `/api/users/current` 即停，不创建 setup key）。**必须在堡垒机（阿里云内网路径）执行**：控制机（家庭网络）访问 `*.ohmynet.vip:443` 的 TLS 握手会被 GFW/ISP 按 SNI 重置（实测同 IP 换其他 SNI 可正常握手） |

## Required Input Parameters

| 参数 | 说明 | 示例值 |
|------|------|--------|
| `alicloud_region` | 地域 | `cn-wulanchabu` |
| `vswitch_zone` | VSwitch 可用区（同时应用于公网/内网两个子网） | `cn-wulanchabu-a` |
| `resource_group_name` | 资源组名称 | `tf-resource-group` |
| `public_devices` | 公网设备配置（公网子网 IP 地址段 + ECS 实例列表，含 `host_name` / `public_ip` / `is_bastion` / `domain_name`） | 见下方示例 |
| `internal_devices` | 内网设备配置（内网子网 IP 地址段 + ECS 实例列表，含 `host_name`） | 见下方示例 |

## Optional Input Parameters

| 参数 | 说明 | 默认值 |
|------|------|--------|
| `vpc_cidr` | VPC IPv4 地址范围（前缀长度须 ≤ 16，才能容纳两个 /24 子网） | `172.16.0.0/16` |
| `sg_name` | 安全组名称 | `tf-sg-default` |
| `ecs_instance_type` | ECS 实例类型 | `ecs.t6-c1m2.large` |
| `ecs_ssh_public_key` | SSH 公钥内容（留空则本地自动生成） | `""` |
| `domain_name` | 已注册的主域名（需已接入阿里云云解析 DNS），为 public 子网所有 ECS 添加 A 记录 `<实例 domain_name>.<domain_name>` → 实例公网 IP | `ohmynet.vip` |

### `public_devices` / `internal_devices` 格式示例

```hcl
# 公网设备（公网子网）— 有且仅有一个 is_bastion = true，且该实例必须 public_ip = true；
# 每个实例必须设置 domain_name（子域名前缀，不含主域名）→ 生成 A 记录 <domain_name>.<主域名>
public_devices = {
  cidr = "172.16.0.0/24"
  instances = {
    "web-server" = {
      host_name   = "web"
      public_ip   = true    # 是否有公网 IP
      is_bastion  = false   # 是否堡垒机（NAT 网关）
      domain_name = "web"   # 子域名前缀 → web.ohmynet.vip
    }
    "bastion" = {
      host_name   = "bastion"
      public_ip   = true
      is_bastion  = true
      domain_name = "bastion"   # → bastion.ohmynet.vip
    }
  }
}

# 内网设备（内网子网）— 实例无公网 IP，外网流量经堡垒机 NAT 转发
internal_devices = {
  cidr = "172.16.1.0/24"
  instances = {
    "db-server" = {
      host_name = "db"
    }
  }
}
```

密钥对名称自动生成为 `KEY-<实例名称>`，每个 ECS 独立一个密钥对。
子网 CIDR 必须位于 `vpc_cidr` 内且互不重叠（由 `check "subnet_ranges"` 校验）。

Copy `terraform/terraform.tfvars.example` to `terraform/terraform.tfvars` and fill in values:

```bash
cd terraform
cp terraform.tfvars.example terraform.tfvars
# edit terraform.tfvars with your values
```

## Provider Credentials

The Alicloud provider auto-reads credentials from environment variables — no explicit variable definitions needed:

```bash
export ALICLOUD_ACCESS_KEY="your-access-key-id"
export ALICLOUD_SECRET_KEY="your-secret-access-key"
export ALICLOUD_REGION="cn-wulanchabu"  # optional, or set via var.alicloud_region in .tfvars
```

After setting them, run `terraform plan` / `terraform apply` in the `terraform/` directory as normal.

## Terraform Outputs

| Output | Description |
|--------|-------------|
| `ecs_key_pair_names` | SSH key pair names (keyed by instance name) |
| `ecs_public_ips` | Public IPs of all `public_ip = true` instances (keyed by instance name) |
| `ecs_private_ips` | Private IPs of all ECS instances |
| `bastion_name` | Name of the bastion (NAT gateway) ECS (`is_bastion = true`) |
| `bastion_public_ip` | Public IP of the bastion ECS |
| `bastion_private_ip` | Private IP of the bastion ECS |
| `dns_records` | DNS A records created (instance name → full domain name, e.g. `bastion.ohmynet.vip`) |
| `vpc_cidr` | VPC CIDR block |
| `vswitch_public_cidr` | Public subnet VSwitch CIDR block (`public_devices.cidr`) |
| `vswitch_internal_cidr` | Internal subnet VSwitch CIDR block (`internal_devices.cidr`) |

## Commands

```bash
# 所有 terraform 命令在 terraform/ 目录下执行
cd terraform

# Initialize Terraform (download providers, set up backend)
terraform init

# Preview changes before applying
terraform plan

# Apply configuration
terraform apply

# Destroy all managed resources
terraform destroy

# Format code
terraform fmt

# Validate configuration syntax
terraform validate
```

### 一键部署（deploy-all.sh）

`./deploy-all.sh`（在项目根目录执行，内部自动 cd 到 `terraform/` / `ansible/`）串联完整部署流程，每步失败自动重试（指数退避，默认 3 次），重试耗尽即停止并返回非零退出码：

1. `terraform apply`（自动 init，`-auto-approve`）创建云资源
2. `generate_inventory.sh --write` 生成静态 inventory
3. `setup-nat-gateway.yml` 配置堡垒机 NAT 网关
4. `setup-docker.yml` 所有 ECS 安装 Docker
5. `setup-netbird.yml` 堡垒机部署 NetBird 服务端（`NETBIRD_LETSENCRYPT_EMAIL` 默认 `admin@<主域名>`，由 playbook 从部署域名推导，可覆盖）
6. `setup-netbird-agent.yml` 安装 NetBird 客户端并注册 peer

常用选项：`--start <step>`（从指定步骤开始）、`--skip <step,...>`（跳过步骤）。步骤名：`terraform / inventory / ssh_wait / network / docker / netbird / agent`。

环境变量覆盖：`DEPLOY_RETRY_TIMES` / `DEPLOY_RETRY_DELAY` / `SSH_WAIT_RETRIES` / `TF_APPLY_TIMEOUT` / `PLAYBOOK_TIMEOUT`、`NETBIRD_PACKAGE` / `NETBIRD_BINARY` / `NETBIRD_ADMIN_EMAIL` / `NETBIRD_ADMIN_PASSWORD`、`DOCKER_REPO_BASE` / `DOCKER_MIRRORS` / `DOCKER_TARGET`（Docker 默认阿里云 apt 镜像 + DaoCloud 加速器，显式设空禁用对应透传）等（透传给对应 playbook）。日志写入 `logs/deploy-all-<时间戳>.log`。

## Ansible — NAT 网关自动化配置

Ansible 用于在 Terraform 创建的 ECS 实例上配置 NAT 网关（堡垒机）并部署各组件（Docker / NetBird 服务端 / NetBird 客户端）。

### 目录结构

```
ansible/
├── ansible.cfg                          # Ansible 配置（默认 inventory 指向 hosts.yml、SSH 跳板等）
├── inventory/
│   ├── generate_inventory.sh            # inventory 脚本（nat_gateway/public/internal 三组；--list 动态输出 / --write 生成静态 hosts.yml；为堡垒机生成 netbird_domain hostvar，为所有主机生成 netbird_management_url hostvar）
│   └── hosts.yml                        # 静态 inventory（自动生成，请勿手动编辑）
├── playbooks/
│   ├── setup-nat-gateway.yml           # 配置堡垒机 NAT 网关（声明式：ansible.builtin.iptables + ansible.posix.sysctl 模块，无 shell 脚本；模块天然幂等，nat_force=1 先以 state:absent 清再配；内网机不做任何变更）
│   ├── delete-nat-gateway.yml          # setup-nat-gateway.yml 的逆操作：回滚堡垒机 NAT 网关（声明式：state:absent 移除 MASQUERADE/FORWARD 规则 + sysctl 关闭 IP 转发；幂等可重复执行；回滚后内网机外网中断为预期）
│   ├── setup-docker.yml                 # 在指定 ECS 上安装 Docker（声明式：apt 装前置依赖/软件包 + get_url 下载 GPG key + copy 写 deb822 源/daemon.json + systemd 启停服务，无 shell 脚本；模块天然幂等，重复执行安全；docker_mirrors / docker_repo_base / docker_state 可 -e 覆盖）
│   ├── delete-docker.yml                # setup-docker.yml 的逆操作：卸载 Docker（service_facts 判断 → systemd 停止/禁用 → apt purge docker-ce 系列包 → file 清理 apt 源/GPG key；默认保留 /var/lib/docker 数据卷与 /etc/docker 配置，-e docker_purge_data=1 连数据删除；模块天然幂等）
│   ├── setup-netbird.yml                # 在堡垒机上部署 NetBird 服务端（离线安装包，域名取堡垒机 netbird_domain；已安装且非 netbird_force → meta: end_host；netbird_force=1 先 compose down + 删安装目录/离线包再装，数据卷保留）
│   ├── delete-netbird.yml               # setup-netbird.yml 的逆操作：卸载 NetBird 服务端（compose down 移除容器，默认保留数据卷、删除安装目录/离线包；-e netbird_purge_data=1 连卷删除，-e netbird_keep_files=1 保留目录；未部署 meta: end_host 直接退出）
│   ├── setup-netbird-agent.yml          # 自建 netbird 二进制声明式安装客户端（copy 二进制到 /usr/bin/netbird + copy 写 config/drop-in + systemd 启停服务，无 UI，默认 internal 组；安装后自动获取 setup key 并 netbird up 注册 peer，key 名称 = ECS 主机名；内网机自动在 /etc/hosts 将管理域名指向堡垒机私网 IP，规避 hairpin NAT 环路；幂等：声明式模块天然幂等，setup key 仅在未注册时创建，已注册仅无 key 重连；强制重装先 delete 再 setup）
│   └── delete-netbird-agent.yml         # setup-netbird-agent.yml 的逆操作：卸载客户端（netbird down → 停止/禁用服务 → 删二进制//etc/netbird/systemd 单元与 /etc/hosts 条目；服务端 peer 记录保留，需在 Dashboard 手动删除；未安装 meta: end_host 直接退出）
├── scripts/                             # Ansible 专用脚本（仅 get_setup_key.sh，playbook 通过 `{{ playbook_dir }}/../scripts/` 引用）
└── group_vars/
    └── all.yml                          # （可选）全局变量覆盖
```

### 幂等规则（所有 setup / delete playbook 统一）

**Setup playbook（三条规则）**：

| 状态 | 行为 |
|------|------|
| 已安装/已配置，未加 force | `meta: end_host` 立即结束本主机，不做任何变更 |
| 已安装/已配置，加 force | 先删除再安装（`netbird_force=1` / `nat_force=1`；agent 无 force 参数，先 `delete-netbird-agent.yml` 卸载再 setup 重装） |
| 未安装 | 直接安装 |

**Delete playbook**：先检测目标是否存在（已部署/已安装/已配置），不存在则 `meta: end_host` 直接退出，不做任何变更。

**例外（声明式实现）**：`setup-nat-gateway.yml` / `delete-nat-gateway.yml` 与 `setup-docker.yml` / `delete-docker.yml` 为声明式实现——直接使用 `ansible.builtin.iptables` / `ansible.posix.sysctl`（NAT）或 `ansible.builtin.apt` / `get_url` / `copy` / `systemd`（Docker）等内置模块，模块本身幂等（已配置/已删除/已安装时返回 ok，无变更），因此**不使用 `meta: end_host` 快速路径**；`nat_force=1` 先以 `state: absent` 清再配置，Docker 强制重装则先 `delete-docker.yml` 卸载再 `setup-docker.yml` 重装。

**注意**：setup 的 end_host 快速路径意味着「安装成功但后续步骤失败」的历史中断场景重跑不会自动补齐（如 NetBird 已装但 admin 未初始化）——用对应 force 参数触发重装，或手动补齐该步骤。

### 前置条件

```bash
# 1. 安装 Ansible 和 jq
sudo apt-get install ansible jq -y
# NAT 网关 playbook 依赖 ansible.posix 集合（提供 sysctl 模块）:
ansible-galaxy collection install ansible.posix

# 2. 先执行 terraform apply（确保资源已创建；在 terraform/ 目录下执行）
cd terraform && terraform apply && cd ..

# 3. 生成静态 inventory（资源变更后需重新执行此命令刷新）
cd ansible
./inventory/generate_inventory.sh --write
```

### 使用方法

静态 inventory 由 `--write` 生成后，**所有命令无需再指定 `-i`**（ansible.cfg 默认已指向 `inventory/hosts.yml`）：

```bash
cd ansible

# 测试连通性
ansible all -m ping

# 预览所有变更（dry-run；声明式模块会预测变更）
ansible-playbook playbooks/setup-nat-gateway.yml --check

# 执行完整配置（声明式、幂等：已配置时模块返回 ok 无变更）
ansible-playbook playbooks/setup-nat-gateway.yml

# 强制重配（先以 state:absent 移除已有规则，再重新收敛）
ansible-playbook playbooks/setup-nat-gateway.yml -e nat_force=1

# 回滚 NAT 网关（setup-nat-gateway.yml 的逆操作；声明式移除 NAT 规则并关闭转发，
# 幂等可重复执行；回滚后内网机外网中断为预期）
ansible-playbook playbooks/delete-nat-gateway.yml

# 在所有 ECS 上安装 Docker
ansible-playbook playbooks/setup-docker.yml

# 仅在指定分组 / 单台主机上安装 Docker
ansible-playbook playbooks/setup-docker.yml -l internal
ansible-playbook playbooks/setup-docker.yml -l web-server

# 中国区安装（默认 apt 源已为阿里云镜像，官方源 download.docker.com 经 GFW 限速；
# 镜像加速器默认未配置，可 -e 指定）:
ansible-playbook playbooks/setup-docker.yml -l internal \
  -e docker_mirrors=https://docker.m.daocloud.io

# 如需改回官方源 / 更换加速器
ansible-playbook playbooks/setup-docker.yml \
  -e docker_repo_base=https://download.docker.com/linux/ubuntu

# 升级到仓库最新版（apt state:latest 触发升级；默认 state:present 仅确保已安装）
ansible-playbook playbooks/setup-docker.yml -e docker_state=latest

# 强制重装：先 delete-docker.yml 卸载（保留数据卷），再 setup-docker.yml 重装
#   （不再提供 docker_force_reinstall / docker_min_version 参数）

# 卸载 Docker（setup-docker.yml 的逆操作；幂等，未安装则跳过）
# 默认保留 /var/lib/docker 数据卷与 /etc/docker 配置，注意会终止所有运行中的容器
ansible-playbook playbooks/delete-docker.yml
ansible-playbook playbooks/delete-docker.yml -l internal                  # 仅内网组
ansible-playbook playbooks/delete-docker.yml -e docker_purge_data=1       # 连数据卷与配置一起删除

# 在堡垒机上部署 NetBird 服务端（traefik + dashboard + netbird-server 三容器）
# 域名默认取堡垒机 netbird_domain（如 bastion.ohmynet.vip），可 -e netbird_domain=... 覆盖
# 两个邮箱默认均为 admin@<主域名>（主域名 = 部署域名去掉最左一段子域，
#   bastion.ohmynet.vip → ohmynet.vip），可 -e netbird_letsencrypt_email= /
#   -e netbird_admin_email= 分别覆盖
# 安装后自动注册初始 admin（默认 admin / admin@<主域名> / QWe123.456，可 -e
#   netbird_admin_name=/-e netbird_admin_email=/-e netbird_admin_password= 覆盖）:
#   GET /api/instance 预检（setup_required=false 已初始化则跳过）→ POST /api/setup
#   （管理服务无认证引导接口，密码服务端内部 bcrypt，不修改安装包/config.yaml）
#   → 堡垒机侧 get_setup_key.sh --no-key 实际登录验证（设备码流程，仅登录不建 key）
ansible-playbook playbooks/setup-netbird.yml

# 强制重装（先删后装：compose down → 删安装目录/离线包，数据卷保留，admin 账号不丢失）
ansible-playbook playbooks/setup-netbird.yml -e netbird_force=1

# 卸载 NetBird 服务端（setup-netbird.yml 的逆操作；compose down 移除容器，
# 默认保留数据卷、删除安装目录与离线包；卸载后所有 agent peer 失联为预期）
ansible-playbook playbooks/delete-netbird.yml
ansible-playbook playbooks/delete-netbird.yml -e netbird_purge_data=1   # 连数据卷一起删除
ansible-playbook playbooks/delete-netbird.yml -e netbird_keep_files=1  # 保留安装目录

# 自建二进制声明式安装 NetBird 客户端（默认 internal 组；无 UI；幂等，可重复执行）
# 安装后自动获取 setup key（名称 = ECS 主机名）并 netbird up 注册 peer；
# setup key 仅在未注册时创建（已注册仅无 key 重连，不新建 key）；
# get_setup_key.sh 由 playbook delegate_to 在堡垒机上执行（控制机访问管理域名会被 GFW 按 SNI 重置）
ansible-playbook playbooks/setup-netbird-agent.yml

# 卸载 NetBird 客户端（setup-netbird-agent.yml 的逆操作；netbird down →
# 删除二进制/配置/systemd 单元与 /etc/hosts 条目；服务端 peer 记录保留，
# 需在 Dashboard 手动删除；未安装 meta: end_host 直接退出）
ansible-playbook playbooks/delete-netbird-agent.yml

# 指定二进制路径 / 管理服务器地址 / 目标主机
# （默认二进制路径 /home/ywhking/develop/netbird/netbird 写在 playbook vars 中，可用 -e 覆盖）
ansible-playbook playbooks/setup-netbird-agent.yml -l web-server \
  -e netbird_binary=/path/to/netbird \
  -e netbird_management_url=https://bastion.ohmynet.vip

# 覆盖 setup key 脚本登录账号（默认取脚本内置值 admin@<主域名>（从 MGMT_URL 推导），
# 见 ansible/scripts/get_setup_key.sh）
ansible-playbook playbooks/setup-netbird-agent.yml \
  -e netbird_setup_email=admin@ohmynet.vip -e netbird_setup_password=xxx
```

> **NetBird 部署前提**：堡垒机须先装 Docker（`ansible-playbook playbooks/setup-docker.yml -l nat_gateway`）；
> 安全组须放行 `80/443 tcp` + `3478/udp`（vpc.tf 的 `allow_stun` 规则）；`generate_inventory.sh` 会从
> terraform `dns_records` 输出提取堡垒机完整域名写入 hostvar `netbird_domain`，域名 A 记录由 dns.tf 自动创建。
>
> **NetBird agent 网络路径**：管理域名解析到堡垒机**公网** IP；内网机默认路由（`0.0.0.0/0` → 堡垒机 ENI）会把
> 注册流量经 NAT 送回堡垒机自身公网 IP，陷入 hairpin 环路（`netbird up` 挂死）——playbook 自动在目标机
> `/etc/hosts` 将管理域名指向堡垒机**私网** IP（走 VPC local 路由直达），堡垒机自身跳过。
>
> **默认路径**：服务端离线包（`/home/ywhking/develop/netbird-install-<日期>.tar.gz`）与客户端二进制
> （`/home/ywhking/develop/netbird/netbird`）默认值写在 playbook vars 中（机器相关），可用 `-e
> netbird_package=` / `-e netbird_binary=` 或 deploy-all.sh 的 `NETBIRD_PACKAGE` / `NETBIRD_BINARY` 覆盖。

> **注意**：`terraform apply` / `terraform destroy` 之后，必须重新执行
> `./inventory/generate_inventory.sh --write` 刷新静态 inventory，
> 否则 IP 和主机列表会过期。特别是堡垒机（`is_bastion=true`）因
> `vswitch_id` 是 ForceNew 属性，迁移子网时会**销毁重建，公网/私网 IP
> 全部变化**——apply 后必须重跑 inventory 生成和 `setup-nat-gateway.yml`
>（VPC 路由表条目由 terraform 自动跟随新堡垒机 ENI，但需刷新 IP 并
> 重新验证 NAT 规则；内网机无需逐机改动）。

### Playbook 执行流程（setup-nat-gateway.yml）

```
Play 1: nat_gateway 组
  ├─ 目标信息（主接口取 ansible_default_ipv4.interface fact，无 shell）
  ├─ (nat_force=1) 声明式移除已有规则：iptables state:absent + sysctl ip_forward=0
  ├─ 开启 IP 转发：ansible.posix.sysctl（写 /etc/sysctl.d/99-nat-gateway.conf，持久化）
  ├─ FORWARD 链默认策略 ACCEPT（iptables policy）
  ├─ 放行已建立/相关转发连接（iptables ctstate=ESTABLISHED,RELATED）
  ├─ 放行内网子网转发（iptables -i iface -o iface，单网卡 hairpin）
  ├─ MASQUERADE 内网流量（iptables -t nat POSTROUTING -s vpc_cidr -o iface）
  ├─ 持久化：netfilter-persistent save（存在且规则变更时触发）
  └─ 验证：iptables -C + sysctl 断言（check 模式跳过断言）

Play 2: nat_gateway 组（tags: always）
  └─ 输出配置摘要
```

> delete-nat-gateway.yml 为对称的声明式逆操作：`state: absent` 移除上述规则 + sysctl 关闭转发，
> 再 `netfilter-persistent save` 持久化删除结果；不再依赖 `/root/rollback_nat.sh`。

> 内网 ECS 无逐机配置（历史教训：曾逐机把默认路由改为堡垒机 IP，导致
> 「删旧路由 → 加新路由失败 → ECS 失联、SSH 会话死亡」）——外网流量由
> VPC 路由表 0.0.0.0/0 → 堡垒机 ENI 转发，terraform 管理，内网机保持
> 云初始化默认路由（via vrouter），重启不失联。

### 关键技术决策

| 决策 | 说明 |
|------|------|
| **MASQUERADE** | 云环境中公网 IP 由云平台动态 NAT 映射，适合用 MASQUERADE 而非固定 SNAT |
| **单网卡 NAT** | 阿里云 VPC 中 ECS 只有一个 ENI，入站/出站流量都在 eth0 上 |
| **VPC 路由表 0.0.0.0/0 → 堡垒机 ENI** | 内网子网挂独立路由表（`alicloud_route_table.internal`），路由条目 nexthop 为堡垒机 ENI（`NetworkInterface`）；内部 ECS 保持云初始化默认路由（via vrouter），重启不失联。曾用「逐机 Netplan 改默认路由」方案（`/etc/netplan/99-nat-gateway-route.yaml`，metric 50），因删旧路由时加新路由失败导致 ECS 失联而废弃 |
| **动态解析 + 静态固化** | `generate_inventory.sh` 从 `terraform output -json` 解析 IP 和密钥路径；`--write` 固化为 `hosts.yml`，Ansible 走静态 inventory（命令无需 `-i`），资源变更后重新生成即可 |

### 回滚

```bash
# NAT 网关回滚（推荐：Ansible 声明式编排，移除 NAT 规则并关闭转发后验证清理结果）
ansible-playbook playbooks/delete-nat-gateway.yml

# 内部 ECS：无需回滚（内网机未做任何配置变更，外网流量由 VPC 路由表
# 0.0.0.0/0 → 堡垒机 ENI 转发；若失联，检查路由表条目与堡垒机 NAT 规则）
```

> 其余组件卸载（setup 的逆操作）：`delete-docker.yml`（卸载 Docker）、
> `delete-netbird.yml`（卸载 NetBird 服务端）、`delete-netbird-agent.yml`
> （卸载客户端），用法见上文各 setup playbook 的对应小节。

## Architecture

- **Provider**: Alicloud (`hashicorp/alicloud`, pinned to `1.285.0` in `.terraform.lock.hcl`)
- **Multi-file configuration**: Provider in `terraform/main.tf`, VPC in `terraform/vpc.tf`, ECS in `terraform/ecs.tf`, Resource Group in `terraform/rg.tf`, DNS in `terraform/dns.tf`.
- **Required variables** (`alicloud_region`, `resource_group_name`, `public_devices`, `internal_devices`) have no defaults — must be set via `.tfvars` or `-var`.
- **Other variables** have defaults — override via `.tfvars` or `-var` CLI flags.
- **No external CLI dependencies**: 关闭堡垒机源/目的检查由 provider 原生 `source_dest_check` 参数完成（内部调用 `ModifyNetworkInterfaceAttribute`），无需安装 aliyun CLI。

### Resource Graph

```
data.alicloud_images.ubuntu                          data.external.ssh_key["<name>"]
  │                                                     │ (calls terraform/scripts/generate_key.sh)
  │                                                     ▼
  │                                       alicloud_key_pair.per_ecs["<name>"]
  │                                         │
  ▼                                         │
alicloud_resource_manager_resource_group.rg │
  │                                         │
  ├─→ alicloud_vpc.vpc                      │
  │     │                                   │
  │     ├─→ alicloud_vswitch.public   (public_devices.cidr，公网设备) ──→ alicloud_instance.ecs["<name>"]
  │     │                                                         (group = "public"；public_ip 必须 = true，
  │     │                                                          is_bastion = true 的为堡垒机)
  │     ├─→ alicloud_vswitch.internal (internal_devices.cidr，内网设备) ──→ alicloud_instance.ecs["<name>"]
  │     │                                                         (group = "internal"；无公网 IP)
  │     │
  │     ├─→ alicloud_security_group.sg ──→ allow_ssh / allow_http / allow_https / allow_icmp
  │     │
  │     ├─→ alicloud_route_table.internal (内网子网独立路由表)
  │     │     ├─→ alicloud_route_table_attachment.internal (绑定内网 vswitch)
  │     │     └─→ alicloud_route_entry.nat_gateway  (0.0.0.0/0 → 堡垒机 ENI)
  │     │           │
  │     │           └─→ local.bastion_eni_id  (from alicloud_instance.ecs[bastion].network_interface_id)
  │     │
  │     └─→ alicloud_instance.ecs[bastion]  (source_dest_check = false，provider 原生关闭源/目的检查)
  │
  └─ (all resources use resource_group_id to reference this group)
```

**Key architectural details:**

- **Two subnets (public/internal)**: `alicloud_vswitch.public` 使用 `public_devices.cidr`（默认 `172.16.0.0/24`）放置公网设备，`alicloud_vswitch.internal` 使用 `internal_devices.cidr`（默认 `172.16.1.0/24`）放置内网设备。`terraform/ecs.tf` 中的 `local.all_instances` 将两组实例合并归一化（`host_name` / `public_ip` / `is_bastion` / `group` 字段），ECS 通过 `each.value.group == "public" ? alicloud_vswitch.public.id : alicloud_vswitch.internal.id` 选择子网。
- **Cross-subnet connectivity**: 同一 VPC 内不同 VSwitch 之间由路由表的 local 系统路由（VPC CIDR）保证互通，最长前缀匹配优先于 `0.0.0.0/0` 路由条目，无需额外路由或安全组配置。
- **Per-subnet routing (NAT via bastion)**: 阿里云 VPC 虚拟交换机会对非 VPC CIDR 目的 IP 执行 L3 强制路由。**内网子网**挂独立路由表（`alicloud_route_table.internal` + `alicloud_route_table_attachment.internal`），`alicloud_route_entry.nat_gateway` 将 `0.0.0.0/0` 指向堡垒机 ENI，内网设备外网流量送达堡垒机做 NAT 转发。**公网子网**保持默认路由表直连互联网网关——所有设备（validation 强制 `public_ip = true`，需求 T5）入站/出站都正常。公网子网不再允许无公网 IP 的设备；如需无公网 IP 的实例，请放入内网子网。
- **Source/dest check**: Alibaba Cloud ECS instances have source/destination checking enabled by default (drops packets not destined for the instance's own IP). `terraform/ecs.tf` 中为堡垒机实例设置 `source_dest_check = false`（非堡垒机实例不设置，保持云上默认值），由 provider 原生调用 `ModifyNetworkInterfaceAttribute` 完成，允许堡垒机转发内网 ECS 的流量——无需外部 aliyun CLI。注意该属性为 ForceNew：对已创建的实例改值会触发重建。
- **SSH key generation**: `terraform/scripts/generate_key.sh` is called as a Terraform `data.external` source. If `ecs_ssh_public_key` is provided, it uses that key; otherwise it generates a new RSA 4096-bit key pair in `keys/KEY-<instance_name>` (idempotent — skips if the file already exists).
- **Ubuntu image**: `data.alicloud_images.ubuntu` queries for the latest Ubuntu 24.04 image matching `^ubuntu_24_04_x64_20G_alibase_`.
- **Bastion constraints**: `public_devices` 变量通过 `validation` 块强制「有且仅有一个 `is_bastion = true`」「堡垒机必须 `public_ip = true`」「公网子网所有设备必须 `public_ip = true`」；子网 CIDR 的包含/不重叠关系由 `check "subnet_ranges"` 块校验（跨变量，validation 无法表达）。
