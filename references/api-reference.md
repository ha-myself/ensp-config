# eNSP Flask Server API 速查表

**服务器地址**: `http://127.0.0.1:5000`
**启动命令**: `cd C:\Users\Ma\Desktop\ensp\mcpensp1; python app.py`

---

## 所有端点

### 扫描设备
```
GET /api/devices/scan?start=2000&end=2100
返回: [{port, path, name}, ...]
```

### 连接设备
```
POST /api/devices/connect
Body: {"port": 2000}
返回: {"success": true, "port": 2000, "path": "127.0.0.1:2000", "name": "..."}
```

### 发送单条命令
```
POST /api/devices/command
Body: {"path": "127.0.0.1:2000", "command": "display version"}
返回: {"success": true, "output": "...", "path": "..."}
```

### 批量发送命令 ⭐
```
POST /api/devices/batch_command
Body: {"path": "127.0.0.1:2000", "commands": ["cmd1", "cmd2", ...]}
返回: {
  "success": true,
  "results": [
    {"command": "cmd1", "success": true, "output": "...", "has_error": false},
    {"command": "cmd2", "success": true, "output": "...", "has_error": true}
  ]
}
```
- `has_error`: output 中含 "Error:"（不含 "Error: Unrecognized command"）时为 true
- 每条命令间隔 3 秒（已内置于 send_cmd）
- **不因单条报错而中断**，会继续执行全部命令

### 断开设备
```
POST /api/devices/disconnect
Body: {"path": "127.0.0.1:2000"}
返回: {"success": true}
```

### 获取已连接设备
```
GET /api/devices
返回: [{port, path, name}, ...]
```

### 重命名设备
```
POST /api/devices/rename
Body: {"path": "127.0.0.1:2000", "name": "Core-SW-01"}
返回: {"success": true}
```

---

## PowerShell 调用示例

```powershell
# 扫描
Invoke-RestMethod -Uri "http://127.0.0.1:5000/api/devices/scan?start=2000&end=2100"

# 连接
$b = @{port=2000} | ConvertTo-Json
Invoke-RestMethod -Uri "http://127.0.0.1:5000/api/devices/connect" -Method POST -Body $b -ContentType "application/json"

# 批量命令
$cmds = @("system-view","sysname Test","return","save","y")
$b = @{path="127.0.0.1:2000"; commands=$cmds} | ConvertTo-Json -Depth 3
$r = Invoke-RestMethod -Uri "http://127.0.0.1:5000/api/devices/batch_command" -Method POST -Body $b -ContentType "application/json"
# 检查报错
$r.results | Where-Object {$_.has_error}

# 断开
$b = @{path="127.0.0.1:2000"} | ConvertTo-Json
Invoke-RestMethod -Uri "http://127.0.0.1:5000/api/devices/disconnect" -Method POST -Body $b -ContentType "application/json"
```
