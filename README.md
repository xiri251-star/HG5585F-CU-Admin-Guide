# 烽火 HG5585F 联通版（CU）获取超级管理员密码

> 通过光猫自带的 `/fh_tool/api` 隐藏接口，**只读**读取超级管理员账号密码。
> 适用于 FiberHome HG5585F 联通定制版（CH_CU），已验证软件版本：`V03.00.M0000`。

[![device](https://img.shields.io/badge/device-HG5585F%20CU-blue)](#)
[![firmware](https://img.shields.io/badge/firmware-V03.00.M0000-green)](#)
[![access](https://img.shields.io/badge/access-read--only-informational)](#)

> [!WARNING]
> 本指南仅用于**自己拥有并管理**的光猫。请勿用于未经授权的设备。
> 不同地区、不同固件的接口可能不同；操作前请先备份 LOID、宽带账号和 VLAN 等关键配置。

---

## 目录

- [为什么要用 `/fh_tool/api`](#为什么要用-fh_toolapi)
- [开始前检查清单](#开始前检查清单)
- [一键脚本（推荐）](#一键脚本推荐)
- [步骤 1：确认网络可达](#步骤-1确认网络可达)
- [步骤 2：找到接口用的 LAN MAC](#步骤-2找到接口用的-lan-mac)
- [步骤 3：安装 fh_tool-cli](#步骤-3安装-fh_tool-cli)
- [步骤 4：只读验证](#步骤-4只读验证)
- [步骤 5：读取超级管理员密码](#步骤-5读取超级管理员密码)
- [步骤 6：登录后台](#步骤-6登录后台)
- [成功标准](#成功标准)
- [常见问题](#常见问题)
- [可选：开启 Telnet](#可选开启-telnet)
- [安全清单](#安全清单)
- [参考资料](#参考资料)

---

## 为什么要用 `/fh_tool/api`

在 `V03.00.M0000` 这类新固件上，旧的 `telnetenable.cgi` 和未登录状态的 `/cgi-bin/ajax` 通常会返回 **403 Forbidden**。这并不是 MAC 填错，而是旧接口已被关闭。

光猫内部仍保留了 `/fh_tool/api` 接口，用于读取设备信息和管理账号。协议要点：

- 请求/响应体为 JSON，使用 **AES-128-CBC** 加密后以 Base64 放入 `text/plain` 请求体；
- 密钥材料由 **设备 MAC** 经 SHA-256 派生（key/iv 使用摘要中的十六进制字符）；
- 读账号需要调用 `GetAdminAccount`；
- 端口多数固件为 `8080`，本版本为 **80**（用 `--fh-port 80` 指定）。

```mermaid
flowchart LR
    A[连接光猫局域网] --> B[读取机身标签 MAC]
    B --> C[确定接口 LAN MAC]
    C --> D[安装 fh_tool-cli]
    D --> E[GetDevInfo 只读验证]
    E -- result=0 --> F[GetAdminAccount 读取超密]
    E -- 403/失败 --> C
    F --> G[登录 cu.html]
```

---

## 开始前检查清单

- [ ] 手机或电脑已连接该光猫所在的局域网，能访问 `http://192.168.1.1`
- [ ] 已用普通用户登录后台，记录 **LOID / PASSWORD / 宽带账号 / VLAN**
- [ ] 明确本次操作**只读**，不恢复出厂、不刷机、不删除连接
- [ ] 准备好光猫背面的标签信息（型号、MAC、SN）

> [!NOTE]
> 机身标签上的 `FHTTxxxxxxxx` 通常是 **PON SN**，不是 MAC。MAC 只包含 `0-9` 和 `A-F`。

---

## 一键脚本（推荐）

仓库提供了 `hg5585f-admin.sh`，它封装了以下流程：

- 自动查找 `fh-tool`（支持 PATH、`/opt/python/bin/fh-tool`、`~/.local/bin/fh-tool` 等路径）
- 检查参数与 MAC 格式
- `GetDevInfo` 只读验证
- 如果标签 MAC 返回 403，自动尝试末位 `±1 / ±2`
- `GetAdminAccount` 读取超级管理员账号密码

```bash
chmod +x hg5585f-admin.sh

# 临时传入 LAN MAC
./hg5585f-admin.sh --mac AABBCCDDEEF0

# 或先写入本机配置，之后直接运行
mkdir -p ~/.config
cat > ~/.config/hg5585f-admin.conf <<'EOF'
IP="192.168.1.1"
MAC="AABBCCDDEEF0"
PORT="80"
EOF
chmod 600 ~/.config/hg5585f-admin.conf
./hg5585f-admin.sh
```

> [!TIP]
> 如果 `fh-tool` 不在 `PATH` 中（例如某些环境安装在 `/opt/python/bin/fh-tool`），脚本会自动探测；也可以使用 `--fh-tool /opt/python/bin/fh-tool` 显式指定。
>
> 如果系统不允许给脚本设置执行权限（如部分 Android 共享目录），可以直接用 `bash hg5585f-admin.sh ...` 运行，或将脚本复制到 `~/.local/bin` 后再 `chmod +x`。

---

## 步骤 1：确认网络可达

```bash
curl -s -m 4 -o /dev/null -w '%{http_code}\n' http://192.168.1.1/
curl -s -m 4 http://192.168.1.1/ | grep -o '<title>[^<]*</title>'
```

预期：

```text
200
<title>中国联通智能网关</title>
```

> [!TIP]
> 如果设备在路由器后面、手机拿到的是 `192.168.10.x` 之类地址，但 `curl` 仍返回 200，说明路由器的 WAN 口与光猫在同一网段，可以继续；接口加密请求仍使用光猫的 LAN MAC。

---

## 步骤 2：找到接口用的 LAN MAC

光猫可能有多个 MAC：标签 MAC、WAN MAC、LAN MAC、Wi-Fi MAC。`/fh_tool/api` 使用的通常是**网关 LAN MAC**，不一定等于标签上印的那个。

### 方法 A：直接试

1. 取标签 MAC，去掉冒号，转成 12 位大写十六进制；
2. 用它执行 `GetDevInfo`（见步骤 4）；
3. 如果返回 **HTTP 403**，尝试末位 `±1` 的变体（例如末尾 `F1` 改 `F0`）；
4. 哪个返回 `result=0`，哪个就是接口用的 LAN MAC。

### 方法 B：直连光猫，用 ARP 查

用网线把电脑直连光猫 LAN 口，保证电脑在 `192.168.1.0/24` 网段：

```bash
ping -c 2 192.168.1.1
arp -a 192.168.1.1
```

输出中对应的物理地址就是 LAN MAC。Linux/macOS 也可用：

```bash
ip neigh show 192.168.1.1
```

### 统一设置变量

以下命令使用 shell 变量，先把示例值替换成你的设备信息：

```bash
export MODEM_IP=192.168.1.1
export LAN_MAC=AABBCCDDEEF0      # 12 位大写十六进制，无冒号
export FH_PORT=80
```

> [!IMPORTANT]
> `LAN_MAC` 不要写成 `AA:BB:CC:DD:EE:F0`，接口需要**不带冒号**的形式；工具也接受带冒号写法，但手动拼接时容易出错。

---

## 步骤 3：安装 fh_tool-cli

`fh_tool-cli` 是社区维护的 Python CLI，封装了 `/fh_tool/api` 的加密调用。

任选一种安装方式：

```bash
# 方式 A：pipx（推荐，环境隔离）
pipx install fh_tool-cli

# 方式 B：pip 用户安装
python3 -m pip install --user fh_tool-cli

# 方式 C：不安装，用 uv 临时运行
uvx --from fh_tool-cli fh-tool --help
```

验证：

```bash
fh-tool --help

# 如果提示 command not found，先确认实际路径
command -v fh-tool || ls -l /opt/python/bin/fh-tool
```

把可能的安装目录加入 PATH：

```bash
export PATH="/opt/python/bin:$HOME/.local/bin:/usr/local/bin:$PATH"
```

> [!IMPORTANT]
> 某些环境（如手机 proot Ubuntu）里 `pip` 安装的脚本位于 `/opt/python/bin/fh-tool`，不在默认 PATH 中。此时把后文的 `fh-tool` 替换为 `/opt/python/bin/fh-tool` 即可：
>
> ```bash
> /opt/python/bin/fh-tool admin-account --ip "$MODEM_IP" --mac "$LAN_MAC" --fh-port "$FH_PORT" --json
> ```
>
> 一键脚本会自动查找该路径，无需手动替换。

---

## 步骤 4：只读验证

### 4.1 探测接口

```bash
fh-tool probe --ip "$MODEM_IP" --mac "$LAN_MAC" --fh-port "$FH_PORT" --json
```

重点看：

- `tcp.80` 为 `true`（端口可达）；
- `surface./fh_tool/api.status_code` 为 `400`（空请求返回 400 是正常的，说明接口存在）。

### 4.2 读取设备信息

```bash
fh-tool dev-info --ip "$MODEM_IP" --mac "$LAN_MAC" --fh-port "$FH_PORT" --json
```

预期关键字段：

```json
{
  "request": { "index": "1", "func": "GetDevInfo" },
  "response": {
    "index": "1",
    "softwareversion": "<SOFTWARE_VERSION>",
    "hardwareversion": "<HARDWARE_VERSION>",
    "area_code": "<AREA_CODE>",
    "operator_name": "<OPERATOR>",
    "result": 0
  }
}
```

> [!IMPORTANT]
> 只有 `result` 为 `0` 才说明 MAC 和加密协议正确。返回 403 时先回到步骤 2 检查 MAC，再确认 80 端口是否开放。

---

## 步骤 5：读取超级管理员密码

```bash
/opt/python/bin/fh-tool admin-account --ip "$MODEM_IP" --mac "$LAN_MAC" --fh-port "$FH_PORT" --json
```

预期输出：

```json
{
  "response": {
    "index": "1",
    "result": 0,
    "adminname": "<ADMIN_USERNAME>",
    "adminpwd": "<ADMIN_PASSWORD>"
  }
}
```

- `adminname`：超级管理员用户名（常见为 `CUAdmin`，以实际返回为准）
- `adminpwd`：超级管理员密码

---

## 步骤 6：登录后台

1. 浏览器访问：`http://192.168.1.1/cu.html`
2. 输入步骤 5 得到的用户名和密码
3. 登录后可查看/修改桥接、VLAN、Wi-Fi 等设置

> [!NOTE]
> 登录失败时不要反复猜默认密码。连续输错可能触发临时锁定；正确的的做法是重新执行步骤 5，读取运营商最新下发的密码。

---

## 成功标准

- [ ] `curl` 返回 200，页面标题为“中国联通智能网关”
- [ ] `dev-info` 返回 `result=0`
- [ ] `admin-account` 返回 `result=0`，拿到 `adminname` / `adminpwd`
- [ ] 可用该账号登录 `http://192.168.1.1/cu.html`

---

## 常见问题

| 现象 | 可能原因 | 处理 |
|---|---|---|
| `/cgi-bin/telnetenable.cgi` 返回 403 | 新版固件关闭旧接口 | 改用 `/fh_tool/api`，这是正常现象 |
| `/cgi-bin/ajax` 返回 403 | 未登录或接口已封 | 不需要它；用 `GetDevInfo` / `GetAdminAccount` |
| `/fh_tool/api` 返回 403 | LAN MAC 不对，或固件不支持 | 试末位 `±1`；直连光猫用 ARP 确认；确认端口 80 |
| 8080 端口不通 | 该版本接口在 80 | 加 `--fh-port 80` |
| 空请求返回 400 | 接口存在，但需要加密请求体 | 正常，用 `fh-tool` 直接调用即可 |
| `dev-info` 的 `result != 0` | 加密握手失败 | 检查 MAC 是否为 12 位大写十六进制、无冒号 |
| 密码登录失败 | 运营商已远程更新密码 | 重新执行步骤 5 |
| 返回乱码或解密失败 | MAC 与设备实际 LAN MAC 不匹配 | 回到步骤 2，用 ARP 确认真实 LAN MAC |

> [!TIP]
> 不同地区/固件可能只支持部分 `fh_tool` 方法。先做只读的 `GetDevInfo`，再尝试 `GetAdminAccount`；不要一上来就执行写入类操作。

---

## 可选：开启 Telnet

> [!CAUTION]
> 本指南获取超密**不需要**开启 Telnet。以下步骤会改变设备运行状态，仅供确有需要的人参考。
> 开启后不要把 23 端口暴露到公网，使用完建议关闭。

```bash
# 1. 运行时开启 Telnet（写入操作，需要 --confirm）
fh-tool telnet enable --ip "$MODEM_IP" --mac "$LAN_MAC" --fh-port "$FH_PORT" --confirm

# 2. 检查 23 端口
fh-tool ports --ports 23 --ip "$MODEM_IP"

# 3. 读取设备实际保存的 Telnet 凭据
fh-tool call --func GetTelnetInfo \
  --ip "$MODEM_IP" --mac "$LAN_MAC" --fh-port "$FH_PORT" --json
```

`GetTelnetInfo` 的返回字段：

| 字段 | 含义 |
|---|---|
| `info1` | Telnet 登录用户名 |
| `info2` | Telnet 登录密码 |
| `info4` | `su` 提权密码 |

登录后如需提权：

```bash
telnet 192.168.1.1
# 输入 info1 / info2 登录
su
# 输入 info4
id
```

> [!NOTE]
> `TelnetEnable` 通常只改变运行时状态，重启后可能失效；长期保留需要在设备内写入持久化开关。不同固件字段可能不同，本指南不展开。

---

## 安全清单

- 超级管理员密码可能被运营商远程更新，失效时重新读取即可。
- 不要把超密、Telnet 账号密码或开启的 23 端口暴露到公网。
- 修改桥接/VLAN 前，先记录 LOID、宽带账号、VLAN、IPTV 配置。
- 不要随意恢复出厂设置；部分设备需要 LOID 才能重新注册。

---



> 免责声明：本文仅用于自有设备的配置管理与技术研究。固件差异、运营商策略变化可能导致结果不同；操作风险由使用者自行承担。
