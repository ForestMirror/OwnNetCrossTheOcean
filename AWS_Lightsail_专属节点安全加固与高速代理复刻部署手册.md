# AWS Lightsail 专属节点安全加固与高速代理复刻部署手册

> **文档定位**：单节点 AWS Lightsail 安全加固、协议栈调优与三核高速代理端到端复刻手册（面向运维/网络工程师及自动化 AI Agent）  
> **基准环境**：AWS Lightsail `us-east-2`（美国俄亥俄） · 底层 `EC2 t3.small`（AWS Nitro，2 vCPU / 2 GiB RAM / 60 GiB NVMe / 3 TB 合并流量） · **Ubuntu 24.04.5 LTS** · **`sing-box v1.14+`** · **Windows 10/11 + 移动端 FlClash（Mihomo 内核）**  
> **安全声明**：本文档所有可运行模板均已脱敏，不含任何真实公网 IP，也不含私钥、密码、UUID 或证书指纹。所有敏感参数统一采用标准化占位符，并配套本地随机生成命令，确保每次复刻都使用全新凭证。

## 目录

- [前置约定：架构全景与标准占位符表](#前置约定架构全景与标准占位符表)
- [第 1 章 项目背景、账号注册与账单风控基线](#第-1-章-项目背景账号注册与账单风控基线)
- [第 2 章 首次接入排障与本机防环路路由工程](#第-2-章-首次接入排障与本机防环路路由工程)
- [第 3 章 Ubuntu 24.04 SSH 分层安全加固与版本陷阱](#第-3-章-ubuntu-2404-ssh-分层安全加固与版本陷阱)
- [第 4 章 服务器基础资源与内核 TCP/UDP 协议栈调优](#第-4-章-服务器基础资源与内核-tcpudp-协议栈调优)
- [第 5 章 零成本三核高速代理架构设计与落地（sing-box v1.14）](#第-5-章-零成本三核高速代理架构设计与落地sing-box-v114)
- [第 6 章 PC 端与手机蜂窝端 FlClash（Mihomo）生产配置全解析](#第-6-章-pc-端与手机蜂窝端-flclashmihomo生产配置全解析)
- [第 7 章 自动化流量熔断保护（vnstat 与日/月双限额）](#第-7-章-自动化流量熔断保护vnstat-与日月双限额)
- [第 8 章 无头 Antigravity CLI（agy）与本机轻量运维工具集](#第-8-章-无头-antigravity-cliagy与本机轻量运维工具集)
- [第 9 章 网络物理真相、IP 声誉边界与理性预期](#第-9-章-网络物理真相ip-声誉边界与理性预期)
- [第 10 章 给其他 AI Agent 的端到端复刻执行清单](#第-10-章-给其他-ai-agent-的端到端复刻执行清单)

## 前置约定：架构全景与标准占位符表

这套单节点方案把控制面和数据面拆开管理，在没有域名的前提下实现了服务端证书固定（SSL Pinning），并配齐日/月双限额流量熔断、无头 AI CLI 环境和高 RTT 运维工具链。

### 总体架构拓扑

```mermaid
flowchart LR
    subgraph PC["Windows PC 终端"]
        PCApp["浏览器 / 开发工具 / AI 客户端"]
        PCFlClash["FlClash (Mihomo TUN + Fake-IP)"]
        LPM["Windows /32 LPM 直连路由"]
        OpsTools["SSH / mon.cmd / xfer.cmd"]
        PCApp --> PCFlClash
        PCFlClash -->|"国内域名 / 大流量 CDN"| CNDirect["本地宽带直连"]
        PCFlClash -->|"海外流量 (owner 凭证)"| LPM
        OpsTools -->|"22/tcp 管理面"| LPM
    end

    subgraph Mobile["移动端 4G/5G 蜂窝与 Wi-Fi"]
        MobFlClash["FlClash 手机端 (mobile 独立凭证 / MTU 1200)"]
    end

    subgraph AWS["AWS Lightsail us-east-2 (EC2 t3.small / Ubuntu 24.04.5)"]
        LSFW["Lightsail 控制台防火墙: 22 仅白名单 / 443与8444 开放 IPv4"]
        UFW["Ubuntu UFW (IPv4-only) + Fail2ban (systemd)"]
        SSHD["sshd (:22/tcp) + agy CLI (tmux Remote Control)"]
        SB["sing-box v1.14 沙箱 (Hy2 :443/udp, TUIC :8444/udp, REALITY :443/tcp)"]
        Guard["vnstat + traffic-guard 定时器 (日150GB / 月2500GB 熔断)"]
        LPM --> LSFW
        MobFlClash --> LSFW
        LSFW --> UFW
        UFW -->|"22/tcp 限速"| SSHD
        UFW -->|"443/tcp, 443/udp, 8444/udp"| SB
        Guard -.->|"超限仅停 sing-box, 不碰 sshd"| SB
        SB -->|"拒绝私网与 IMDS / 直连海外 1-11ms"| Internet["全球互联网 & AI API & 远端 DoH"]
    end
```

### 全文标准化占位符清单

执行复刻的人类工程师或 AI Agent，只需在部署过程中实时生成以下变量并替换模板中的对应占位符即可，切勿复用历史值或提交明文配置到任何远程仓库：

| 占位符 | 含义 | 格式规范与生成方式 |
| :--- | :--- | :--- |
| `<SERVER_IP>` | AWS Lightsail 实例绑定的固定公网 IPv4 | Lightsail 控制台创建并附加 Static IP 获得 |
| `<HOME_IP>` | 运维机当前家庭宽带直连公网 IPv4 | 本机直连查询 `curl.exe -4 https://api.ipify.org` |
| `<VLESS_UUID>` | VLESS-REALITY 用户 UUID（多端部署拆分为 `<VLESS_UUID_OWNER>` 与 `<VLESS_UUID_MOBILE>`） | `sing-box generate uuid` 或 `uuidgen` |
| `<REALITY_PRIVATE_KEY>` | REALITY 服务端 X25519 私钥（仅存服务器） | `sing-box generate reality-keypair` 输出的 `PrivateKey` |
| `<REALITY_PUBLIC_KEY>` | REALITY 客户端 X25519 公钥（写入客户端 YAML） | `sing-box generate reality-keypair` 输出的 `PublicKey` |
| `<REALITY_SHORT_ID>` | REALITY 短认证标识（服务端与客户端一致） | `openssl rand -hex 8`（16 位小写十六进制） |
| `<HY2_PASSWORD>` | Hysteria 2 认证密码（拆分为 `<HY2_PASSWORD_OWNER>` 与 `<HY2_PASSWORD_MOBILE>`） | 24 位强随机字母数字（`openssl rand -base64 48 \| tr -dc 'A-Za-z0-9' \| head -c 24`） |
| `<TUIC_UUID>` | TUIC v5 用户 UUID（拆分为 `<TUIC_UUID_OWNER>` 与 `<TUIC_UUID_MOBILE>`） | `sing-box generate uuid` |
| `<TUIC_PASSWORD>` | TUIC v5 认证密码（拆分为 `<TUIC_PASSWORD_OWNER>` 与 `<TUIC_PASSWORD_MOBILE>`） | 24 位强随机字母数字（生成方式同上） |
| `<CERT_SHA256>` | 自签 ECDSA P-256 证书的 DER SHA-256 指纹 | `openssl x509 -in /etc/sing-box/cert.pem -noout -fingerprint -sha256 \| awk -F= '{print tolower($2)}' \| tr -d ':'`（64 位小写 hex） |

## 第 1 章 项目背景、账号注册与账单风控基线

敲第一条 Linux 命令之前，先搞清楚云厂商的硬件边界和计费规则。AWS 属于典型的按量后付费、账单事后结算体系，一旦忽略账号和额度边界，一次误配就可能产生数倍于月费的意外扣款。

### 1.1 账号形态与底层硬件实测画像

本方案运行在以下个人跨境云账号环境下：

- **AWS 账号注册与验证**：账号为**美区 AWS 账号**（账单地址填写美国地址），短信/语音验证使用**中国大陆 `+86` 手机号**，并绑定**与该手机号关联的双币 VISA 信用卡**。这套组合可正常通过个人账号验证并创建 Lightsail 实例，账号内包含 **200 美元免费抵扣金（Credits）**。
- **实例选型**：选购 **AWS Lightsail 12 美元/月** Linux 套餐，机房位于 **`us-east-2`（美国俄亥俄州）**，系统镜像为 **Ubuntu 24.04.5 LTS**。

实例初始化后，我们用 `lshw`、`lscpu` 和 `lsblk` 配合 `ethtool` 实测了底层硬件配置，确认 Lightsail 由 **AWS Nitro 系统**承载，硬件规格与标准 EC2 计算实例一致：

| 硬件项 | 实测规格 | 工程意义 |
| :--- | :--- | :--- |
| **底层宿主机型** | AWS Nitro `EC2 t3.small` | 硬件辅助虚拟化损耗很低，但遵循 T3 突发 CPU 积分模型 |
| **处理器（CPU）** | `Intel Xeon Platinum 8259CL`（1 物理核 2 超线程） | 支持 **`AES-NI`** 与 **`AVX2` / `AVX-512`**，处理 TLS 1.3、AES-GCM 和 ChaCha20 加解密余量充足 |
| **内存（RAM）** | `2 GiB DDR4 2933MHz`（系统可用约 `1.9 GiB`） | **默认无 Swap（`0 B`）**，高并发或运行构建与 CLI 时存在 OOM 风险 |
| **磁盘（Storage）** | `60 GiB NVMe EBS`（根分区 `/` 可用约 `57.1 GiB`） | NVMe 随机 IOPS 充裕，适合放置 2 GB Swapfile 与轻量日志 |
| **网卡（NIC）** | Amazon **ENA**（Elastic Network Adapter，接口名 `ens5`） | 默认 9001 巨帧 MTU，公网通信需开启内核 PMTUD 防黑洞 |
| **流量配额** | **3 TB / UTC 自然月** | **入站（IN）与出站（OUT）合并抵扣**，超额按量扣费 |

### 1.2 `t3.small` 必须正视的两大架构隐患

1. **20% 持续 CPU 突发积分基线（CPU Credit Baseline）**  
   `t3.small` 的 2 个 vCPU 不能 24 小时满载跑到 200%。它的基准持续算力为每 vCPU 平均 20%（整机持续基线约等效 20% 利用率），超过基线就开始消耗此前攒下的突发积分（CPU Credits）。日常个人代理与轻度运维中，实测 `sing-box` 跑到 60+ Mbps 下载时 CPU 占用仅 **`0.1%–0.2%`**，远低于基线。不过仍需给 Hysteria 2 配置合理的 `up_mbps` / `down_mbps` 上限，并且不要在节点上长时间跑无节流的视频转码、全量编译或暴力发包，以免耗尽积分后被大幅限频。
2. **默认零 Swap 容易触发 Linux OOM Killer**  
   Ubuntu 24.04 云镜像默认不配 Swap。2 GiB 物理内存里同时常驻系统服务（`systemd`、SSH、Fail2ban）以及 `sing-box` 和监控脚本，再叠加 `apt upgrade` 或 `agy` CLI，物理内存很快见底，内核 OOM Killer 会直接强杀进程（常见受害者就是 `sing-box` 或当前终端会话）。第 4 章会先补齐 **2 GB Swapfile** 并设置温和的 `vm.swappiness = 10`。

### 1.3 账单与账号防呆必做清单（上线前检查）

> **核心警告**：**AWS 原生没有“到达某金额自动断电或冻结扣费”的开关**。信用卡超额后会自动扣款。以下四项必须在实例上线第一天全部核验落地：

1. **核查 200 美元抵扣金的精确到期日与适用范围**  
   登录 AWS 控制台，进入 **Billing and Cost Management → Credits**，记下每一笔 Credit 的 **Expiration Date（到期日）** 与适用服务清单。不要想当然地拿 200 美元除以 12 美元以为能免费用 16 个月。AWS 赠送的 Credits 通常设有硬性截止日期（例如 6 个月或 12 个月到期作废），过期次日就会直接扣绑定的 VISA 信用卡。在个人日历里提前 15 天设好提醒。
2. **配置两道 AWS Budgets 免费邮件告警**  
   AWS 账户每月免费提供 2 个标准预算（Budgets），全部用上：
   - **第一道：`Zero spend budget`（零实付预警）**  
     选用 AWS 模板里的 `Zero spend budget`，设定实付金额超过 **0.01 美元**立即发邮件。正常抵扣期内实付恒为 0.00 美元。只要收到这封告警，就说明 Credits 已耗尽或过期，或者产生了不在抵扣范围内的额外消费。
   - **第二道：`Monthly cost budget`（15 美元月总成本预警）**  
     按月总费用设置 **15.00 美元**预算（在 12 美元固定套餐外留 3 美元缓冲），在 **Actual 85%（12.75 美元）**、**Actual 100%（15.00 美元）** 以及 **Forecasted 100%** 三个阈值触发邮件告警。
3. **认清 Lightsail 的三大隐形计费项**
   - **IN + OUT 合并计入 3 TB 额度（代理场景流量双倍消耗）**  
     Lightsail 的月度 3 TB 配额按 **`RX（入站） + TX（出站）`** 合并统计，按 **UTC 自然月**归零。服务器用作代理后，本机每下载 **1 GB** 海外视频或模型权重，服务器要先从上游拉取 **1 GB（IN）**，再转发回本地 **1 GB（OUT）**，单次下载实际扣减 **`2 GB`** 配额。换算下来，**3 TB 套餐对应的真实有效代理流量上限约 1.5 TB/月**。超额后出站按约 **0.09 美元/GB** 计费（超 100 GB 就要额外扣 9 美元）。第 7 章的 `vnstat` 自动熔断就是用来在软件层拦住这笔超额费用的。
   - **未绑定实例的闲置 Static IP（0.005 美元/小时）**  
     Lightsail 静态 IP 只要附加（Attached）在实例上就免费。如果删除了旧实例，或者换了新静态 IP 却忘记手动 **Delete** 旧静态 IP，AWS 会按 **0.005 美元/小时**（约 **3.6 美元/月**）持续计费。
   - **快照存储费（0.05 美元/GB/月）**  
     手动快照和自动快照（Automatic Snapshots）都按实际占用容量 **0.05 美元/GB/月** 计费。60 GB 磁盘如果不控制留存份数，每月同样会产生隐形账单。
4. **Root 账号双 MFA 加固**  
   进入 **IAM → Security credentials**，立即为 AWS Root 账号开启 **MFA**，并**绑定两台设备**（例如主力手机的 Authenticator TOTP 加备用手机或物理 YubiKey，单个 Root 账号最多支持 8 个 MFA 设备）。不要只绑单台手机，手机丢失后再走海外账号申诉流程非常麻烦。

## 第 2 章 首次接入排障与本机防环路路由工程

在 Windows 开发机上第一次连接新开的 AWS Lightsail 实例时，很容易碰上一个迷惑性很强的网络故障：服务器刚开机、防火墙已放行 `22/tcp`，`ssh` 却一直卡在握手后超时。本章说明这个故障的底层成因，并给出不随订阅切换失效的 OS 级路由解法。

### 2.1 故障还原：为何 `ssh` 报 `Connection timed out during banner exchange`？

Windows 本机开着 **TUN 虚拟网卡模式**的代理软件（如 FlClash、Clash Verge 或 Mihomo）时，执行 `ssh -v ubuntu@<SERVER_IP>` 经常会出现如下报错：

```text
debug1: Connecting to <SERVER_IP> [<SERVER_IP>] port 22.
debug1: Connection established.
... (长时间卡死无输出) ...
kex_exchange_identification: read: Connection timed out
Connection timed out during banner exchange
```

日志明明写着 `Connection established`，远端 `sshd` 却毫无响应。原因出在 L3 虚拟网卡的本地劫持行为上：

```mermaid
flowchart LR
    subgraph Broken["故障路径: 被 TUN 代理劫持"]
        SSH1["Windows ssh.exe"] -->|"TCP SYN → SERVER_IP:22"| TUN["本机 TUN 虚拟网卡 (伪造本地 SYN-ACK)"]
        TUN -.->|"本地立刻返回 Connection established"| SSH1
        TUN -->|"转发至上游商业代理节点"| Upstream["上游代理出口 (出于风控屏蔽出站 22 端口)"]
        Upstream -->|"静默丢弃"| Drop["SSH Banner 永远超时"]
    end

    subgraph Fixed["修复路径: Windows /32 LPM 直连"]
        SSH2["Windows ssh.exe"] -->|"匹配 SERVER_IP/32 最高优先级路由"| NIC["物理网卡 (以太网 / Wi-Fi)"]
        NIC -->|"家庭宽带直连 HOME_IP"| AWS["Lightsail 防火墙放行 → sshd (:22)"]
    end
```

1. **假三次握手**：TUN 虚拟网卡（如 `Wintun`）会在 Windows 路由表中写入高优先级默认路由，拦截所有出站 TCP 包并在本机内核态**瞬间假应答 TCP 握手**，让 `ssh.exe` 误以为已经连上远端服务器。
2. **上游屏蔽 22 端口**：绝大多数第三方代理节点为防止租户扫描 SSH，会在出站防火墙直接丢弃目标端口 `22/tcp` 的流量。即便偶尔未丢弃，经过代理出口的源 IP 也变成了第三方节点 IP，照样会被 AWS Lightsail 控制台防火墙的 `<HOME_IP>/32` 白名单拦下。
3. **“排除域名”为什么不起作用**：客户端界面里的“排除域名（Bypass Domain）”只对系统 HTTP 代理（WinINET）或域名解析生效。像 `ssh ubuntu@<SERVER_IP>` 这样直连裸 IP、又经过 L3 TUN 网卡的流量，这条排除规则根本拦不住。

### 2.2 双重防环路解决方案

为了同时消除 SSH 断联，以及后续启用自建代理后出现的“本机代理流量又被 TUN 抓回代理”的**路由环路（Routing Loop）**，建议部署两层防护：

#### 防护层一：FlClash / Mihomo 配置文件内声明排除

在代理 YAML 的 `tun` 段和 `rules` 首条显式排除 `<SERVER_IP>/32`（完整生产配置见第 6 章）：

```yaml
tun:
  route-exclude-address:
    - <SERVER_IP>/32

rules:
  - IP-CIDR,<SERVER_IP>/32,DIRECT,no-resolve
```

只靠配置层有个实际问题，一旦你在 FlClash 中切到其他备份订阅或临时配置，这条规则立刻失效，SSH 终端随之假死。

#### 防护层二：操作系统级 `/32` 最长前缀匹配（LPM）直连路由（强烈推荐）

IPv4 路由表严格遵循**最长前缀匹配（Longest Prefix Match, LPM）**原则。只要在 Windows 路由表中为 `<SERVER_IP>/32` 添加一条指向当前物理网卡默认网关的 `/32` 主机路由，它的前缀长度（32 位）永远大于 TUN 网卡写入的 `0.0.0.0/0` 或拆分路由 `0.0.0.0/1 + 128.0.0.0/1`，切换任何代理订阅都不会再影响 SSH 直连。

将下面两个脚本保存到本地运维目录（例如 `d:\ssh`），把默认参数里的 `<SERVER_IP>` 替换为实例公网 IP：

**`bypass_lightsail.ps1`**（自动识别物理网卡与网关，过滤常见虚拟/TUN 网卡，按综合 Metric 择优）：

```powershell
<#
.SYNOPSIS
    将 AWS Lightsail 服务器 IP (<SERVER_IP>/32) 从 FlClash 等 TUN 虚拟网卡排除，
    强制走当前物理网卡直连（Longest Prefix Match，切换任意订阅均持续生效）。

.EXAMPLE
    .\bypass_lightsail.cmd                # 添加临时直连路由（立即生效，重启自动清除）
    .\bypass_lightsail.cmd -Persistent    # 添加永久直连路由（重启后仍保留）
    .\bypass_lightsail.cmd status         # 查看当前 <SERVER_IP> 实际路由出口
    .\bypass_lightsail.cmd remove         # 移除直连路由，完全还原
#>

param(
    [Parameter(Position = 0)]
    [ValidateSet("add", "remove", "status")]
    [string]$Action = "add",

    [string]$ServerIP = "<SERVER_IP>",

    [switch]$Persistent
)

$ErrorActionPreference = "Stop"
if ($ServerIP -notmatch '^\d{1,3}(\.\d{1,3}){3}$') {
    Write-Host "[ERROR] 无效的 IPv4 地址 '$ServerIP'。请先替换脚本默认参数或通过 -ServerIP 传入实例公网 IP。" -ForegroundColor Red
    exit 1
}
$Prefix = "$ServerIP/32"

function Test-IsAdmin {
    $id = [Security.Principal.WindowsIdentity]::GetCurrent()
    $p = New-Object Security.Principal.WindowsPrincipal($id)
    return $p.IsInRole([Security.Principal.WindowsBuiltInRole]::Administrator)
}

function Get-PhysicalDefaultRoute {
    # 排除常见 TUN / 虚拟网卡（若使用自定义 TUN 网卡名，可直接追加到正则中）
    $virtualPattern = 'FlClash|Clash|Mihomo|Wintun|TUN|TAP|Tailscale|WireGuard|ZeroTier|vEthernet|VMware|VirtualBox|Loopback'
    $routes = Get-NetRoute -DestinationPrefix "0.0.0.0/0" -AddressFamily IPv4 -ErrorAction SilentlyContinue |
        Where-Object {
            $_.NextHop -ne "0.0.0.0" -and
            $_.NextHop -notlike "198.18.*" -and
            $_.InterfaceAlias -notmatch $virtualPattern
        } |
        Sort-Object { $_.RouteMetric + (Get-NetIPInterface -InterfaceIndex $_.InterfaceIndex -AddressFamily IPv4).InterfaceMetric }

    return $routes | Select-Object -First 1
}

function Show-Status {
    Write-Host "=== 当前到 $ServerIP 的实际路由 ===" -ForegroundColor Cyan
    $r = Find-NetRoute -RemoteIPAddress $ServerIP -ErrorAction SilentlyContinue | Select-Object -Last 1
    if ($r) {
        $via = if ($r.NextHop -eq "0.0.0.0") { "(直连/链路)" } else { $r.NextHop }
        $isTun = ($r.InterfaceAlias -match 'FlClash|Clash|Mihomo|Wintun|TUN') -or ($r.NextHop -like '198.18.*')
        $tag = if ($isTun) { "[走 TUN 代理]" } else { "[已排除 TUN，走物理直连]" }
        $color = if ($isTun) { "Yellow" } else { "Green" }
        Write-Host ("  网卡: {0} (Idx={1})  网关: {2}  {3}" -f $r.InterfaceAlias, $r.InterfaceIndex, $via, $tag) -ForegroundColor $color
    } else {
        Write-Host "  未找到路由。" -ForegroundColor Red
    }

    $existing = Get-NetRoute -DestinationPrefix $Prefix -AddressFamily IPv4 -ErrorAction SilentlyContinue
    if ($existing) {
        Write-Host "=== 已配置的 /32 专属直连路由 ===" -ForegroundColor Cyan
        $existing | Select-Object DestinationPrefix, InterfaceAlias, InterfaceIndex, NextHop, RouteMetric, PolicyStore | Format-Table -AutoSize
    } else {
        Write-Host "  当前未添加 $Prefix 专属直连路由。" -ForegroundColor DarkGray
    }

    $phys = Get-PhysicalDefaultRoute
    if ($phys) {
        Write-Host ("  检测到的物理网卡默认网关: {0} (Idx={1}) -> {2}" -f $phys.InterfaceAlias, $phys.InterfaceIndex, $phys.NextHop) -ForegroundColor DarkGray
    }
}

if ($Action -eq "status") {
    Show-Status
    exit 0
}

if (-not (Test-IsAdmin)) {
    Write-Host "[ERROR] 修改 Windows 路由表需要管理员权限。请右键以「管理员身份运行」PowerShell 后重试。" -ForegroundColor Red
    exit 1
}

if ($Action -eq "remove") {
    $removed = $false
    foreach ($store in @("ActiveStore", "PersistentStore")) {
        $routes = Get-NetRoute -DestinationPrefix $Prefix -AddressFamily IPv4 -PolicyStore $store -ErrorAction SilentlyContinue
        if ($routes) {
            $routes | Remove-NetRoute -Confirm:$false -ErrorAction SilentlyContinue
            $removed = $true
        }
    }
    if ($removed) {
        Write-Host "[OK] 已移除 $Prefix 的直连排除路由。" -ForegroundColor Green
    } else {
        Write-Host "[INFO] 未发现已存在的 $Prefix 路由，无需移除。" -ForegroundColor Yellow
    }
    Show-Status
    exit 0
}

$phys = Get-PhysicalDefaultRoute
if (-not $phys) {
    Write-Host "[ERROR] 未检测到可用的物理网卡默认网关，请检查网络连接。" -ForegroundColor Red
    exit 1
}

foreach ($store in @("ActiveStore", "PersistentStore")) {
    $old = Get-NetRoute -DestinationPrefix $Prefix -AddressFamily IPv4 -PolicyStore $store -ErrorAction SilentlyContinue
    if ($old) {
        $old | Remove-NetRoute -Confirm:$false -ErrorAction SilentlyContinue
    }
}

$policyStore = if ($Persistent) { "PersistentStore" } else { "ActiveStore" }
New-NetRoute -DestinationPrefix $Prefix -InterfaceIndex $phys.InterfaceIndex -NextHop $phys.NextHop -RouteMetric 1 -PolicyStore $policyStore | Out-Null

if ($Persistent) {
    $activeCheck = Get-NetRoute -DestinationPrefix $Prefix -AddressFamily IPv4 -PolicyStore ActiveStore -ErrorAction SilentlyContinue
    if (-not $activeCheck) {
        New-NetRoute -DestinationPrefix $Prefix -InterfaceIndex $phys.InterfaceIndex -NextHop $phys.NextHop -RouteMetric 1 -PolicyStore ActiveStore | Out-Null
    }
}

$modeText = if ($Persistent) { "永久（重启保留）" } else { "临时（重启自动还原）" }
Write-Host ("[OK] 已添加 {0} 直连路由: {1} -> {2} via {3}" -f $modeText, $Prefix, $phys.InterfaceAlias, $phys.NextHop) -ForegroundColor Green
Show-Status
```

配套快捷入口 **`bypass_lightsail.cmd`**：

```bat
@echo off
powershell -NoProfile -ExecutionPolicy Bypass -File "%~dp0bypass_lightsail.ps1" %*
```

### 2.3 使用与验证命令

在**管理员权限**的 PowerShell 终端中执行：

```powershell
# 1. 添加直连路由（台式机固定网关推荐加 -Persistent；笔记本常换 Wi-Fi/路由器建议用默认临时路由）
.\bypass_lightsail.cmd -ServerIP <SERVER_IP>
.\bypass_lightsail.cmd -ServerIP <SERVER_IP> -Persistent

# 2. 验证实际路由出口（无需管理员权限）
.\bypass_lightsail.cmd status -ServerIP <SERVER_IP>
# 预期输出包含：[已排除 TUN，走物理直连]

# 3. 切换网络/不再需要时一键清理
.\bypass_lightsail.cmd remove -ServerIP <SERVER_IP>
```

> **笔记本切换网络提示**：如果你开启了 `-Persistent` 之后更换了不同网段的路由器（例如从 `192.168.1.1` 切到手机热点 `172.20.10.1`），只需重新运行一次 `.\bypass_lightsail.cmd -ServerIP <SERVER_IP>`，脚本会自动清除旧网关残留并刷新为新物理网关。

## 第 3 章 Ubuntu 24.04 SSH 分层安全加固与版本陷阱

SSH 加固是整台服务器的控制入口，也是最容易因操作顺序失误把自己锁在门外的环节。整个流程按“先建新密钥再删旧密钥、保持现有会话不断、内外防火墙分层”的顺序执行，同时避开 Ubuntu 24.04 引入的两个破坏性变更（`ssh.socket` 激活机制，以及移除 `auth.log` 导致的 Fail2ban 失效）。

### 3.1 防锁死密钥替换流程（先验后删）

1. **在 Windows 本机生成独立 `ed25519` 密钥对**  
   使用 `-a 100` 进行 100 轮 bcrypt KDF 密钥派生，提高离线破解私钥口令的成本（交互提示输入 passphrase 时，可根据安全偏好设置强口令，或直接回车留空以便脚本无交互运行）：

   ```powershell
   ssh-keygen -t ed25519 -a 100 -C "lightsail-admin" -f "$env:USERPROFILE\.ssh\id_ed25519_lightsail"
   ```

2. **收紧 Windows NTFS 私钥权限（ACL 锁死）**  
   Windows OpenSSH 会严格校验私钥 ACL，若存在 `BUILTIN\Users` 或继承权限会直接拒绝使用（下文中的默认 `.pem` 即第 10 章中的 `<INIT_PEM_PATH>`）：

   ```powershell
   icacls "$env:USERPROFILE\.ssh\id_ed25519_lightsail" /inheritance:r /grant:r "$env:USERNAME:(R)"
   # 若首次仍需用下载的默认 .pem 登录，同样先对其锁死权限：
   icacls ".\LightsailDefaultKey-us-east-2.pem" /inheritance:r /grant:r "$env:USERNAME:(R)"
   ```

3. **将新公钥追加到远端（不要覆盖原有 `.pem` 公钥）**  
   先用 AWS Lightsail 默认 `.pem`（或网页端 Browser SSH）连入实例，把本机 `$env:USERPROFILE\.ssh\id_ed25519_lightsail.pub` 追加进 `/home/ubuntu/.ssh/authorized_keys`，并用 `tr -d '\r'` 去掉 Windows PowerShell 管道可能带入的回车符：

   ```powershell
   Get-Content -Raw "$env:USERPROFILE\.ssh\id_ed25519_lightsail.pub" | ssh -i ".\LightsailDefaultKey-us-east-2.pem" ubuntu@<SERVER_IP> "mkdir -p ~/.ssh && chmod 700 ~/.ssh && tr -d '\r' >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
   ```

4. **配置本机 `~/.ssh/config` 别名**（完整性能调优参数见第 4.4 节，此处先完成基础别名验证）：

   ```sshconfig
   Host lightsail
       HostName <SERVER_IP>
       User ubuntu
       Port 22
       IdentityFile ~/.ssh/id_ed25519_lightsail
       IdentitiesOnly yes
   ```

5. **先验后删**：新开一个 PowerShell 窗口执行 `ssh lightsail`，确认新 `ed25519` 密钥顺利登录后，再在服务器上备份配置并移除默认 Lightsail RSA 公钥（加 `test -s` 防止误清成空文件）：

   ```bash
   # 完整备份 /etc/ssh 原始配置以备回滚
   sudo cp -a /etc/ssh "/root/ssh-backup-$(date +%Y%m%d%H%M%S)"

   # 仅移除旧 ssh-rsa 行，确认结果非空后再覆盖 authorized_keys
   grep -v '^ssh-rsa ' ~/.ssh/authorized_keys > ~/.ssh/authorized_keys.tmp \
     && test -s ~/.ssh/authorized_keys.tmp \
     && mv ~/.ssh/authorized_keys.tmp ~/.ssh/authorized_keys \
     && chmod 600 ~/.ssh/authorized_keys
   ```

### 3.2 Ubuntu 24.04 关键陷阱一：`ssh.socket` 覆盖 `sshd_config`

> **版本变更提示**：Ubuntu 24.04 LTS 默认采用 **systemd socket activation（`ssh.socket`）** 托管 22 端口监听。如果按 Ubuntu 20.04/22.04 的老做法，只修改 `/etc/ssh/sshd_config` 中的 `AddressFamily inet` 和 `ListenAddress 0.0.0.0` 并重启 `ssh`，`ss -tulpn` 里依然会出现 `[::]:22`（IPv6 监听），因为端口是由 `systemd` 提前绑定再移交给 `sshd` 的。

必须同时配置 `sshd_config.d` 最高优先级文件与 `ssh.socket.d` 覆盖单元：

#### 第一步：写入 `/etc/ssh/sshd_config.d/00-hardening.conf`

OpenSSH 配置遵循 **first-match-wins（首次匹配生效）** 原则，而 Ubuntu 云镜像默认会在 `/etc/ssh/sshd_config.d/` 下放置 `50-cloud-init.conf`、`60-cloudimg-settings.conf` 等文件。命名为 **`00-hardening.conf`** 可确保加固策略优先级最高。同时，OpenSSH 9.6 已移除废弃指令 `Protocol 2` 和 `ChallengeResponseAuthentication`，必须改用现代标准的 `KbdInteractiveAuthentication no`：

```bash
sudo tee /etc/ssh/sshd_config.d/00-hardening.conf >/dev/null <<'EOF'
# Managed SSH hardening
Port 22
AddressFamily inet
ListenAddress 0.0.0.0

PermitRootLogin no
AllowUsers ubuntu

PubkeyAuthentication yes
AuthorizedKeysFile .ssh/authorized_keys
PasswordAuthentication no
PermitEmptyPasswords no
KbdInteractiveAuthentication no
UsePAM yes

MaxAuthTries 3
MaxSessions 5
LoginGraceTime 30

X11Forwarding no
AllowTcpForwarding no
AllowAgentForwarding no
PermitTunnel no
PermitUserEnvironment no

ClientAliveInterval 300
ClientAliveCountMax 2
LogLevel VERBOSE
EOF
```

> **开发扩展说明**：`AllowTcpForwarding no` 彻底封堵了滥用 SSH 做端口转发的通道。若日后确需使用 VS Code Remote-SSH 或临时 SSH 隧道，仅需将该项改为 `yes` 并执行 `sudo systemctl reload ssh` 即可。

#### 第二步：写入 `ssh.socket` Drop-in `/etc/systemd/system/ssh.socket.d/10-ipv4-only.conf`

systemd 的列表类指令（如 `ListenStream`）默认是**追加**行为，因此必须先写一行空的 `ListenStream=` 将系统默认配置清零，再写入 `0.0.0.0:22`：

```bash
sudo mkdir -p /etc/systemd/system/ssh.socket.d
sudo tee /etc/systemd/system/ssh.socket.d/10-ipv4-only.conf >/dev/null <<'EOF'
[Socket]
ListenStream=
ListenStream=0.0.0.0:22
EOF
```

#### 第三步：语法预检与无断联重载

**严禁关闭当前已登录的 SSH 窗口！** 先用 `sshd -t` 验证无任何语法或废弃选项告警，再依次重载：

```bash
sudo sshd -t
sudo systemctl daemon-reload
sudo systemctl restart ssh.socket ssh.service
```

### 3.3 分层防火墙策略（动态家庭宽带防锁死原则）

家庭宽带的公网 IPv4 通常是动态的，路由器重拨或隔几天就会变化。如果把 `22/tcp` 在 Ubuntu 内部的 `UFW` 里写死为 `allow from <HOME_IP>`，一旦宽带换了 IP，本地客户端连不上，连 **AWS Lightsail 网页控制台的 Browser SSH**（后端从 AWS 内部网段访问 22 端口）也会被 UFW 拦在外面，实例就没法再远程管理。

更稳妥的分层做法是**外层白名单 + 内层限速**：

| 防火墙层级 | 管理职责 | `22/tcp` 精确配置 | IPv6 策略 |
| :--- | :--- | :--- | :--- |
| **外层：AWS Lightsail 控制台防火墙** | **源 IP 强白名单**（随时可在 AWS 网页端更新） | 仅放行 `<HOME_IP>/32`，删除所有 `0.0.0.0/0` 规则，并开启 **Lightsail Browser SSH (IPv4)** 作为应急入口 | **全部关闭**（Browser SSH 也取消勾选 IPv6） |
| **内层：Ubuntu UFW** | **默认拒绝 + 抗爆破限速**（不锁死单 IP，保证 Browser SSH 始终可用） | `ufw limit proto tcp from any to 0.0.0.0/0 port 22`（单源 IP 30 秒内超 6 次新建连接即丢弃） | 入站全拒绝（不写任何 IPv6 allow 规则） |

在 Ubuntu 上执行 UFW 初始化：

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw limit proto tcp from any to 0.0.0.0/0 port 22 comment 'SSH IPv4 rate-limited'
sudo ufw --force enable
sudo ufw status numbered
```

### 3.4 Ubuntu 24.04 关键陷阱二：Fail2ban 缺少 `python3-systemd` 导致启动崩溃

> **版本变更提示**：Ubuntu 24.04 默认移除了 `rsyslog` 与 `/var/log/auth.log`，SSH 认证事件全部写入 `systemd-journald`。直接安装 `fail2ban` 并沿用默认文件日志后端，服务会报错 `Failed during configuration: Have not found any log file for sshd jail` 而启动失败。

必须同时安装 **`fail2ban`** 与 **`python3-systemd`**，并显式指定 `backend = systemd` 与 `banaction = ufw`：

```bash
sudo apt-get update
sudo apt-get install -y fail2ban python3-systemd

sudo tee /etc/fail2ban/jail.d/sshd.local >/dev/null <<'EOF'
[DEFAULT]
ignoreip = 127.0.0.1/8 ::1

[sshd]
enabled = true
port = 22
backend = systemd
banaction = ufw
maxretry = 5
findtime = 10m
bantime = 1h
bantime.increment = true
bantime.factor = 2
bantime.maxtime = 24h
EOF

sudo systemctl enable --now fail2ban
sudo fail2ban-client status sshd
```

单个 IP 在 10 分钟内认证失败 5 次，Fail2ban 会调用 UFW 插入封禁规则，首次封禁 `1h`，累犯按 2 倍递增，最长封禁 `24h`。

### 3.5 端到端安全验收清单

加固完成后，在**全新终端**按下面清单逐项实测（连同负向拒绝测试一起做完）：

| # | 验收测试项 | 执行命令（在本地 Windows 或远端） | 预期通过标准 |
| :-: | :--- | :--- | :--- |
| 1 | 新 `ed25519` 密钥登录 | `ssh lightsail "whoami && hostname"` | 输出 `ubuntu` 及主机名，返回码 `0` |
| 2 | 旧默认 `.pem` 已失效 | `ssh -o IdentitiesOnly=yes -i .\LightsailDefaultKey-us-east-2.pem ubuntu@<SERVER_IP>` | 被拒绝：`Permission denied (publickey).` |
| 3 | 密码/交互认证已禁用 | `ssh -o PubkeyAuthentication=no -o PreferredAuthentications=password,keyboard-interactive ubuntu@<SERVER_IP>` | 立即被拒绝，不弹出密码输入框 |
| 4 | `root` 登录已禁用 | `ssh -o IdentitiesOnly=yes -i "$env:USERPROFILE\.ssh\id_ed25519_lightsail" root@<SERVER_IP>` | 被拒绝：`Permission denied (publickey).` |
| 5 | 仅监听 IPv4 `0.0.0.0:22` | `ssh lightsail "sudo ss -tulpn \| grep ':22'"` | 仅存在 `0.0.0.0:22`，**严禁出现 `[::]:22` 或 `*:22`** |
| 6 | UFW 与 Fail2ban 运行态 | `ssh lightsail "sudo ufw status numbered && sudo fail2ban-client status sshd"` | UFW 为 `Status: active` 且仅含 IPv4 规则，Fail2ban `sshd` jail 正常运行无报错 |

## 第 4 章 服务器基础资源与内核 TCP/UDP 协议栈调优

SSH 和防火墙配好后，接下来解决 `t3.small` 的内存稳态问题，并针对跨太平洋高延迟（200–370 ms RTT）和晚高峰轻微随机丢包，调整 Linux 内核网络参数。

### 4.1 2 GB Swapfile 防 OOM 与屏蔽无用固件服务

在 2 GiB 物理内存的实例上，新建 2 GB Swapfile 并把 `vm.swappiness` 压到 `10`。这样日常热页不会过早换出拖慢延迟，内存冲高时又能给系统留出缓冲，避免触发 OOM Killer：

```bash
# 1. 创建并挂载 2 GB Swapfile
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile

# 2. 写入 /etc/fstab 保证重启自动挂载（先查重避免重复追加）
grep -q '^/swapfile ' /etc/fstab || echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab

# 3. 调整内存换页与目录项缓存回收倾向
sudo tee /etc/sysctl.d/99-swap-tuning.conf >/dev/null <<'EOF'
vm.swappiness = 10
vm.vfs_cache_pressure = 50
EOF
sudo sysctl --system

# 4. 屏蔽云虚拟机完全无用的硬件固件更新守护进程（节省 30-50 MB 内存与周期性 CPU 唤醒）
sudo systemctl disable --now fwupd.service fwupd-refresh.timer
sudo systemctl mask fwupd.service fwupd-refresh.timer

# 5. 验证 Swap 生效
free -h && swapon --show
```

### 4.2 晚高峰跨洋传输崩塌根因取证

在未调优的默认 Ubuntu 24.04 内核上，晚高峰从俄亥俄单流下载 1 MB 不可压缩随机数据，实测 30 秒直接超时，有效速率掉到约 `11.7 KB/s`。

传输过程中用 `ss -ti` 抓取该 TCP 连接的实时内核状态，能直接看到两处瓶颈：

1. **CUBIC 拥塞控制在高 RTT 链路上的丢包雪崩**  
   在 310–370 ms 的跨洋链路上，默认的 `cubic` 算法把任何丢包都当成链路严重拥塞。实测只发生 3 次随机丢包后，`ss -ti` 显示发送窗口 `cwnd` 直接跌到 **`2`**，内核测算发送速率降到 **`58.7 kbps`**，在 300+ ms RTT 下爬升恢复极慢。
2. **PMTUD（路径最大传输单元发现）黑洞风险**  
   AWS 内部 ENA 网卡默认开启 **MTU 9001**（Jumbo Frame），Windows 本机 TUN 虚拟网卡也常配为 **MTU 9000**，而中间经过的中国家庭宽带 PPPoE 实际 MTU 往往只有 `1492` 或 `1480`。沿途运营商路由器一旦丢弃 `ICMP Fragmentation Needed` 报文，两端就会陷入黑洞反复重传。

### 4.3 内核协议栈调优（BBR + FQ + PMTUD + 16 MB BDP 缓冲）

高带宽时延积（High-BDP）链路的理论缓冲需求为 $\text{BDP} = \text{Bandwidth} \times \text{RTT}$。按 300 Mbps × 350 ms 计算，BDP 约为 13.1 MB。据此将 TCP 与 UDP 的内核收发缓冲区上限统一提高到 **16 MB（`16777216` 字节）**，同时切换为基于带宽/RTT 建模的 **TCP BBR + FQ Pacing**，不再遇到随机丢包就把窗口砍半。**`rmem_max` 和 `wmem_max` 提到 16 MB，也是后面 Hysteria 2 与 TUIC v5（基于 UDP/QUIC）能跑满 60+ Mbps 的前提条件**。

执行以下配置：

```bash
# 1. 开机自动加载 tcp_bbr 内核模块
echo 'tcp_bbr' | sudo tee /etc/modules-load.d/bbr.conf >/dev/null
sudo modprobe tcp_bbr

# 2. 写入跨太平洋高 RTT 网络调优参数
sudo tee /etc/sysctl.d/99-network-tuning.conf >/dev/null <<'EOF'
# High-RTT cross-Pacific TCP optimization (no security impact)
net.core.default_qdisc = fq
net.ipv4.tcp_congestion_control = bbr

# Prevent PMTUD blackholes (AWS 9001 MTU / PPPoE / TUN)
net.ipv4.tcp_mtu_probing = 1
net.ipv4.tcp_base_mss = 1024

# Keep persistent/interactive SSH connections warm
net.ipv4.tcp_slow_start_after_idle = 0

# Reduce bufferbloat for responsive interactive SSH
net.ipv4.tcp_notsent_lowat = 16384

# High-BDP TCP/UDP buffers (16 MB max)
net.core.rmem_max = 16777216
net.core.wmem_max = 16777216
net.ipv4.tcp_rmem = 4096 131072 16777216
net.ipv4.tcp_wmem = 4096 131072 16777216
net.ipv4.tcp_fastopen = 3
EOF

# 3. 立即生效并验证
sudo sysctl --system
sysctl net.core.default_qdisc net.ipv4.tcp_congestion_control net.ipv4.tcp_mtu_probing net.core.rmem_max net.core.wmem_max
```

关键参数原理解析：
- `tcp_mtu_probing = 1` + `tcp_base_mss = 1024`：仅在检测到黑洞重传时主动按 RFC 4821 自动探测安全 MSS，不增加正常流量开销。
- `tcp_slow_start_after_idle = 0`：防止交互式 SSH 或长连接代理空闲几秒后拥塞窗口被强制打回初始慢启动状态。
- `tcp_notsent_lowat = 16384`：限制内核未发送队列积压（16 KB），显著减轻 Bufferbloat，让交互式命令行响应更跟手。
- `tcp_fastopen = 3`：同时为客户端与服务端启用 TCP Fast Open（TFO），降低新建连接延迟。

### 4.4 本机 `~/.ssh/config` 完整调优模板

在 Windows 本机 `%USERPROFILE%\.ssh\config` 中写入如下配置，优先选用能吃满 Xeon 8259CL 硬件 `AES-NI` 指令集的 `aes128-gcm@openssh.com`，关闭徒耗 CPU 且容易破坏大包流水的内置 zlib 压缩：

```sshconfig
Host lightsail
    HostName <SERVER_IP>
    User ubuntu
    Port 22
    IdentityFile ~/.ssh/id_ed25519_lightsail
    IdentitiesOnly yes
    Ciphers aes128-gcm@openssh.com,chacha20-poly1305@openssh.com,aes256-gcm@openssh.com
    Compression no
    IPQoS throughput
    TCPKeepAlive yes
    ServerAliveInterval 30
    ServerAliveCountMax 3
```

### 4.5 优化前后实测基准对比（晚高峰实测）

| 测试场景 | 优化前（默认 CUBIC / `scp`） | 优化后（BBR + FQ + `xfer.py`） | 提升幅度 |
| :--- | :--- | :--- | :---: |
| **1 MB 不可压缩随机数据单流下载** | 30s 超时（约 `11.7 KB/s`） | **`12.90s`（`79.4 KB/s`）** | **~6.8×** |
| **100 个小文件（1.57 MB）上传** | `scp -r` 约 1–2 分钟 | `xfer push` 流式 `zstd` 仅传 `41.68 KB`，**`4.10s`（等效 `391 KB/s`）** | **~20×** |
| **100 个小文件（1.57 MB）下载** | 逐文件往返握手极慢 | `xfer pull` 流式 `zstd` 仅传 `54.81 KB`，**`6.93s`（等效 `232 KB/s`）** | **~15×** |
| **2 MB 不可压缩文件并发上传** | 单流无断点续传 | `xfer push -j 3` 免压缩直传，峰值 **`166 KB/s`**，SHA-256 校验通过 | 突破单信道窗口 |

## 第 5 章 零成本三核高速代理架构设计与落地（`sing-box v1.14`）

在不买域名、不租中转服务器，也不放松既有安全限制的前提下，本章将代理从早期的 SSH SOCKS5 过渡方案升级为 **`sing-box v1.14` 单进程三核互补架构**。

### 5.1 为什么彻底淘汰 SSH SOCKS5 代理，以及 Mihomo DNS 陷阱复盘

早期直接用 `ssh -D` 搭 SOCKS5 代理，在跨太平洋晚高峰环境下有三个绕不开的结构缺陷：

1. **TCP-over-TCP 拥塞雪崩与队头阻塞（HOL Blocking）**：浏览器的几十条并发 HTTPS 连接塞在同一条 SSH TCP 隧道里。外层隧道只要丢 1 个包，所有内层连接都要停下来等重传，内层 TCP 又误判拥塞跟着重传，吞吐很快垮掉。
2. **不支持 UDP 转发**：SSH 动态转发只能传 TCP。现代网站的 HTTP/3（QUIC）连接会反复超时降级，更麻烦的是**浏览器 WebRTC 的 UDP STUN 探测会绕过代理直连家庭宽带，直接暴露真实国内 IP**。
3. **单信道窗口上限**：OpenSSH 协议层内置约 2 MB 通道流控窗口，在高 RTT 链路上天然吃不满带宽。

早期配置客户端 DNS 时，还踩过一个隐蔽的 **Mihomo `fallback` 直连 DoH 坑**。不少网传配置会在 `dns.fallback` 里写入 `https://8.8.8.8/dns-query`，却漏加 `#PROXY` 路由标记。在国内宽带直连环境下，对 `8.8.8.8` 的直连探测会白等 4–5 秒超时，同时把本该加密发往海外的域名查询暴露在本地网络里。第 6 章的 DNS 蓝图已去掉这段逻辑。

### 5.2 四协议控制变量压测与选型定案

我们在晚高峰同一时间窗口、同一台机器和同一个进程里，用压测脚本 `bench_proxy.py` 对四个候选协议做了 5 项指标的背靠背实测（所有有效测试均校验出口 IP 严格等于 `<SERVER_IP>`），按结果留优删劣：

| 协议方案 | 传输层与端口 | TTFB P50 / P95 | 持续下载速率 | 持续上传速率 | 20 并发突发（成功率） | 服务端资源（CPU / RAM） | 最终决策 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **C1: Hysteria 2（10 MB）** | UDP `443/udp` | `613 / 1086 ms` | `4.93 MB/s` (`39.4 Mbps`) | `2.53 MB/s` (`20.2 Mbps`) | `1.01 s` (`20/20`) | `0.1%` / `67.2 MB` | 晋级长测 |
| **C1: Hysteria 2（30 MB 长测）** | UDP `443/udp` | `605 / 976 ms` | **`7.86 MB/s` (`62.9 Mbps`)** | **`2.65 MB/s` (`21.2 Mbps`)** | `0.98 s` (`20/20`) | **`0.2%`** / `70.0 MB` | **保留：主力高速协议**（无 QoS 衰减） |
| **C2: TUIC v5** | UDP `8444/udp` | **`558 / 631 ms`** | `3.95 MB/s` (`31.6 Mbps`) | `0.34 MB/s` (`2.7 Mbps`) | **`0.71 s` (`20/20`)** | `0.1%` / `71.8 MB` | **保留：低抖动网页 / 省电协议** |
| **C3: VLESS + REALITY** | TCP `443/tcp` | `1197 / 1479 ms` | `1.80 MB/s` (`14.4 Mbps`) | `0.92 MB/s` (`7.3 Mbps`) | `1.44 s` (`20/20`) | `0.1%` / `74.9 MB` | **保留：纯 TCP 抗限速兜底** |
| **C4: AnyTLS** | TCP `8440/tcp` | `942 / 1980 ms`（仅 `7/16` 成功） | `3.42 MB/s` (`27.4 Mbps`) | `0.31 MB/s` (`2.5 Mbps`) | `5.35 s`（最慢 `5.30 s`） | `0.1%` / `68.8 MB` | **淘汰：出口检测超时，删除配置并关端口** |
| **C0: SSH SOCKS5 基线** | TCP `22/tcp` | 高抖动 / 无 UDP | 单流易崩塌 | 极慢 | 严重队头阻塞 | — | **淘汰：隐私体检 `-51 分`** |

**实测选型结论**：
- **吞吐与延迟互补**：主力 **Hysteria 2** 在 30 MB 持续下载中速率稳步爬升，达到 **`7.86 MB/s (62.9 Mbps)`** 下载与 **`2.65 MB/s (21.2 Mbps)`** 上传，说明当前宽带晚高峰对 `443/udp` 没有明显 QoS 限速。**TUIC v5** 靠 QUIC BBR 与 0-RTT 拿到全场最低尾延迟（P95 `631 ms`）和最快 20 并发突发（`0.71 s`）。**VLESS-REALITY** 复用 `443/tcp`（与 Hy2 `443/udp` 互不冲突），在公司、酒店或蜂窝网络严格限制 UDP 时接管流量。
- **隐私与连通性改善**：综合连接体检评分从 SSH 方案的 **`-51 分`** 升至 **`-6 分`**。WebRTC 与 DNS 泄露全部清零，低速扣分归零，主流海外服务连通性达到 **`+3`（全部可用）**。

### 5.3 `sing-box v1.14+` 部署与四个关键配置要点

#### 步骤 1：安装官方 `.deb` 发行版

直接从 `SagerNet/sing-box` 官方 GitHub Releases 拉取最新版 `linux-amd64.deb` 安装（以实测验证的 `1.14.12` 为例，部署时可替换为最新稳定 `1.14.x`）。官方 `.deb` 会自动创建低权系统用户 `sing-box` 与标准 `systemd` 服务单元：

```bash
SB_VER="1.14.12"
curl -fL "https://github.com/SagerNet/sing-box/releases/download/v${SB_VER}/sing-box_${SB_VER}_linux_amd64.deb" -o /tmp/sing-box.deb
sudo dpkg -i /tmp/sing-box.deb
rm -f /tmp/sing-box.deb
sing-box version
```

#### 步骤 2：要点 #1，`systemd` 沙箱 Drop-in 必须先清空 Capability

官方 `/usr/lib/systemd/system/sing-box.service` 为了兼容透明代理 TUN 模式，默认赋予了 `CAP_NET_ADMIN`、`CAP_NET_RAW` 以及 `CAP_SYS_PTRACE`、`CAP_DAC_READ_SEARCH` 等高危特权。纯服务端代理进程其实只需要 **`CAP_NET_BIND_SERVICE`** 来绑定 `443` 低端口。

> **关键陷阱**：systemd Drop-in 文件里的 `CapabilityBoundingSet` 和 `AmbientCapabilities` 默认是**追加语义**。如果不先写一行空赋值清零，原有高危特权会全部保留。

写入 `/etc/systemd/system/sing-box.service.d/10-hardening.conf`：

```bash
sudo mkdir -p /etc/systemd/system/sing-box.service.d
sudo tee /etc/systemd/system/sing-box.service.d/10-hardening.conf >/dev/null <<'EOF'
[Service]
User=sing-box
Group=sing-box
AmbientCapabilities=
AmbientCapabilities=CAP_NET_BIND_SERVICE
CapabilityBoundingSet=
CapabilityBoundingSet=CAP_NET_BIND_SERVICE
NoNewPrivileges=true
ProtectSystem=strict
ProtectHome=true
PrivateTmp=true
ReadOnlyPaths=/etc/sing-box
LimitNOFILE=65536
EOF
sudo systemctl daemon-reload
```

加上这层隔离后，就算极端情况下代理进程被攻破，攻击者也被限制在低权沙箱里，既读不到 `/home/ubuntu` 下的 SSH 私钥与 `agy` 凭证，也改不了系统文件或提权。

#### 步骤 3：要点 #2，`-C /etc/sing-box` 目录级通配加载陷阱

查看官方单元文件可以看到它的启动命令：

```ini
ExecStart=/usr/bin/sing-box -D /var/lib/sing-box -C /etc/sing-box run
```

`-C /etc/sing-box` 会自动扫描并合并加载 `/etc/sing-box/` 下的**每一个 `.json` 文件**。千万不要在 `/etc/sing-box/` 里留存 `config.bak.json`、`test.json` 或任何临时 JSON 文件，否则 `sing-box` 会因为重复端口或重复 tag 启动失败。备份文件应统一放在 `/root/` 等外部目录。

#### 步骤 4：要点 #3 与 #4，探测 REALITY 目标站并生成带 SAN 的 ECDSA 证书

1. **挑选 REALITY 目标站**  
   目标站需要离本机机房近、支持 TLS 1.3 + X25519 + HTTP/2 且不重定向降级。我们在 `us-east-2` 实测 `aws.amazon.com` 的握手 RTT 仅 **`0.58 ms`**，是最合适的同厂伪装目标：

   ```bash
   # 实测到 aws.amazon.com 的 TCP 建连延迟与 TLS 1.3 + H2 支持
   curl -so /dev/null -w "tcp=%{time_connect}s tls=%{time_appconnect}s http_ver=%{http_version}\n" https://aws.amazon.com
   openssl s_client -connect aws.amazon.com:443 -servername aws.amazon.com -tls1_3 -alpn h2 </dev/null 2>/dev/null | grep -E "Protocol|Cipher|ALPN|Peer temp key"
   ```

2. **生成全套随机凭证与带 SAN 扩展的自签证书**  
   > **关键陷阱**：现代 Go `crypto/tls`（`sing-box` 和 `Mihomo` 均基于 Go）已经废弃仅依赖 Common Name（`CN=`）的校验逻辑。自签证书必须通过 **`-addext "subjectAltName=DNS:aws.amazon.com,IP:<SERVER_IP>"`** 写入 SAN 扩展，否则客户端握手会直接报错。

   在服务器上运行以下命令生成独立凭证与证书（将 `<SERVER_IP>` 替换为实例公网 IP）：

   ```bash
   # 1. 创建目录与安全权限
   sudo install -d -o root -g sing-box -m 0750 /etc/sing-box

   # 2. 生成带 SAN 扩展的 ECDSA P-256 自签证书（10 年有效期，仅供零域名 Pinning 使用）
   sudo openssl ecparam -name prime256v1 -genkey -noout -out /etc/sing-box/key.pem
   sudo openssl req -new -x509 -key /etc/sing-box/key.pem -out /etc/sing-box/cert.pem -days 3650 \
     -subj "/CN=aws.amazon.com" \
     -addext "subjectAltName=DNS:aws.amazon.com,IP:<SERVER_IP>"

   sudo chown root:sing-box /etc/sing-box/cert.pem /etc/sing-box/key.pem
   sudo chmod 0644 /etc/sing-box/cert.pem
   sudo chmod 0640 /etc/sing-box/key.pem

   # 3. 提取客户端 SSL Pinning 所需的 64 位小写 SHA-256 指纹 (<CERT_SHA256>)
   echo "CERT_SHA256=$(openssl x509 -in /etc/sing-box/cert.pem -noout -fingerprint -sha256 | awk -F= '{print tolower($2)}' | tr -d ':')"

   # 4. 生成 REALITY X25519 密钥对与 short_id
   sing-box generate reality-keypair
   echo "REALITY_SHORT_ID=$(openssl rand -hex 8)"

   # 5. 生成 PC(owner) 与 手机(mobile) 两套完全隔离的用户凭证
   echo "VLESS_UUID_OWNER=$(sing-box generate uuid)"
   echo "VLESS_UUID_MOBILE=$(sing-box generate uuid)"
   echo "HY2_PASSWORD_OWNER=$(openssl rand -base64 48 | tr -dc 'A-Za-z0-9' | head -c 24)"
   echo "HY2_PASSWORD_MOBILE=$(openssl rand -base64 48 | tr -dc 'A-Za-z0-9' | head -c 24)"
   echo "TUIC_UUID_OWNER=$(sing-box generate uuid)"
   echo "TUIC_PASSWORD_OWNER=$(openssl rand -base64 48 | tr -dc 'A-Za-z0-9' | head -c 24)"
   echo "TUIC_UUID_MOBILE=$(sing-box generate uuid)"
   echo "TUIC_PASSWORD_MOBILE=$(openssl rand -base64 48 | tr -dc 'A-Za-z0-9' | head -c 24)"
   ```

#### 步骤 5：写入 `sing-box v1.14` 生产配置文件

以下 JSON 符合 **`sing-box v1.14`** 无弃用告警语法：路由嗅探与阻断使用 v1.11+ 的 **`action: "sniff"`** 和 **`action: "reject"`**，不再沿用旧版 inbound 内联 `sniff` 与 `block` outbound。其中的 `ip_is_private: true -> reject` 规则用来封堵代理流量访问内网回环或 AWS 实例元数据接口 **`169.254.169.254`**，防止通过代理发起 SSRF 读取实例元数据：

```bash
sudo tee /etc/sing-box/config.json >/dev/null <<'EOF'
{
  "log": {
    "level": "warn",
    "timestamp": true
  },
  "inbounds": [
    {
      "type": "vless",
      "tag": "vless-reality-in",
      "listen": "0.0.0.0",
      "listen_port": 443,
      "users": [
        {
          "name": "owner",
          "uuid": "<VLESS_UUID_OWNER>",
          "flow": "xtls-rprx-vision"
        },
        {
          "name": "mobile",
          "uuid": "<VLESS_UUID_MOBILE>",
          "flow": "xtls-rprx-vision"
        }
      ],
      "tls": {
        "enabled": true,
        "server_name": "aws.amazon.com",
        "reality": {
          "enabled": true,
          "handshake": {
            "server": "aws.amazon.com",
            "server_port": 443
          },
          "private_key": "<REALITY_PRIVATE_KEY>",
          "short_id": "<REALITY_SHORT_ID>"
        }
      }
    },
    {
      "type": "hysteria2",
      "tag": "hy2-in",
      "listen": "0.0.0.0",
      "listen_port": 443,
      "up_mbps": 100,
      "down_mbps": 300,
      "ignore_client_bandwidth": false,
      "masquerade": "https://aws.amazon.com",
      "users": [
        {
          "name": "owner",
          "password": "<HY2_PASSWORD_OWNER>"
        },
        {
          "name": "mobile",
          "password": "<HY2_PASSWORD_MOBILE>"
        }
      ],
      "tls": {
        "enabled": true,
        "alpn": [
          "h3"
        ],
        "certificate_path": "/etc/sing-box/cert.pem",
        "key_path": "/etc/sing-box/key.pem"
      }
    },
    {
      "type": "tuic",
      "tag": "tuic-in",
      "listen": "0.0.0.0",
      "listen_port": 8444,
      "users": [
        {
          "name": "owner",
          "uuid": "<TUIC_UUID_OWNER>",
          "password": "<TUIC_PASSWORD_OWNER>"
        },
        {
          "name": "mobile",
          "uuid": "<TUIC_UUID_MOBILE>",
          "password": "<TUIC_PASSWORD_MOBILE>"
        }
      ],
      "congestion_control": "bbr",
      "auth_timeout": "3s",
      "zero_rtt_handshake": true,
      "heartbeat": "10s",
      "tls": {
        "enabled": true,
        "alpn": [
          "h3"
        ],
        "certificate_path": "/etc/sing-box/cert.pem",
        "key_path": "/etc/sing-box/key.pem"
      }
    }
  ],
  "outbounds": [
    {
      "type": "direct",
      "tag": "direct"
    }
  ],
  "route": {
    "rules": [
      {
        "action": "sniff"
      },
      {
        "ip_is_private": true,
        "action": "reject"
      }
    ],
    "final": "direct"
  }
}
EOF

sudo chown root:sing-box /etc/sing-box/config.json
sudo chmod 0640 /etc/sing-box/config.json
```

> **带宽协商说明**：服务端 Hysteria 2 的 `up_mbps: 100` / `down_mbps: 300` 是服务端允许的速率上限，`ignore_client_bandwidth: false` 允许 PC 端（`up: 30 Mbps` / `down: 250 Mbps`）和手机蜂窝端（`up: 20 Mbps` / `down: 150 Mbps`）按自身实际物理宽带协商速率，避免盲目发包触发运营商 UDP 限速或消耗 `t3.small` 的 CPU 积分。

#### 步骤 6：语法校验、放行 UFW IPv4 端口并启动服务

```bash
# 1. 严格校验配置语法（返回码 0 且无 deprecation 报错）
sudo sing-box check -C /etc/sing-box

# 2. 在 Ubuntu UFW 中精准放行三个 IPv4-only 数据面端口
sudo ufw allow proto tcp from any to 0.0.0.0/0 port 443 comment 'sing-box VLESS-REALITY'
sudo ufw allow proto udp from any to 0.0.0.0/0 port 443 comment 'sing-box Hysteria2'
sudo ufw allow proto udp from any to 0.0.0.0/0 port 8444 comment 'sing-box TUICv5'

# 3. 启动并设为开机自启
sudo systemctl enable --now sing-box
sudo systemctl status sing-box --no-pager

# 4. 验证进程监听：仅 0.0.0.0 的 443/tcp、443/udp、8444/udp，且运行用户为 sing-box
sudo ss -tulpn | grep sing-box
ps -o user,pid,%cpu,rss,comm -C sing-box
```

## 第 6 章 PC 端与手机蜂窝端 FlClash（Mihomo）生产配置全解析

服务端启动只是第一步。日常用起来稳不稳、会不会泄露 DNS，取决于客户端（FlClash / Mihomo）的字段写法、证书固定方式、DNS 分流规则，以及移动蜂窝网络的 MTU 控制。

### 6.1 Mihomo 源码级配置要点（`component/ca` 实证）

在无公网域名、采用自签证书的场景下，不少旧教程和 AI 模型会给出两类直接导致失败的错误写法：

1. **错误写法一：把 `certificate:` 当作服务端自签证书固定字段**  
   对照 `MetaCubeX/mihomo` 源码（`component/ca/config.go` 与 `component/ca/fingerprint.go`）可以确认：节点（proxy）级别如果只填 `certificate: | -----BEGIN CERTIFICATE----- ...` 而没配对 `private-key:`，Mihomo 会把它判定为 **mTLS（双向 TLS 客户端证书）配置不完整**，直接**静默丢弃整条代理节点**。FlClash 界面不会弹出醒目报错，只会表现为节点消失或切换无效。
   - **唯一正解（零域名 Server SSL Pinning）**：保持 **`skip-cert-verify: false`**，在节点中填写 **`fingerprint: "<CERT_SHA256>"`**（即第 5.3 节提取的 64 位小写 SHA-256 hex）。Mihomo 的 `fingerprint.go` 会在 TLS 握手阶段比对服务端证书的 DER SHA-256 哈希，零域名同样具备与 CA 签名同等级的抗中间人（MITM）能力，不要为了省事改写 `skip-cert-verify: true`。
2. **错误写法二：混淆服务端与客户端的协议字段名**

| 配置语义 | 服务端 `sing-box` JSON 字段 | 客户端 `Mihomo / FlClash` YAML 字段 | 错写后果 |
| :--- | :--- | :--- | :--- |
| **TUIC 拥塞控制** | `congestion_control: "bbr"` | **`congestion-controller: bbr`**（连字符 + `-er`） | 写错静默回退默认算法，延迟抖动加剧 |
| **VLESS SNI** | `tls.server_name` | **`servername: aws.amazon.com`**（不可写 `sni:`） | REALITY 握手 SNI 缺失，连接直接被拒 |
| **Hysteria2 / TUIC SNI** | `tls.certificate_path` + SAN | **`sni: aws.amazon.com`**（不可写 `servername:`） | SAN 校验不匹配导致证书握手失败 |

### 6.2 零泄露 DNS 架构蓝图

为了让国内站点就近走国内 CDN、海外站点全部走远端加密 DoH（不向国内 ISP 泄露海外查询），同时避开第 5.1 节提到的 `fallback` 直连超时问题，生产配置采用四段式 DNS 结构：

- **`respect-rules: true` + `enhanced-mode: fake-ip`**：让 DNS 分流严格遵循 `rules` 路由表，海外域名在本机毫秒级返回 `198.18.0.1/16` Fake-IP，省去本地等待跨境 DNS 解析的 200+ ms 往返耗时。
- **`nameserver` 强制携带 `#PROXY`**：写为 `https://1.1.1.1/dns-query#PROXY` 与 `https://dns.google/dns-query#PROXY`，强制所有海外域名解析走代理隧道直达 Cloudflare / Google DoH（服务端到 `1.1.1.1` 仅 `0.9 ms`）。
- **`nameserver-policy` 精准分流国内**：`"geosite:cn,private"` 指向阿里 `223.5.5.5` 与腾讯 `119.29.29.29`，保证国内站点调度到离本地宽带最近的边缘节点。
- **`proxy-server-nameserver` / `default-nameserver`**：用于引导解析上游域名。尽管本方案节点直接填 `<SERVER_IP>`，保留这两段可以避免 DoH 域名引导死锁。

### 6.3 PC 端生产配置完整模板（`flclash_lightsail_prod.yaml`）

将以下模板保存为本地 `d:\ssh\flclash_lightsail_prod.yaml`，并填入对应的 `owner` 凭证及 `<SERVER_IP>`、`<REALITY_PUBLIC_KEY>`、`<REALITY_SHORT_ID>` 与 `<CERT_SHA256>`。规则里把 Steam、Windows Update、Apple Updates 和 Epic Games 等国内已有高速 CDN 的大流量下载域名划为 `DIRECT`，下载时能吃满本地宽带，也不会让一次 80 GB 游戏更新瞬间扣掉 160 GB Lightsail 合并流量：

```yaml
# FlClash / Mihomo 生产版配置（AWS Lightsail 三核方案：Hysteria 2 + TUIC v5 + VLESS-REALITY）
# 安全提醒：包含个人专属节点凭证，请仅保留在本机，切勿上传至 Git/网盘或公开分享。
# 证书安全：Hysteria 2 / TUIC v5 采用 SHA-256 fingerprint 证书固定（skip-cert-verify: false），VLESS-REALITY 采用 X25519 公钥校验。

mixed-port: 7890
allow-lan: false
mode: rule
log-level: info
ipv6: false

tun:
  # FlClash 由界面开关控制 TUN 启停，此处仅声明排除地址；若纯 Mihomo CLI 运行需补充 enable/stack/auto-route/auto-detect-interface
  route-exclude-address:
    - <SERVER_IP>/32

dns:
  enable: true
  ipv6: false
  respect-rules: true
  enhanced-mode: fake-ip
  fake-ip-range: 198.18.0.1/16
  fake-ip-filter:
    - "*.lan"
    - "*.local"
    - "localhost.ptlogin2.qq.com"
  proxy-server-nameserver:
    - 223.5.5.5
    - 119.29.29.29
  default-nameserver:
    - 223.5.5.5
    - 119.29.29.29
  nameserver:
    - https://1.1.1.1/dns-query#PROXY
    - https://dns.google/dns-query#PROXY
  nameserver-policy:
    "geosite:cn,private":
      - 223.5.5.5
      - 119.29.29.29

proxies:
  - name: "Hysteria2-主力高速"
    type: hysteria2
    server: <SERVER_IP>
    port: 443
    password: "<HY2_PASSWORD_OWNER>"
    up: "30 Mbps"
    down: "250 Mbps"
    sni: aws.amazon.com
    alpn:
      - h3
    skip-cert-verify: false
    fingerprint: "<CERT_SHA256>"

  - name: "TUICv5-低抖动网页"
    type: tuic
    server: <SERVER_IP>
    port: 8444
    uuid: "<TUIC_UUID_OWNER>"
    password: "<TUIC_PASSWORD_OWNER>"
    sni: aws.amazon.com
    alpn:
      - h3
    congestion-controller: bbr
    udp-relay-mode: native
    reduce-rtt: true
    skip-cert-verify: false
    fingerprint: "<CERT_SHA256>"

  - name: "VLESS-REALITY-TCP兜底"
    type: vless
    server: <SERVER_IP>
    port: 443
    uuid: "<VLESS_UUID_OWNER>"
    network: tcp
    tls: true
    udp: true
    flow: xtls-rprx-vision
    packet-encoding: xudp
    servername: aws.amazon.com
    client-fingerprint: chrome
    reality-opts:
      public-key: "<REALITY_PUBLIC_KEY>"
      short-id: "<REALITY_SHORT_ID>"

proxy-groups:
  - name: "PROXY"
    type: select
    proxies:
      - "Hysteria2-主力高速"
      - "自动故障转移"
      - "TUICv5-低抖动网页"
      - "VLESS-REALITY-TCP兜底"
      - DIRECT

  - name: "AI服务"
    type: select
    proxies:
      - "PROXY"
      - "Hysteria2-主力高速"
      - "TUICv5-低抖动网页"
      - "VLESS-REALITY-TCP兜底"

  - name: "自动故障转移"
    type: fallback
    url: "https://www.gstatic.com/generate_204"
    interval: 120
    timeout: 3000
    proxies:
      - "Hysteria2-主力高速"
      - "TUICv5-低抖动网页"
      - "VLESS-REALITY-TCP兜底"

rules:
  # 1. 关键防环路：AWS 服务器 IP 必须走直连
  - IP-CIDR,<SERVER_IP>/32,DIRECT,no-resolve

  # 2. 局域网与本机直连
  - GEOSITE,private,DIRECT
  - IP-CIDR,127.0.0.0/8,DIRECT,no-resolve
  - IP-CIDR,10.0.0.0/8,DIRECT,no-resolve
  - IP-CIDR,172.16.0.0/12,DIRECT,no-resolve
  - IP-CIDR,192.168.0.0/16,DIRECT,no-resolve

  # 3. 大流量国内高速 CDN 直连（游戏/系统/应用下载，跑满本地宽带且省 Lightsail 流量）
  - DOMAIN-SUFFIX,steamcontent.com,DIRECT
  - DOMAIN-SUFFIX,steamserver.net,DIRECT
  - DOMAIN-SUFFIX,dl.steam.clngaa.com,DIRECT
  - DOMAIN-SUFFIX,windowsupdate.com,DIRECT
  - DOMAIN-SUFFIX,delivery.mp.microsoft.com,DIRECT
  - DOMAIN-SUFFIX,download.microsoft.com,DIRECT
  - DOMAIN-SUFFIX,download.windowsupdate.com,DIRECT
  - DOMAIN-SUFFIX,updates.cdn-apple.com,DIRECT
  - DOMAIN-SUFFIX,swcdn.apple.com,DIRECT
  - DOMAIN-SUFFIX,appldnld.apple.com,DIRECT
  - DOMAIN-SUFFIX,iosapps.itunes.apple.com,DIRECT
  - DOMAIN-SUFFIX,osxapps.itunes.apple.com,DIRECT
  - DOMAIN-SUFFIX,epicgames-download1.akamaized.net,DIRECT

  # 4. AI 与开发核心站点（确保独享美区出口）
  - DOMAIN-SUFFIX,antigravity.google,AI服务
  - DOMAIN-SUFFIX,gemini.google.com,AI服务
  - DOMAIN-SUFFIX,generativelanguage.googleapis.com,AI服务
  - GEOSITE,openai,AI服务
  - GEOSITE,anthropic,AI服务
  - GEOSITE,github,PROXY
  - GEOSITE,google,PROXY

  # 5. 国内域名与 IP 精确直连，其余走主力代理
  - GEOSITE,cn,DIRECT
  - GEOIP,CN,DIRECT
  - MATCH,PROXY
```

生成完本地生产 YAML 后，立刻收紧 Windows NTFS 权限，防止同机其他低权账户读取：

```powershell
icacls "d:\ssh\flclash_lightsail_prod.yaml" /inheritance:r /grant:r "$env:USERNAME:(R,W)"
```

### 6.4 手机蜂窝端专属配置完整模板（`flclash_lightsail_mobile.yaml`）

把 PC 配置直接拷到手机跑 4G/5G 蜂窝网络，通常会遇上 UDP 分片丢包卡顿、高频健康检查唤醒基带费电，以及 Wi-Fi 和蜂窝切换时 UDP 端口暂时阻断失联。

手机专属模板做了五项针对性调整：
1. **凭证隔离**：全部使用独立的 `mobile` 用户 UUID 和密码，与 PC 端 `owner` 互不影响。
2. **蜂窝 MTU 保护**：4G/5G 核心网的 GTP-U 隧道封装会占掉额外包头，蜂窝有效路径 MTU 常低至 `1280–1400`。显式设置 Hysteria 2 的 **`udp-mtu: 1200`** 与 TUIC v5 的 **`max-udp-relay-packet-size: 1200`**，避免 QUIC 大包在基站侧被静默分片丢弃。
3. **省电与射频控制**：将 `up` 调至 `"20 Mbps"`、`down` 调至 `"150 Mbps"`，日志级别降至 `warning`，并把 `自动故障转移` 的探测间隔从 `120s` 拉长到 **`interval: 300`**（5 分钟），减少后台射频唤醒耗电。
4. **默认优先走 `自动故障转移`**：`PROXY` 组首选项设为自动故障转移，进入屏蔽 UDP 的商场或写字楼 Wi-Fi、地铁弱网时，自动切到 `VLESS-REALITY-蜂窝TCP兜底`。
5. **移动端生态兼容**：`client-fingerprint: ios` 贴合移动端 TLS 指纹，`fake-ip-filter` 追加 `+.stun.*.*` 与 `+.stun.*.*.*` 以保持微信语音和游戏联机的 STUN 通信正常。

```yaml
# FlClash 手机端专属配置（Wi-Fi + 4G/5G 蜂窝网络优化版，独立 mobile 凭证）
# 安全提醒：包含手机专属凭证，仅通过数据线/局域网私密传输到手机，切勿上传公网。

mixed-port: 7890
allow-lan: false
mode: rule
log-level: warning
ipv6: false

tun:
  # FlClash 由界面开关控制 TUN 启停，此处仅声明排除地址；若纯 Mihomo CLI 运行需补充 enable/stack/auto-route/auto-detect-interface
  route-exclude-address:
    - <SERVER_IP>/32

dns:
  enable: true
  ipv6: false
  respect-rules: true
  enhanced-mode: fake-ip
  fake-ip-range: 198.18.0.1/16
  fake-ip-filter:
    - "*.lan"
    - "*.local"
    - "+.stun.*.*"
    - "+.stun.*.*.*"
    - "localhost.ptlogin2.qq.com"
  proxy-server-nameserver:
    - 223.5.5.5
    - 119.29.29.29
  default-nameserver:
    - 223.5.5.5
    - 119.29.29.29
  nameserver:
    - https://1.1.1.1/dns-query#PROXY
    - https://dns.google/dns-query#PROXY
  nameserver-policy:
    "geosite:cn,private":
      - 223.5.5.5
      - 119.29.29.29

proxies:
  - name: "Hysteria2-高速主力"
    type: hysteria2
    server: <SERVER_IP>
    port: 443
    password: "<HY2_PASSWORD_MOBILE>"
    up: "20 Mbps"
    down: "150 Mbps"
    udp-mtu: 1200
    sni: aws.amazon.com
    alpn:
      - h3
    skip-cert-verify: false
    fingerprint: "<CERT_SHA256>"

  - name: "TUICv5-低抖动省电"
    type: tuic
    server: <SERVER_IP>
    port: 8444
    uuid: "<TUIC_UUID_MOBILE>"
    password: "<TUIC_PASSWORD_MOBILE>"
    sni: aws.amazon.com
    alpn:
      - h3
    congestion-controller: bbr
    udp-relay-mode: native
    reduce-rtt: true
    max-udp-relay-packet-size: 1200
    skip-cert-verify: false
    fingerprint: "<CERT_SHA256>"

  - name: "VLESS-REALITY-蜂窝TCP兜底"
    type: vless
    server: <SERVER_IP>
    port: 443
    uuid: "<VLESS_UUID_MOBILE>"
    network: tcp
    tls: true
    udp: true
    flow: xtls-rprx-vision
    packet-encoding: xudp
    servername: aws.amazon.com
    client-fingerprint: ios
    reality-opts:
      public-key: "<REALITY_PUBLIC_KEY>"
      short-id: "<REALITY_SHORT_ID>"

proxy-groups:
  - name: "PROXY"
    type: select
    proxies:
      - "自动故障转移"
      - "Hysteria2-高速主力"
      - "TUICv5-低抖动省电"
      - "VLESS-REALITY-蜂窝TCP兜底"
      - DIRECT

  - name: "AI服务"
    type: select
    proxies:
      - "PROXY"
      - "Hysteria2-高速主力"
      - "TUICv5-低抖动省电"
      - "VLESS-REALITY-蜂窝TCP兜底"

  - name: "自动故障转移"
    type: fallback
    url: "https://www.gstatic.com/generate_204"
    interval: 300
    timeout: 3000
    proxies:
      - "Hysteria2-高速主力"
      - "TUICv5-低抖动省电"
      - "VLESS-REALITY-蜂窝TCP兜底"

rules:
  # 1. 关键防环路：服务器本身直连
  - IP-CIDR,<SERVER_IP>/32,DIRECT,no-resolve

  # 2. 局域网与私网直连
  - GEOSITE,private,DIRECT
  - IP-CIDR,127.0.0.0/8,DIRECT,no-resolve
  - IP-CIDR,10.0.0.0/8,DIRECT,no-resolve
  - IP-CIDR,172.16.0.0/12,DIRECT,no-resolve
  - IP-CIDR,192.168.0.0/16,DIRECT,no-resolve

  # 3. 手机系统更新与国内高速下载直连
  - DOMAIN-SUFFIX,updates.cdn-apple.com,DIRECT
  - DOMAIN-SUFFIX,swcdn.apple.com,DIRECT
  - DOMAIN-SUFFIX,appldnld.apple.com,DIRECT
  - DOMAIN-SUFFIX,iosapps.itunes.apple.com,DIRECT

  # 4. AI 与海外核心服务
  - DOMAIN-SUFFIX,antigravity.google,AI服务
  - DOMAIN-SUFFIX,gemini.google.com,AI服务
  - DOMAIN-SUFFIX,generativelanguage.googleapis.com,AI服务
  - GEOSITE,openai,AI服务
  - GEOSITE,anthropic,AI服务
  - GEOSITE,github,PROXY
  - GEOSITE,google,PROXY

  # 5. 国内直连，其余走代理
  - GEOSITE,cn,DIRECT
  - GEOIP,CN,DIRECT
  - MATCH,PROXY
```

### 6.5 控制面与数据面防火墙分离（Management-Plane vs Data-Plane）

同时满足“SSH 不暴露公网”和“手机 4G/5G 漫游全国随时连代理”两个要求，需要把控制面与数据面拆开。最终 AWS Lightsail 控制台防火墙的规则表如下（IPv6 防火墙保持关闭）：

| 平面分类 | 协议 / 端口 | Lightsail 控制台源 IP 策略 | Ubuntu UFW 规则 | 安全防护机理 |
| :--- | :---: | :--- | :--- | :--- |
| **控制面（Management）** | `TCP 22` | **严格白名单：仅 `<HOME_IP>/32`**（另勾 Browser SSH IPv4 应急） | `LIMIT IN Anywhere (0.0.0.0/0)` | 仅允许已知运维 IP 触达 + Ed25519 强密钥 + Fail2ban |
| **数据面（Data）** | `TCP 443` | `Any IPv4`（支持蜂窝漫游） | `ALLOW IN Anywhere (0.0.0.0/0)` | REALITY 抗主动探测（扫描器回落 `aws.amazon.com`） |
| **数据面（Data）** | `UDP 443` | `Any IPv4`（支持蜂窝漫游） | `ALLOW IN Anywhere (0.0.0.0/0)` | 24 位强密码 + 错误口令伪装回落 `aws.amazon.com` |
| **数据面（Data）** | `UDP 8444` | `Any IPv4`（支持蜂窝漫游） | `ALLOW IN Anywhere (0.0.0.0/0)` | 独立 UUID + 24 位强密码双校验 |

### 6.6 明文 YAML 威胁模型与务实隔离措施

无论是 FlClash / Mihomo、Shadowrocket 还是 sing-box 官方客户端，都需要把静态节点凭证保存在本地明文 YAML/JSON 或本地配置库中。这是代理客户端生态的现实约束，无法改用动态 MFA 令牌。

针对“电脑或手机上的配置文件不慎泄露”这一风险，真正有效的是靠四层隔离控制影响范围：

1. **凭证域零交叉**：YAML 里没有任何 SSH 私钥、AWS Access Key，也没有 Root 密码或系统 sudo 口令。哪怕整份 YAML 泄露，拿到文件的人也登不进服务器，读不到服务器文件，更碰不到 AWS 控制台。
2. **服务端内网与元数据封堵**：`sing-box` 的 `ip_is_private: true -> reject` 规则阻止代理流量扫描内网或访问 AWS Instance Metadata（`169.254.169.254`）。
3. **日/月双限额流量熔断**：就算最坏情况下凭证遭盗刷流量，服务器也会在 5 分钟周期内发现当日累计达到 **150 GB** 并自动停服止损，不会击穿月度 3 TB 额度产生超额账单。
4. **多用户独立吊销**：手机遗失或怀疑泄露时，删掉服务器 `/etc/sing-box/config.json` 三个 inbound 中的 `mobile` 用户条目，执行 `sudo sing-box check -C /etc/sing-box && sudo systemctl restart sing-box`，手机凭证立即失效。PC 端 `owner` 无需改任何配置，现有连接会自动重连恢复。

**日常操作卫生清单**：
- 在手机系统层为 FlClash 开启**应用锁（面容 ID / 指纹）**，防止借用手机时被查看或导出配置。
- 手机导入 `flclash_lightsail_mobile.yaml` 成功后，**立即彻底删除手机下载目录、微信文件传输助手或局域网中转目录中的原 `.yaml` 文件**，并顺手清空文件回收站。
- PC 端完成多协议评测后，立刻删除 `flclash_bench.yaml` 等过渡测试文件，本地只留受 NTFS ACL 保护的生产配置。

## 第 7 章 自动化流量熔断保护（`vnstat` 与日/月双限额）

AWS 没有“流量用完自动断网”的开关，而 Lightsail 采用 **IN + OUT 合并计入 3 TB / UTC 自然月**的规则，超额按约 **0.09 美元/GB** 计费。本章在服务器本机部署一套仅依赖 Python 标准库、内存占用约 4 MB 的双限额自动熔断守护程序，并与监控面板联动。

### 7.1 熔断策略设计

- **数据来源**：选用内核网卡计数器守护进程 **`vnstat`**（实测常驻内存约 **3.9 MB**，底层 SQLite 持久化，重启服务器不丢当月统计），绑定 AWS ENA 主网卡 **`ens5`**，统计口径与 AWS 计费一致（**UTC 日历 + RX 与 TX 之和，按十进制 `1000^3` 换算 GB**）。
- **两道独立保险丝**（配置文件 `/etc/default/traffic-guard`）：
  1. **日熔断（默认 `TG_DAILY_LIMIT_GB=150`）**：单 UTC 日内 `RX + TX >= 150 GB`（约合代理单向下载 75 GB/天）立刻停止 `sing-box`，防止客户端失控循环下载或凭证泄露在几小时内烧光整月额度。次日 UTC `00:00` 过后自动清理日锁并拉起 `sing-box`（前提是月额度仍健康）。
  2. **月熔断（默认 `TG_LIMIT_GB=2500`）**：单 UTC 月内 `RX + TX >= 2500 GB`（在 3 TB 套餐上限前留足 **500 GB 安全缓冲**）立刻停止 `sing-box` 并锁死至月底，下月 UTC 1 号自动解除锁定并恢复服务。
- **不碰控制面原则**：熔断器**只操作 `sing-box`，绝不碰 `sshd` 和 `UFW`**，触发熔断后你依然可以正常 `ssh lightsail` 登录排查。

### 7.2 安装 `vnstat` 并部署熔断守护系统

#### 步骤 1：安装并初始化 `vnstat`

```bash
sudo apt-get update
sudo apt-get install -y vnstat

# 确认主网卡名（Lightsail EC2 t3.small 默认为 ens5）
ip -br link show

# 将 ens5 注册到 vnstat 数据库并开启守护进程
sudo vnstat --add -i ens5 || true
sudo systemctl enable --now vnstat
vnstat -i ens5 --json m | head -c 200; echo
```

#### 步骤 2：写入阈值环境文件 `/etc/default/traffic-guard`

```bash
sudo tee /etc/default/traffic-guard >/dev/null <<'EOF'
# AWS Lightsail Daily + Monthly Traffic Circuit Breaker (RX + TX pooled, UTC)
TG_IFACE=ens5
TG_DAILY_LIMIT_GB=150
TG_LIMIT_GB=2500
TG_SERVICE=sing-box
EOF
```

#### 步骤 3：写入熔断执行脚本 `/usr/local/sbin/traffic-guard.py`

脚本每次运行都会通过临时文件原子替换 `/var/lib/traffic-guard/status.json`（权限 `0644`），避免监控脚本 `server_mon.py` 读取到写了一半的 JSON：

```bash
sudo tee /usr/local/sbin/traffic-guard.py >/dev/null <<'EOF'
#!/usr/bin/env python3
"""
AWS Lightsail Daily + Monthly Traffic Circuit Breaker (vnstat RX+TX -> sing-box auto-stop).
- AWS Lightsail pools IN (RX) + OUT (TX) per UTC calendar month (3 TB allowance).
- Daily guard (default 150 GB RX+TX / UTC day): stops sudden abuse/leak within minutes;
  auto-recovers next UTC day if monthly quota is still healthy.
- Monthly guard (default 2500 GB RX+TX / UTC month): protects against $0.09/GB overage;
  auto-recovers next UTC month.
- Never touches sshd.
"""
import json
import os
import subprocess
import sys
from datetime import datetime, timezone
from pathlib import Path

IFACE = os.environ.get("TG_IFACE", "ens5")
DAILY_LIMIT_GB = float(os.environ.get("TG_DAILY_LIMIT_GB", "150"))
LIMIT_GB = float(os.environ.get("TG_LIMIT_GB", "2500"))
SERVICE = os.environ.get("TG_SERVICE", "sing-box")
STATE_DIR = Path("/var/lib/traffic-guard")
TRIP_MONTH_FILE = STATE_DIR / "tripped_month"
TRIP_DAY_FILE = STATE_DIR / "tripped_day"
STATUS_FILE = STATE_DIR / "status.json"


def run_vnstat_json(iface: str, mode: str) -> dict:
    p = subprocess.run(
        ["vnstat", "-i", iface, "--json", mode],
        stdout=subprocess.PIPE, stderr=subprocess.PIPE, text=True, timeout=10
    )
    if p.returncode != 0:
        raise RuntimeError(f"vnstat -{mode} failed: {p.stderr.strip()}")
    return json.loads(p.stdout)


def get_monthly_bytes(iface: str, year: int, month: int) -> tuple[int, int]:
    data = run_vnstat_json(iface, "m")
    for itf in data.get("interfaces", []):
        if itf.get("name") != iface:
            continue
        for m in itf.get("traffic", {}).get("month", []):
            d = m.get("date", {})
            if d.get("year") == year and d.get("month") == month:
                return int(m.get("rx", 0)), int(m.get("tx", 0))
    return 0, 0


def get_daily_bytes(iface: str, year: int, month: int, day: int) -> tuple[int, int]:
    data = run_vnstat_json(iface, "d")
    for itf in data.get("interfaces", []):
        if itf.get("name") != iface:
            continue
        for entry in itf.get("traffic", {}).get("day", []):
            d = entry.get("date", {})
            if d.get("year") == year and d.get("month") == month and d.get("day") == day:
                return int(entry.get("rx", 0)), int(entry.get("tx", 0))
    return 0, 0


def svc_active(svc: str) -> bool:
    return subprocess.run(["systemctl", "is-active", "--quiet", svc]).returncode == 0


def main() -> int:
    now = datetime.now(timezone.utc)
    ym = f"{now.year:04d}-{now.month:02d}"
    ymd = f"{now.year:04d}-{now.month:02d}-{now.day:02d}"
    STATE_DIR.mkdir(parents=True, exist_ok=True)

    m_rx, m_tx = get_monthly_bytes(IFACE, now.year, now.month)
    d_rx, d_tx = get_daily_bytes(IFACE, now.year, now.month, now.day)

    m_total_gb = (m_rx + m_tx) / (1000 ** 3)
    d_total_gb = (d_rx + d_tx) / (1000 ** 3)

    tripped_month = TRIP_MONTH_FILE.read_text(encoding="utf-8").strip() if TRIP_MONTH_FILE.exists() else ""
    tripped_day = TRIP_DAY_FILE.read_text(encoding="utf-8").strip() if TRIP_DAY_FILE.exists() else ""

    # Expire stale lock files from prior periods
    had_expired_lock = False
    if tripped_month and tripped_month != ym:
        TRIP_MONTH_FILE.unlink(missing_ok=True)
        tripped_month = ""
        had_expired_lock = True
    if tripped_day and tripped_day != ymd:
        TRIP_DAY_FILE.unlink(missing_ok=True)
        tripped_day = ""
        had_expired_lock = True

    action = "ok"
    tripped_reason = ""

    if m_total_gb >= LIMIT_GB:
        TRIP_MONTH_FILE.write_text(ym + "\n", encoding="utf-8")
        tripped_reason = "monthly"
        if svc_active(SERVICE):
            subprocess.run(["systemctl", "stop", SERVICE], check=False)
            action = "tripped_monthly_stopped"
            print(f"[TRIPPED:MONTHLY] {ym} {m_total_gb:.2f}GB >= {LIMIT_GB:.0f}GB -> stopped {SERVICE}")
        else:
            action = "tripped_monthly_held"
    elif d_total_gb >= DAILY_LIMIT_GB:
        TRIP_DAY_FILE.write_text(ymd + "\n", encoding="utf-8")
        tripped_reason = "daily"
        if svc_active(SERVICE):
            subprocess.run(["systemctl", "stop", SERVICE], check=False)
            action = "tripped_daily_stopped"
            print(f"[TRIPPED:DAILY] {ymd} {d_total_gb:.2f}GB >= {DAILY_LIMIT_GB:.0f}GB -> stopped {SERVICE}")
        else:
            action = "tripped_daily_held"
    else:
        if tripped_month == ym:
            tripped_reason = "monthly"
            if svc_active(SERVICE):
                subprocess.run(["systemctl", "stop", SERVICE], check=False)
            action = "tripped_monthly_held"
        elif tripped_day == ymd:
            tripped_reason = "daily"
            if svc_active(SERVICE):
                subprocess.run(["systemctl", "stop", SERVICE], check=False)
            action = "tripped_daily_held"
        elif had_expired_lock:
            if not svc_active(SERVICE):
                subprocess.run(["systemctl", "start", SERVICE], check=False)
                action = "period_reset_restored"
                print(f"[RESTORED] New UTC period ({ymd}) -> started {SERVICE}")
            else:
                action = "period_reset_cleared"

    status = {
        "updated_utc": now.isoformat(timespec="seconds"),
        "month_utc": ym,
        "day_utc": ymd,
        "iface": IFACE,
        "rx_gb": round(m_rx / (1000 ** 3), 3),
        "tx_gb": round(m_tx / (1000 ** 3), 3),
        "total_gb": round(m_total_gb, 3),
        "limit_gb": LIMIT_GB,
        "day_total_gb": round(d_total_gb, 3),
        "day_limit_gb": DAILY_LIMIT_GB,
        "tripped": bool(tripped_reason),
        "tripped_reason": tripped_reason,
        "action": action,
    }
    tmp_file = STATUS_FILE.with_suffix(".json.tmp")
    tmp_file.write_text(json.dumps(status, indent=2) + "\n", encoding="utf-8")
    os.chmod(tmp_file, 0o644)
    os.replace(tmp_file, STATUS_FILE)
    print(
        f"[OK] day({ymd})={d_total_gb:.3f}/{DAILY_LIMIT_GB:.0f}GB "
        f"month({ym})={m_total_gb:.3f}/{LIMIT_GB:.0f}GB tripped={status['tripped']} action={action}"
    )
    return 0


if __name__ == "__main__":
    sys.exit(main())
EOF

sudo chmod 0755 /usr/local/sbin/traffic-guard.py
```

#### 步骤 4：编排 `systemd` 服务与 5 分钟周期定时器

```bash
sudo tee /etc/systemd/system/traffic-guard.service >/dev/null <<'EOF'
[Unit]
Description=AWS Lightsail daily and monthly traffic circuit breaker for sing-box
After=network-online.target vnstat.service sing-box.service

[Service]
Type=oneshot
EnvironmentFile=/etc/default/traffic-guard
ExecStart=/usr/bin/python3 /usr/local/sbin/traffic-guard.py
EOF

sudo tee /etc/systemd/system/traffic-guard.timer >/dev/null <<'EOF'
[Unit]
Description=Run Lightsail daily and monthly traffic circuit breaker every 5 minutes

[Timer]
OnBootSec=1min
OnUnitActiveSec=5min
AccuracySec=30s
Persistent=true

[Install]
WantedBy=timers.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now traffic-guard.timer
sudo systemctl start traffic-guard.service
cat /var/lib/traffic-guard/status.json
```

### 7.3 运维操作：日常查看与手动解除熔断

```bash
# 查看当前配额与定时器下次触发时间
cat /var/lib/traffic-guard/status.json
systemctl list-timers traffic-guard.timer --no-pager

# 若某天因大文件合法下载触发日熔断，需临时放行：
# 1) 提高 /etc/default/traffic-guard 中的 TG_DAILY_LIMIT_GB（如改为 300）
# 2) 删除当日锁文件并重新拉起服务与状态检查
sudo rm -f /var/lib/traffic-guard/tripped_day
sudo systemctl start sing-box
sudo systemctl start traffic-guard.service
```

## 第 8 章 无头 Antigravity CLI（`agy`）与本机轻量运维工具集

这台节点同时承担两个角色：高速专属代理网关，以及直连 OpenAI / Anthropic / Google API（延迟 1–9 ms）的云端 AI 研发环境。本章记录无头 Antigravity CLI 的部署方式、Skills 上下文预算管理，以及 `d:\ssh` 目录下零依赖 Windows 运维套件的设计。

### 8.1 无头 Ubuntu 部署 Antigravity CLI（`agy`）

在无图形界面的 Ubuntu Server 上，直接安装官方无头 CLI：

```bash
# 1. 官方一键安装（落盘至 ~/.local/bin/agy）
curl -fsSL https://antigravity.google/cli/install.sh | bash

# 2. 确保 PATH 生效（如尚未加入 ~/.bashrc）
grep -q '\.local/bin' ~/.bashrc || echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
export PATH="$HOME/.local/bin:$PATH"
agy --version

# 3. 无头 OAuth 认证（终端打印授权 URL，在本机浏览器登录后把回调码粘回终端即可）
agy login --no-browser
```

`agy` 支持三种工作模式：
1. **终端交互 TUI**：直接执行 `agy`。
2. **脚本 / 自动化非交互模式**：`agy -p "你的指令" --output-format text|json|stream-json`。
3. **Remote Control 模式（跨洋推荐）**：在 `tmux` 会话中持久运行 `agy --remote-control`，然后在本机浏览器打开 `https://antigravity.google.com` 接管这台 Ubuntu 节点：

   ```bash
   sudo apt-get install -y tmux
   tmux new -s agy "agy --remote-control"
   ```

   浏览器通过 Web 界面与远端守护进程通信，本地输入框打字是 **0 ms 本地渲染**，避开了跨太平洋 SSH 终端逐字远端回显的卡顿，断开 SSH 后云端任务也会继续在 `tmux` 中运行。

### 8.2 Skills 精选迁移纪律（130 → 34 个）

从 Windows 开发机向云端 Ubuntu 迁移 Agent Skills 时，不要把整个 `skills` 目录原样 `scp` 上去。

- **为什么要主动做减法？** Antigravity 运行时对可用 Skills 元数据存在 **Skill Context Budget（上下文预算上限）**。若把本机 130 个技能（包含 49 个仅限本地重型工具链的 FPGA / Vivado / HLS / Vitis AI 技能、16 个本地 KiCad/EDA PCB 技能、16 个 Godot 引擎技能和本地 Chrome CDP 技能）全部拷上云端，它们在无头 Linux 上跑不起来，反而会挤占上下文预算，导致高频使用的云端技能被系统截断隐藏。
- **精选结果（共 34 个跨平台高价值 Skills，仅占 `22 MB`，部署至 `/home/ubuntu/.gemini/config/skills/`）**：
  - **通用开发与工程（7 个）**：`archify`, `find-skills`, `frontend-design`, `mcp-builder`, `reverse-engineer-anything`, `skill-creator`, `webapp-testing`
  - **文档处理与文本润色（9 个）**：`doc-coauthoring`, `docx`, `humanizer`, `internal-comms`, `lieflat-less-ai-tone`, `pdf`, `pptx`, `stop-slop`, `xlsx`
  - **网文创作工作流全家桶（13 个）**：`story`, `story-cover`, `story-deslop`, `story-import`, `story-long-analyze`, `story-long-scan`, `story-long-write`, `story-publish`, `story-review`, `story-setup`, `story-short-analyze`, `story-short-scan`, `story-short-write`
  - **轻量器件与供应链查询（5 个）**：`digikey`, `element14`, `jlcpcb`, `lcsc`, `mouser`
- **不要照搬本机配置文件**：Windows 的 `config.json` 与 `mcp_config.json` 里硬编码了 `C:\` / `d:\` 盘符路径、Windows `.exe` 可执行文件和本机专属 MCP 服务，不能直接拷到 Ubuntu，应让云端 `agy` 独立初始化生成。

### 8.3 本机零依赖 Windows 运维工具集（`d:\ssh`）

为了避免在 200+ ms RTT 链路上反复敲命令或依赖臃肿的商业运维软件，我们在本机 `d:\ssh` 维护了四款**纯 Python 标准库 + PowerShell** 的轻量工具（其中 `bypass_lightsail.ps1` 已在第 2 章完整贴出，其余三款为可选配套脚本，第 10 章门禁均提供不依赖它们的原生 `ssh`/`curl.exe` 验收命令）：

| 工具文件 | 核心架构设计亮点 | 日常高频命令 |
| :--- | :--- | :--- |
| **`server_mon.py` / `mon.cmd`** | 仅用**单条持久 SSH 连接**向远端注入内存采集脚本（服务端零安装，不刷 SSH 认证日志，也不触发 UFW 限速），以 TrueColor TUI 实时呈现 CPU/MEM/Swap/DISK/NET Sparkline、**日/月 UTC 流量配额与熔断状态**（直读 `/var/lib/traffic-guard/status.json`），以及 SSH/UFW/Fail2ban/`sing-box`/`agy` 运行态和 Top 6 进程。支持快捷键 `q` 退出 / `s` 切排序 / `p` 暂停 / `r` 重连 / `+-` 调频。 | `.\mon.cmd`<br>`.\mon.cmd --once` |
| **`xfer.py` / `xfer.cmd`** | 针对高 RTT 链路与 UFW 限速设计的分流传输器：**① 小文件与目录（`< 4 MB`）**走单连接内存流式 `tar + zstd`（无磁盘临时文件，消除 `scp -r` 逐文件 RTT 握手）；**② 大文件（`>= 4 MB`）**自动切为多路持久并发分片 SSH Worker（默认 **`-j 3`**，代码硬上限 **`<= 4`**，避开 `UFW limit` 30 秒 6 次新建连接的限流阈值），采样首 64 KB 自动跳过已压缩格式，支持分片级断点续传与端到端 SHA-256 原子校验。 | `.\xfer.cmd push .\dir ~/dir/`<br>`.\xfer.cmd push .\big.bin ~/big.bin`<br>`.\xfer.cmd pull ~/dir .\dl\` |
| **`bypass_lightsail.ps1` / `bypass_lightsail.cmd`** | 自动过滤虚拟/TUN 网卡并写入 Windows `/32` LPM 主机直连路由，切换任意代理订阅不断 SSH（源码见第 2 章）。 | `.\bypass_lightsail.cmd -Persistent`<br>`.\bypass_lightsail.cmd status` |
| **`bench_proxy.py` / `bench_proxy.cmd`** | 5 项指标代理压测套件：出口 IP 强制校验 + 4 大海外真实站点 16 次 TTFB P50/P95 + 10/30 MB 下载每 2 秒曲线抓运营商 UDP QoS 衰减 + 4 MB 上传 + 20 并发突发 + SSH 采样服务端 `sing-box` CPU/内存，自动落盘汇总对比表。 | `.\bench_proxy.cmd --label C1-Hy2 --dl-mb 30`<br>`.\bench_proxy.cmd --summary` |

### 8.4 跨太平洋打字延迟的物理成因与终端客户端选型

很多用户在直连美东 SSH 时会疑惑：“为什么我换了好几个终端软件，打字还是慢半拍？”

- **物理根因（Remote Echo）**：标准 SSH 交互终端默认关闭本地回显，采用**远端回显（Remote Echo）**。你每敲一个字母，数据包都要横跨太平洋到达俄亥俄 `sshd` 再传回屏幕，字符才会显示，天然带有 200–350 ms 的手眼延迟。这与终端渲染性能无关，单换普通 SSH 客户端绕不过光速。
- **按场景选型**：
  1. **纯命令行零延迟打字（含 `vim`/`tmux`）**：使用 **Mosh（Mobile Shell）**，通过 UDP 提供本地预测回显（Speculative Local Echo），且切换 Wi-Fi 不掉线。Windows 可用 **MobaXterm** 或 **Windows Terminal + WSL2 `mosh`**（需在服务端 `sudo apt install mosh` 并在两层防火墙放行极窄范围的白名单 UDP 端口，如 `60000:60005/udp`）。
  2. **零防火墙改动、本地写完一整行再发远端**：选用带 **Compose Bar（撰写栏）** 的客户端，如 **WindTerm**、**Xshell** 或 **Electerm**。
  3. **操控云端 `agy` 最优体验**：直接用本机浏览器连接 `tmux + agy --remote-control`（0 延迟输入 + 完整 Web 界面）。
  4. **轻量现代终端推荐**：**Windows Terminal**（对中文与 ANSI 进度条兼容性最稳，跑 `mon.cmd` 效果最好）、**WezTerm**（跨平台 GPU 渲染，支持 Kitty 图像协议）和 **Tabby**（自带 SFTP 与嵌入式串口调试）。

## 第 9 章 网络物理真相、IP 声誉边界与理性预期

调优到一定阶段，得先分清哪些是能改的工程瓶颈，哪些是绕不开的物理和商业限制，免得在无解的方向上浪费时间或白花钱。

### 9.1 跨太平洋光速数学与“80ms 美西 VPN”幻觉拆解

单模石英光纤的折射率 $n \approx 1.468$，光信号在海底光缆中的物理传播速度上限为：

$$v = \frac{c}{n} \approx \frac{299{,}792\text{ km/s}}{1.468} \approx 204.2\text{ km/ms}$$

据此可以直接算出中美跨洋往返时延（RTT）的物理下限：
- **中国东部 → 美国西海岸**：跨太平洋海缆实际路由长度约 `10,500–12,000 km`，光速双程往返下限约 `103–118 ms`，叠加路由转发与城域网，真实直连 RTT 至少 **`135–180 ms`**。
- **中国东部 → 美东俄亥俄（`us-east-2`）**：横跨太平洋再穿越北美大陆陆缆，单程实际光缆距离约 `15,000–17,000 km`，物理光速双程下限约 `147–167 ms`，叠加骨干网排队与晚高峰绕路，真实端到端 RTT 必然落在 **`195–350 ms`**（实测白天约 `196 ms`，晚高峰约 `230–350 ms`）。

那么，为什么市面上某些商业 VPN 或测速工具经常显示“美国节点只有 80 ms”？原因通常只有三种：
1. **广播 IP（Geofeed 漂移）**：服务器物理位置就在香港、东京或新加坡，服务商只是通过 BGP 把美国注册段 IP 广播到亚太机房。
2. **入口 TCP-Ping 错觉**：你测的只是本机到国内中转入口机（IPLC / IEPL / 国内前置）的 20–50 ms 延迟，不是到达美国目标站的端到端真实延迟。
3. **Anycast CDN 幻觉**：测试目标为 Cloudflare、Google 等全球任播（Anycast）服务时，请求实际被就近调度到亚太边缘节点响应，并未穿越大洋。

| AWS 区域 | 相对国内地理距离 | 典型直连 RTT 区间 | 优劣势与定位 |
| :--- | :---: | :---: | :--- |
| **东京 `ap-northeast-1` / 新加坡 `ap-southeast-1`** | 近 | `45–110 ms` | 延迟很低，但亚太部分套餐流量包更小（常为 1–2 TB），且部分美区限定 AI 功能仍需美区 IP |
| **美西俄勒冈 `us-west-2`** | 中远 | `145–210 ms` | 中美跨洋延迟折中，但晚高峰部分国内运营商出口拥塞明显 |
| **美东俄亥俄 `us-east-2`（本方案）** | 远 | `195–350 ms` | **美区核心互联枢纽**（AI API 几乎零跳数），原生美区服务全解锁且含 Lightsail 3 TB 流量包，配合 Hysteria 2 与 TUIC v5 后网页与吞吐体感流畅 |

### 9.2 `us-east-2` 服务器对外生态延迟实测（全部 0% 丢包）

下表是俄亥俄节点直连全球核心服务的实测延迟。节点位于北美骨干互联中心，绝大多数开发者与 AI API 延迟都在 **1–11 ms**：

| 生态分类 | 目标站点 / 服务 | ICMP Ping 平均 (ms) | TCP 建连耗时 (ms) |
| :--- | :--- | :---: | :---: |
| **AI 核心 API** | `api.anthropic.com` | **0.9** | **1.2** |
| **AI 核心 API** | `api.openai.com` | **1.3** | **3.1** |
| **AI / Google** | `generativelanguage.googleapis.com` / `antigravity.google` | **8.7 / 9.0** | **9.3 / 18.5** |
| **开发者基础设施** | `pypi.org` / `registry.npmjs.org` | **1.1 / 1.1** | **1.8 / 3.1** |
| **开发者基础设施** | `hub.docker.com` / `github.com` | **1.9 / 11.6** | **2.0 / 13.8** |
| **全球 DNS / 伪装站** | `1.1.1.1` / `aws.amazon.com` / `www.google.com` | **0.9 / 1.7 / 9.0** | **4.4 / 0.7 / 9.0** |
| **国内边缘节点** | `mirrors.aliyun.com` / `www.qq.com` / `www.bilibili.com` | `16.9 / 20.4 / 55.8` | `19.0 / 20.9 / 58.9` |
| **国内真实回源** | `www.baidu.com`（中美跨太平洋真实基线 RTT） | **196.0** | **195.8** |

### 9.3 IP 声誉、ASN 边界与流媒体解锁限制

评估自建节点是否“纯净”时，必须把 **ASN 宏观属性**和**单 IP 历史声誉**分开看。

1. **ASN 宏观属性（不可改变）**：AWS 全球计算实例归属 **`AS16509`（Amazon.com, Inc.）**。根据 Cloudflare Radar 的公开统计，整个 `AS16509` 的自动化 Bot 流量占比高达 **`94.3%`**，因为全球有大量爬虫、监控探针和 CI/CD 流水线跑在 AWS 上。这是公有云数据中心 ASN 的固有属性，任何个人配置都改不了。
   - **直接后果**：按数据中心 ASN 统一封禁的流媒体（典型代表：**Disney+** 全局封锁 AWS ASN）以及个别极保守的美国本土银行/支付风控，在 Lightsail 上天然无法解锁或更容易触发二次验证。
2. **单 IP 历史欺诈分（可改善、可低成本重抽）**：具体到分配给你的公网 IPv4，其风控评分取决于前任租户是否滥用过它。本项目实测拿到的 IP 初始综合欺诈分为 **`29/100`**，处于较干净的低风险区间，Google / OpenAI / Anthropic / GitHub / Antigravity 全通且几乎无额外验证码。
   - **自然沉淀**：长期由个人独享、保持低并发且不跑爬虫，单个 IP 在风控库里的风险分会随时间自然下降。
   - **零成本更换 IP**：如果新开实例分到前任留下的高脏分 IP（一上来就频繁弹 Google 验证码或被 AI 拒绝），可以直接在 Lightsail 控制台新建一个 **Static IP** 绑定替换，验证新 IP 干净后**立刻删除旧 Static IP**，避免产生 **0.005 美元/小时**的闲置费。
   - **流媒体/家宽刚需的理性边界**：如果确实需要解锁 Disney+ 或通过严苛的美区家宽风控，不必推翻这套架构。后续只需把少数几个流媒体域名通过 FlClash 规则分流到一个低成本的合规双 ISP/家宽落地节点即可，日常 95% 的开发、AI 与高速大流量继续跑在 Lightsail 上。

## 第 10 章 给其他 AI Agent 的端到端复刻执行清单

本章面向接手复刻部署的 **AI Agent（Antigravity / Claude Code / Codex 等）** 与自动化运维工程师。严格按 **Phase 0 → Phase 7** 推进。每个 Phase 末尾都设有强制 **Pass/Fail 门禁（Verification Gate）**，上一阶段未全部通过前，不得进入下一阶段。

### 10.1 Pre-flight 输入收集（开工前必须向人类确认）

执行任何写入或远程命令前，先向用户一次性集齐以下 6 项输入，不要自行猜测或编造：

| # | 变量名 | 说明 | 缺省建议 |
| :-: | :--- | :--- | :--- |
| 1 | `<SERVER_IP>` | 新建 AWS Lightsail 实例附加 Static IP 后的公网 IPv4 | 必填（建议 `us-east-2` / Ubuntu 24.04 LTS） |
| 2 | `<HOME_IP>` | 当前操作机家庭宽带直连公网 IPv4（需关闭代理或经直连查询） | 必填 |
| 3 | `<INIT_PEM_PATH>` | 从 Lightsail 控制台下载的初始默认 `.pem` 私钥路径 | 必填 |
| 4 | `<LOCAL_UL_DL>` | 本地宽带标称上行 / 下行速率（用于填 Hysteria 2 `up`/`down`） | 缺省 `30 Mbps` / `250 Mbps` |
| 5 | `<NEED_MOBILE>` | 是否同时生成手机蜂窝端隔离用户与 `flclash_lightsail_mobile.yaml` | 缺省 `是` |
| 6 | `<DAILY_MONTH_LIMIT>` | 日 / 月（RX+TX UTC）自动流量熔断阈值 | 缺省 `150 GB/日`、`2500 GB/月` |

### 10.2 AI Agent 全局安全约束（Hard Constraints）

1. **严禁明文泄密**：绝不把真实私钥、UUID、密码以及 REALITY 私钥、`<SERVER_IP>` 或 `<HOME_IP>` 写入任何 Markdown 文档、Git 仓库或公开日志摘要。生成的本地 YAML 必须立即通过 `icacls` 收紧 NTFS 权限。
2. **严禁远程自锁**：
   - 在新 `ed25519` 密钥经**独立新会话**验证登录成功前，**绝对禁止**删除远端 `authorized_keys` 中的默认 `.pem` 公钥。
   - 重启 `ssh.socket` / `ssh.service` 期间，必须确认配置通过 `sudo sshd -t`，且不要在同一步骤中断开唯一控制会话。
   - **绝对禁止**将 `<HOME_IP>` 写死进 Ubuntu `UFW`。源 IP 白名单只配在 Lightsail 控制台防火墙，UFW 保持 `limit proto tcp from any to 0.0.0.0/0 port 22` 以保留 Browser SSH 应急通道。
3. **严禁复踩四个已证配置陷阱**：
   - Ubuntu 24.04 必须同时配置 `00-hardening.conf` 与 `ssh.socket.d/10-ipv4-only.conf`。
   - Fail2ban 必须安装 `python3-systemd` 且使用 `backend = systemd`。
   - `/etc/sing-box/` 目录内**只能存在唯一的 `.json` 文件（`config.json`）**。
   - 客户端零域名证书固定必须用 `fingerprint: "<CERT_SHA256>"` + `skip-cert-verify: false`，**严禁**只写 `certificate:` 无 `private-key:`，**严禁**写 `skip-cert-verify: true`。

### 10.3 分阶段执行剧本与验证门禁（Phase 0 → Phase 7）

#### Phase 0：账单防呆提醒与本机 LPM 防环路路由
- **动作**：
  1. 提醒用户在 AWS 控制台完成以下设置：核查 Credits 到期日，配置 `Zero spend budget`（超过 `0.01 美元` 触发）与 `Monthly cost budget`（`15 美元`），开启 Root 双 MFA，并将 Lightsail 防火墙设为暂时仅开放 `22/tcp` 给 `<HOME_IP>/32`（勾选 Browser SSH IPv4，关闭 IPv6）。
  2. 在本机工作目录写入 `bypass_lightsail.ps1` / `bypass_lightsail.cmd`（替换默认 IP 为 `<SERVER_IP>`），提示用户以管理员身份运行添加 `/32` 物理直连路由。
- **Verification Gate 0**：
  - `.\bypass_lightsail.cmd status` 输出 `[已排除 TUN，走物理直连]`。
  - `Test-NetConnection -ComputerName <SERVER_IP> -Port 22` 返回 `TcpTestSucceeded : True`。

#### Phase 1：SSH 密钥轮换与 Ubuntu 24.04 分层加固
- **动作**：
  1. 生成本机 `ed25519` 密钥（`-a 100`），`icacls` 锁死私钥权限，以 `tr -d '\r'` 追加公钥至远端 `~/.ssh/authorized_keys`，写入 `~/.ssh/config` 完整调优模板（别名 `lightsail`）。
  2. 验证 `ssh lightsail` 成功登录后，备份 `/etc/ssh`，用带 `test -s` 保护的命令清除 `authorized_keys` 中旧 `ssh-rsa` 行。
  3. 写入 `/etc/ssh/sshd_config.d/00-hardening.conf` 与 `/etc/systemd/system/ssh.socket.d/10-ipv4-only.conf`，执行 `sudo sshd -t && sudo systemctl daemon-reload && sudo systemctl restart ssh.socket ssh.service`。
  4. 初始化 UFW（`default deny incoming` + `ufw limit proto tcp from any to 0.0.0.0/0 port 22`），安装 `fail2ban python3-systemd`，写入 `/etc/fail2ban/jail.d/sshd.local` 并启用。
- **Verification Gate 1（必须全绿）**：
  - `ssh lightsail "whoami"` 返回 `ubuntu`。
  - 旧 `.pem` 登录、`PasswordAuthentication` 登录、`root` 登录全部返回 `Permission denied (publickey)`。
  - `ssh lightsail "sudo ss -tulpn | grep ':22'"` 仅含 `0.0.0.0:22`，**无 `[::]:22`**。
  - `ssh lightsail "sudo ufw status && sudo fail2ban-client status sshd"` 均为 `active` 且无报错。

#### Phase 2：Swap 防 OOM、服务减负与内核 TCP/UDP BBR 调优
- **动作**：
  1. 创建 2 GB `/swapfile` 并写入 `/etc/fstab`，下发 `/etc/sysctl.d/99-swap-tuning.conf`（`swappiness=10`、`vfs_cache_pressure=50`），然后 `disable --now` 并 `mask` `fwupd.service` 与 `fwupd-refresh.timer`。
  2. 写入 `/etc/modules-load.d/bbr.conf` 与 `/etc/sysctl.d/99-network-tuning.conf`（BBR + FQ + PMTUD + 16 MB `rmem_max`/`wmem_max`），执行 `sudo sysctl --system`。
- **Verification Gate 2**：
  - `swapon --show` 显示 `2G /swapfile`。
  - `sysctl net.core.default_qdisc net.ipv4.tcp_congestion_control net.core.rmem_max` 分别输出 `fq`, `bbr`, `16777216`。

#### Phase 3：`sing-box v1.14+` 沙箱化三核服务端部署
- **动作**：
  1. 下载安装官方 `sing-box` `v1.14.x` `amd64.deb`。
  2. 写入 `/etc/systemd/system/sing-box.service.d/10-hardening.conf`（清空后仅留 `CAP_NET_BIND_SERVICE` + `ProtectSystem=strict` + `ProtectHome=true` + `NoNewPrivileges=true` + `ReadOnlyPaths=/etc/sing-box`）。
  3. 验证 `aws.amazon.com` TLS 1.3/H2 延迟。生成带 `subjectAltName=DNS:aws.amazon.com,IP:<SERVER_IP>` 的 ECDSA P-256 证书，提取 `<CERT_SHA256>`，再生成全新的随机 UUID 与 24 位密码，以及 REALITY 密钥对和 `short_id`。
  4. 写入 `/etc/sing-box/config.json`（仅此一个 `.json` 文件，权限 `0640 root:sing-box`，含 `owner` + `mobile` 双用户及 `ip_is_private: true -> reject`）。
  5. UFW 放行 IPv4 的 `443/tcp`, `443/udp`, `8444/udp`，启动 `sing-box`。
- **Verification Gate 3**：
  - `sudo sing-box check -C /etc/sing-box` 返回码 `0` 且无错误。
  - `sudo ss -tulpn | grep sing-box` 精确显示 `0.0.0.0:443`（TCP+UDP）与 `0.0.0.0:8444`（UDP）。
  - `ps -o user,comm -C sing-box` 显示运行用户为 `sing-box`（非 `root`）。
  - `ls -1 /etc/sing-box/*.json | wc -l` 严格等于 `1`。

#### Phase 4：自动日/月流量熔断部署
- **动作**：
  1. 安装并初始化 `vnstat`（绑定 `ens5`）。
  2. 写入 `/etc/default/traffic-guard`、`/usr/local/sbin/traffic-guard.py`（原子替换 `status.json`），以及 `/etc/systemd/system/traffic-guard.service` 和 `traffic-guard.timer`，启用定时器并手动试跑一次。
- **Verification Gate 4**：
  - `systemctl is-active vnstat traffic-guard.timer` 均返回 `active`。
  - `cat /var/lib/traffic-guard/status.json` 输出合法 JSON，含 `day_limit_gb: 150`、`limit_gb: 2500`、`tripped: false`。

#### Phase 5：PC 端与手机端 FlClash 生产配置生成与防火墙终态切换
- **动作**：
  1. 分别生成 `flclash_lightsail_prod.yaml`（`owner` 凭证）与 `flclash_lightsail_mobile.yaml`（`mobile` 凭证 + `udp-mtu: 1200` + `max-udp-relay-packet-size: 1200` + `interval: 300`），并执行 `icacls` 锁定本地文件权限。
  2. 指导用户在 AWS Lightsail 控制台防火墙执行**控制面/数据面分离**：保持 `22/tcp` 仅对 `<HOME_IP>/32` 放行，开放 `443/tcp`, `443/udp`, `8444/udp` 给 `Any IPv4`（IPv6 全关）。
  3. 指导用户导入 FlClash 并删除手机端下载残留与过渡配置文件。
- **Verification Gate 5（端到端数据面验收）**：
  - 依次切换 `Hysteria2-主力高速`, `TUICv5-低抖动网页`, `VLESS-REALITY-TCP兜底`，验证 `curl.exe -4 -x http://127.0.0.1:7890 https://api.ipify.org` 全部精确返回 `<SERVER_IP>`。
  - 验证防 SSRF：经代理访问 `curl.exe -x http://127.0.0.1:7890 --max-time 5 http://169.254.169.254/latest/meta-data/` 必须被服务端 `reject` 拒绝连接。
  - 经代理测试目标站点 TTFB 与下载吞吐（如 `curl.exe -4 -x http://127.0.0.1:7890 -o NUL -w "ttfb=%{time_starttransfer}s speed=%{speed_download}B/s\n" https://speed.cloudflare.com/__down?bytes=10485760`），并通过浏览器在线体检确认 DNS 与 WebRTC 泄露均为 `0`（若本地已有可选脚本 `bench_proxy.py`，可直接跑满 3 核 `16/16` 与 `20/20` 并发对比）。

#### Phase 6（可选）：无头 `agy` CLI 与本机监控/传输套件就位
- **动作**：
  1. 云端安装 `agy`（`agy login --no-browser`），按第 8.2 节的 34 项跨平台白名单按需同步精选 skills（不要拷贝 Windows 的 `config.json`/`mcp_config.json`），安装 `tmux`。
  2. 运行状态巡检：优先使用原生命令 `ssh lightsail "cat /var/lib/traffic-guard/status.json && systemctl is-active ssh ufw fail2ban sing-box vnstat traffic-guard.timer"`；若本地已放置可选监控脚本，则执行 `.\mon.cmd --once`。
- **Verification Gate 6**：
  - `ssh lightsail "~/.local/bin/agy --version"` 正常输出版本号。
  - 原生巡检（或可选的 `.\mon.cmd --once`）返回码 `0`，所有核心服务为 `active` 且 `status.json` 正常可读。

#### Phase 7：收尾审计与交付
- **动作**：
  1. 确认本地目录已清理临时测试 YAML，确认旧默认 `.pem` 已失效并提示用户归档或销毁。
  2. 提醒用户定期关注 AWS Budgets 告警邮件与 Credits 到期日。
- **最终交付判据**：以下五项终态标准全部验收通过后即可交付使用：
  1. SSH 仅开放白名单 IP 与 Ed25519 认证。
  2. 代理三核启用零域名 SSL Pinning，服务端运行在低权沙箱并拦截私网与 IMDS 访问。
  3. 日/月自动流量熔断定时任务正常生效。
  4. Windows `/32` 直连路由不受 FlClash 订阅切换影响。
  5. 单节点实测具备 60+ Mbps 吞吐能力，且 DNS 与 WebRTC 泄露均为 `0`。
