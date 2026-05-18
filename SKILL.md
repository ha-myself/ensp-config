---
name: ensp-config
description: >
  通过 Flask REST API 编程式配置 eNSP 虚拟网络设备（AR2220、S5700、S3700、USG5500、AC6605）。
  涵盖设备发现、批量配置、验证、排错、连通性测试全流程。
  当用户需要配置 eNSP 设备、推送配置命令到设备、批量部署网络配置、从方案文档部署拓扑、
  或提到 "配置设备" "部署拓扑" "推送配置" "批量配置交换机/路由器" "配置eNSP" 时触发。
---

# eNSP 设备配置技能

通过 Flask REST API (`http://127.0.0.1:5000`) 批量配置 eNSP 虚拟网络设备。

## 前置条件

1. eNSP 模拟器必须启动且有设备在线
2. 设备通过 Telnet 端口暴露在 `127.0.0.1:2000+`
3. Flask 主服务器和 MCP 服务器都需要启动

### 启动主服务器（Flask Web + REST API）

```powershell
# 检查是否已运行
netstat -ano | Select-String "5000"
# 如果没有输出，则启动：
cd C:\Users\Ma\Desktop\ensp\mcpensp1; python app.py
```
启动后访问 `http://127.0.0.1:5000` 确认 Web UI 可用。

### 启动 MCP 服务器（AI 助手 MCP 接口）

MCP 服务器通过 stdio 协议运行，让 AI 助手可以通过 MCP 工具调用所有设备管理功能。

**方式一：通过 mcp.json 配置自动启动**
项目中的 `mcp.json` 已配置好 MCP 服务，MCP 客户端会自动启动它：
```json
{
  "mcpServers": {
    "ensp": {
      "command": "python",
      "args": ["C:\\Users\\Ma\\Desktop\\ensp\\mcpensp1\\mcp_server.py"],
      "description": "eNSP Device MCP Server"
    }
  }
}
```

**方式二：手动启动（用于调试）**
```powershell
cd C:\Users\Ma\Desktop\ensp\mcpensp1; python mcp_server.py
```

MCP 服务器提供以下工具：
| 工具名 | 说明 | 参数 |
|--------|------|------|
| `scan_devices` | 扫描设备 | `start`, `end` |
| `connect_device` | 连接设备 | `port` |
| `send_command` | 发送命令 | `path`, `command` |
| `disconnect_device` | 断开设备 | `path` |
| `get_connected_devices` | 获取已连接设备 | 无 |
| `rename_device` | 重命名设备 | `path`, `name` |
| `get_topology` | 获取拓扑数据 | 无 |
| `save_topology` | 保存拓扑数据 | `data` |

**注意**：MCP 服务器依赖主服务器，必须先启动 app.py 再启动 MCP 服务器。MCP 服务器本身是一个轻量代理，所有操作最终通过 HTTP 转发到主服务器的 REST API。

---

## 工作流程总览

```
发现设备 → 识别设备 → 按层次配置（每5条检查）→ 命令纠错写回文档 → 全部验证 → 连通性测试
```

---

## 阶段一：设备发现与识别

### 1.1 扫描设备
从端口 2000 开始扫描，找到所有在线设备：
```powershell
$ports = @()
for ($p = 2000; $p -le 2100; $p++) {
    try { $s = New-Object System.Net.Sockets.TcpClient
           if ($s.ConnectAsync('127.0.0.1', $p).Wait(100)) { $ports += $p }; $s.Dispose()
    } catch {}
}
Write-Output "Found: $($ports.Count) ports: $ports"
```

### 1.2 连接所有设备
```powershell
for ($p = 2000; $p -le 2067; $p++) {
    $b = @{port=$p} | ConvertTo-Json
    Invoke-RestMethod -Uri "http://127.0.0.1:5000/api/devices/connect" -Method POST -Body $b -ContentType "application/json" -TimeoutSec 5
}
```

### 1.3 识别设备（通过 hostname 提示符）
向每台设备发送空格命令，解析返回的提示符 `<hostname>` (用户视图) 或 `[hostname]` (系统视图)：
```powershell
$b = @{path="127.0.0.1:2000"; command=" "} | ConvertTo-Json
$r = Invoke-RestMethod -Uri "http://127.0.0.1:5000/api/devices/command" -Method POST -Body $b -ContentType "application/json"
if ($r.output -match '<([^>]+)>') { $prompt = $Matches[1] }  # 用户视图
elseif ($r.output -match '\[(.+?)\]') { $prompt = $Matches[1] }  # 系统视图
```

### 1.4 构建端口-设备映射表
输出格式：`Port 2000 : ISP-Router / Port 2001 : Egress-RT-01 / ...`

---

## 阶段二：配置部署（核心）

### 2.1 配置顺序（自底向上）
**严格遵守此顺序**，因为上层依赖下层：
1. **接入层交换机**（S3700）— 纯二层，配置最简单
2. **汇聚层交换机**（S5700）— 二层 trunk + SVI + OSPF
3. **核心交换机**（S5700）— MSTP + VRRP + OSPF + DHCP Relay
4. **无线控制器**（AC6605）— WLAN + AP 注册
5. **防火墙**（USG5500）— 安全区域 + 策略 + NAT
6. **出口路由器**（AR2220）— NAT + OSPF + 默认路由
7. **ISP 路由器** — 对端地址 + 回程路由

### 2.2 配置前必须重连
**每台设备配置前**，必须先断开再重连，防止连接超时：
```powershell
$path = "127.0.0.1:PORT"
# 1. 断开
Invoke-RestMethod -Uri "http://127.0.0.1:5000/api/devices/disconnect" -Method POST -Body (@{path=$path}|ConvertTo-Json) -ContentType "application/json" -TimeoutSec 5 | Out-Null
Start-Sleep -Seconds 2
# 2. 重连
Invoke-RestMethod -Uri "http://127.0.0.1:5000/api/devices/connect" -Method POST -Body (@{port=PORT}|ConvertTo-Json) -ContentType "application/json" -TimeoutSec 10 | Out-Null
Start-Sleep -Seconds 1
# 3. 清缓冲区（发送空格）
Invoke-RestMethod -Uri "http://127.0.0.1:5000/api/devices/command" -Method POST -Body (@{path=$path;command=" "}|ConvertTo-Json) -ContentType "application/json" -TimeoutSec 10 | Out-Null
Start-Sleep -Seconds 1
```
**不重连的后果**：连接闲置后变 stale，命令会全部返回 `Error: Unrecognized command`，静默失败。

### 2.3 批量发送配置命令
使用 `/api/devices/batch_command` 端点，将参考文档中的配置块分解为逐行命令数组：

```powershell
$cmds = @("system-view","sysname Core-SW-01","vlan batch 10 20 30",...)
$b = @{path=$path; commands=$cmds} | ConvertTo-Json -Depth 3
$r = Invoke-RestMethod -Uri "http://127.0.0.1:5000/api/devices/batch_command" -Method POST -Body $b -ContentType "application/json"
```

### 2.4 每 5 条命令检查一次报错（关键规则）

**不要一次性发送全部命令后才发现错误。** 将命令分段，每发送约 5 条命令后检查输出：

```powershell
# 分段发送模式示例
$chunks = @(
    @("system-view","sysname XX","undo info-center enable","vlan batch 10 100","dhcp enable"),
    @("interface GigabitEthernet0/0/1","port link-type trunk","port trunk allow-pass vlan all","dhcp snooping trusted","undo shutdown"),
    # ... 继续分段
)
foreach ($chunk in $chunks) {
    $b = @{path=$path; commands=$chunk} | ConvertTo-Json -Depth 3
    $r = Invoke-RestMethod -Uri ...batch_command...
    $errs = $r.results | Where-Object {$_.has_error}
    if ($errs.Count -gt 0) {
        # 报错处理（见 2.5）
    }
}
```

### 2.5 报错处理流程（必须执行）

当发现命令报错时：
1. **读取错误输出**：查看 `$r.output` 中的 `Error:` 行，了解具体错误原因
2. **识别错误类型**：对照下方的《常见错误速查表》
3. **找到正确命令**：根据设备类型确定正确语法
4. **更新文档**：用正确命令替换用户指定 .md 文档中的错误命令
5. **从错误点继续**：修正后发送剩余命令（不需从头开始，除非设备状态混乱）
6. **如果设备状态混乱**：断开→重连→清缓冲区→从头配置该设备

### 2.6 常见错误速查表

| 错误信息 | 原因 | 解决方案 |
|---------|------|---------|
| `Error: Unrecognized command` | 设备不在系统视图，或 VRP 版本不支持该命令 | 检查提示符（`[]`=系统视图），如命令不存在则去掉该命令 |
| `Error: Too many parameters` on `vlan batch` | 一次创建太多 VLAN | 拆分为每行 5-6 个 VLAN |
| `Error: Too many parameters` on `ap-id` | AC6605 不支持 `type-id` 参数 | 改用 `ap whitelist mac XXXX` |
| `Error: Wrong parameter` on `interface GigabitEthernet0/0/3` | S3700 的 GE 口只有 2 个 | 改用 `interface Ethernet0/0/N` |
| `Error: The AP does not exist` | AP 未预配置 | 先用 `ap whitelist mac XXXX` |
| `Error: Incomplete command` | 命令参数不完整 | 用 `?` 查看缺失的参数 |
| `---- More ----` | 输出分页 | 发空格或回车翻页；后续命令用 `\| no-more` |
| `Press ENTER` / `Press any key to log on` | 控制台空闲超时 | 重连后先发送空格清除提示 |
| 命令返回空/超时 | 连接已断开 | 断开→重连→重发 |

---

## 阶段三：设备特定配置规则

### S5700（核心/汇聚交换机）
- **GE 口默认二层**，不能直接配 IP。正确做法：
  ```
  vlan batch 97
  interface GigabitEthernet0/0/3
   port link-type access
   port default vlan 97
  interface Vlanif 97
   ip address 10.0.0.9 255.255.255.252
  ```
- **vlan batch 限制**：每次最多 5-6 个 VLAN，超过则拆分为多行
- 支持：Eth-Trunk、MSTP、VRRP、OSPF

### S3700（接入交换机）
- **仅有 2 个千兆口**：`GigabitEthernet0/0/1` 和 `GigabitEthernet0/0/2` 用于上联
- **其余 22 个为百兆口**：`Ethernet0/0/1` 到 `Ethernet0/0/22` 用于接入
- **`interface range ... to ...` 语法不支持** → 改为逐端口配置
- 管理 IP 配在 Vlanif 10 上

### AC6605（无线控制器）
- **VRP 5.160** 的 AP 注册方式：
  ```
  wlan
   ap auth-mode mac-auth
   ap whitelist mac 00e0-fc5e-60a0    ← 不能用 ap-id 1 type-id 35 mac ...
  ```
- CAPWAP 源接口必须是 Vlanif（通常为 Vlanif 30）
- AP 需要从 DHCP 获取 IP 后才能注册

### AR2220（路由器）
- GE 口默认三层模式，可以直接配 IP
- NAT：`nat outbound <acl-number>` 在出接口下配置
- OSPF router-id 使用 Loopback0 地址

### USG5500（防火墙）
- 接口必须先加入安全区域才能通信
- NAT 策略：`nat-policy interzone trust untrust outbound`
- 策略顺序：先 deny 后 permit

---

## 阶段四：全部配置完成后逐台验证

所有设备配置完成后，**逐台重连并验证**：

```powershell
# 验证项目清单
1. display current-configuration | include sysname    # 主机名
2. display vlan summary                                # VLAN 存在
3. display ip interface brief                           # IP 地址生效
4. display stp brief                                   # STP 状态（交换机）
5. display vrrp brief                                  # VRRP 状态（核心）
6. display ospf peer brief                             # OSPF 邻居（三层设备）
7. display ap all                                      # AP 在线状态（AC）
```

**验证原则**：每条 display 命令后检查输出是否包含预期值。

---

## 阶段五：连通性测试

全部设备验证通过后，**使用各层设备进行连通性测试**。

### 5.1 测试层次（自底向上）

```
接入层 → 汇聚层 → 核心层 → 出口区 → 外网 → 无线 → 跨楼宇
```

### 5.2 具体测试项

| 编号 | 测试项 | 源设备 | 目标 | 预期 |
|-----|--------|-------|------|------|
| 1 | 接入→汇聚 | Acc-SW-KJ-F1-01 | Agg-SW-KJ-01 Loopback0 | 通 |
| 2 | 接入→核心管理 | Acc-SW-KJ-F1-01 | 10.0.10.1 (VRRP VIP) | 通 |
| 3 | 汇聚→核心互联 | Agg-SW-KJ-01 | Core-SW-01 Vlanif97 (10.0.0.1) | 通 |
| 4 | 汇聚→核心管理 | Agg-SW-KJ-01 | 10.0.10.1 | 通 |
| 5 | 核心→核心 | Core-SW-01 | Core-SW-02 Vlanif97 (10.0.0.2) | 通 |
| 6 | 核心→防火墙 | Core-SW-01 | Egress-FW-01 GE0/0/1 (10.0.0.10) | 通 |
| 7 | 核心→路由器 | Core-SW-01 | Egress-RT-01 GE0/0/0 (10.0.0.5) | 通 |
| 8 | 防火墙→路由器 | Egress-FW-01 | Egress-RT-01 (10.0.0.5) | 通 |
| 9 | 路由器→ISP | Egress-RT-01 | ISP (200.1.1.1) | 通 |
| 10 | 路由器→外网 | Egress-RT-01 | 8.8.8.8 (ISP Loopback) | 通 |
| 11 | AC→核心 | Wireless-AC-01 | 10.0.10.1 | 通 |
| 12 | 跨楼宇 | Acc-SW-KJ-F1-01 | Acc-SW-TSG-F1-01 Loopback0 | 通（验证OSPF） |

### 5.3 测试命令格式

```powershell
$b = @{path="127.0.0.1:SOURCE_PORT"; command="ping -c 3 TARGET_IP"} | ConvertTo-Json
$r = Invoke-RestMethod -Uri "http://127.0.0.1:5000/api/devices/command" -Method POST -Body $b -ContentType "application/json"
# 检查输出是否包含 "0.00% packet loss" 或 "100.00% packet loss"
```

### 5.4 测试结果汇总

以表格形式输出所有测试项的结果：
```
连通性测试结果：
PASS  接入→汇聚 (Acc-KJ-F1 → Agg-KJ Loopback)
PASS  接入→核心管理 (Acc-KJ-F1 → 10.0.10.1)
...
总通过率: XX/12
```

---

## 注意事项

1. **文档回写**：配置过程中发现文档命令与实际 VRP 语法不符时，必须更新文档
2. **不要跳过重连**：这是最常见的失败原因
3. **检查输出**：不要只看 `success: true/false`，要读实际的 `output` 内容
4. **VRP 版本差异**：不同 VRP 版本命令语法可能不同，出问题时用 `?` 查看可用命令
5. **分页问题**：`display` 命令输出可能被 `---- More ----` 截断，影响后续命令
6. **AP 注册需要时间**：AP 从 DHCP 获取 IP 到成功注册可能需要几十秒
