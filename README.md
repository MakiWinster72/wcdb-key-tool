# wcdb-key-tool

微信 4.1+ 数据库（WCDB / SQLCipher4）密钥提取与解密工具，支持 Linux、macOS 和 Windows。拿到 passphrase 后用 PBKDF2 派生每个库的密钥，最终输出可以直接用 SQLite 读取的明文数据库。

> 仅用于提取**自己设备上自己账号**的聊天数据，请勿用于他人设备或批量采集。

## 平台支持

| 平台 | 脚本 | 密钥获取方式 | 是否需要退出微信 |
|---|---|---|---|
| Linux | `wcdb_key_tool.py` | GDB 断点 + PBKDF2 | 推荐完全退出后重启到登录界面 |
| macOS | `wcdb_key_tool_macos.py` | LLDB 断点 `CCKeyDerivationPBKDF` + PBKDF2 | 推荐完全退出后重启到登录界面 |
| Windows | `wcdb_key_tool_windows.py` | 运行时 `Config.Cipher` 内存扫描 + PBKDF2 | **不需要，已登录状态可直接提取和解密（已实测）** |

## 环境要求

**Linux**

- 微信 4.1+
- Python 3.10+
- GDB（Arch：`sudo pacman -S gdb`，Debian/Ubuntu：`sudo apt install gdb`）
- OpenSSL（系统自带）
- root 权限或 `CAP_SYS_PTRACE`

**macOS**

- 微信 4.1+
- Python 3.10+
- Xcode Command Line Tools（提供 `lldb`）：`xcode-select --install`
- 需要先对微信重签名去掉 Hardened Runtime
- root 权限（`task_for_pid` / LLDB attach）

**Windows**

- 微信 4.1+（旧版本会自动回退到内存扫描）
- Python 3.10+
- 无需第三方依赖；扫描失败时尝试以管理员身份运行
- `capture-experimental` 才需要 `cdb.exe`，属于研究性备用路线

## 快速开始（Linux）

### 1. 准备微信

**完全退出微信**，再重新启动，停在登录界面，先不要点登录。

### 2. 提取密钥并解密

```bash
sudo python3 wcdb_key_tool.py extract --decrypt
```

如果数据库不在默认位置，手动指定 `--db-dir`：

```bash
sudo python3 wcdb_key_tool.py extract --decrypt \
  --db-dir /path/to/xwechat_files/<wxid>/db_storage
```

工具会先扫描数据库，然后等待你在微信里登录（默认 300 秒）。看到等待提示后扫码或输入密码即可。登录慢可以加大超时：

```bash
sudo python3 wcdb_key_tool.py extract --decrypt --timeout 600
```

完成后得到：

| 文件/目录 | 说明 |
|---|---|
| `all_keys.json` | 每个数据库的密钥 |
| `decrypted/` | 解密后的明文 SQLite 数据库 |

因为提取过程用了 `sudo`，输出文件默认属于 root。把属主改回当前用户，后续才能用普通用户更新和读取：

```bash
sudo chown -R "$USER:$USER" all_keys.json decrypted
```

首次提取成功后，passphrase 会缓存在 `/root/.wcdb-key-tool/wechat-passphrase.json`（因为用 sudo 运行），以后提取不必再重新登录。

## 快速开始（Windows）

**微信 4.1+ 不需要退出登录**，保持登录状态直接运行即可（已实测）：

```powershell
python3 wcdb_key_tool_windows.py extract --decrypt
```

- 新版微信走运行时 `Config.Cipher` 只读内存扫描，不修改微信行为
- 扫描不到时尝试以管理员身份运行
- 数据库不在默认位置时加 `--db-dir "C:\path\to\db_storage"`
- 输出同样是 `all_keys.json` 和 `decrypted\`

日常更新也**可以在微信登录状态下直接执行**：

```powershell
python3 wcdb_key_tool_windows.py decrypt
```

如果需要包含 WAL 中最新的消息，建议先完全退出微信再解密。

> `capture-experimental` 是未验证的研究性备用路线，不是 Windows 主路径。

## 快速开始（macOS）

macOS 的 LLDB 需要先去掉微信的 Hardened Runtime：

```bash
sudo codesign --force --deep --sign - /Applications/WeChat.app
```

然后完全退出微信，重新启动到登录界面，再运行：

```bash
sudo python3 wcdb_key_tool_macos.py extract --decrypt
```

看到等待提示后扫码/输入密码登录。断点打在系统 `CCKeyDerivationPBKDF` 上，默认等待 300 秒，可用 `--timeout` 调整。

首次提取成功后 passphrase 缓存在 `/root/.wcdb-key-tool/wechat-passphrase.json`，把输出属主改回当前用户，之后不必重复登录：

```bash
sudo chown -R "$USER" all_keys.json decrypted
python3 wcdb_key_tool_macos.py decrypt
```

## 继续更新数据

密钥通常不会变，日常更新**不需要重新提取**：

1. Linux / macOS 建议正常完全退出微信，让 WCDB 把 WAL 内容合并回主库；Windows 可以直接在登录状态下操作。
2. 重新解密：

```bash
# Linux
python3 wcdb_key_tool.py decrypt

# macOS
python3 wcdb_key_tool_macos.py decrypt

# Windows
python3 wcdb_key_tool_windows.py decrypt
```

默认读取 `all_keys.json` 里记录的数据库目录，并覆盖输出到 `decrypted/`。

只有以下情况才需要重新提取密钥：

- 换了微信账号
- 重装微信 / 数据库被重建
- `decrypt` 时大量数据库 HMAC 校验失败（说明 `all_keys.json` 已过期）

重新提取：

```bash
# Linux
sudo python3 wcdb_key_tool.py extract --decrypt
sudo chown -R "$USER:$USER" all_keys.json decrypted

# macOS
sudo python3 wcdb_key_tool_macos.py extract --decrypt
sudo chown -R "$USER" all_keys.json decrypted

# Windows（不需要 sudo）
python3 wcdb_key_tool_windows.py extract --decrypt
```

如果新增了数据库（例如 `message_2.db`），原有的 `all_keys.json` 会缺少它们的密钥；重新跑一次 `extract` 会用已保存的 passphrase 补派生，不需要重新登录。

> 建议每次都先退出微信再解密。微信运行期间有未合并的 `-wal` 文件，直接解密可能缺少最近的记录；正常退出时 WCDB 会把 WAL checkpoint 回主库，快照更完整。

## 让 Agent 读取

解密后的数据库就是普通 SQLite，Agent 可以直接用 `sqlite3` 只读查询。建议先复制一份只读副本，避免误写：

```bash
cp -r decrypted decrypted-ro
```

常用结构：

| 路径 | 内容 |
|---|---|
| `decrypted/contact/contact.db` | 联系人、群资料（`contact`、`chat_room`） |
| `decrypted/session/session.db` | 会话列表（`SessionTable`） |
| `decrypted/message/message_0.db` | 消息分表（`Msg_<md5>`） |
| `decrypted/message/message_1.db` | 更多消息 |
| `decrypted/message/message_resource.db` | 消息中的图片、文件、视频引用 |

几个关键规则：

- 消息按会话拆分，表名 = `Msg_` + `md5(会话 username)`。
- `Name2Id` 表保存会话/发送者 id；昵称需要再查 `contact` 表。
- `create_time` 是 Unix 秒，可用 `datetime(create_time,'unixepoch','localtime')` 转本地时间。
- 文本消息的 `message_content` 通常以 `发送者wxid:\n` 开头。

示例：查看某个会话最近的 20 条消息：

```bash
WXID='wxid_xxxxxxxxxxxxxxxx'
TBL="Msg_$(printf '%s' "$WXID" | md5sum | cut -d' ' -f1)"
sqlite3 -header 'file:decrypted/message/message_0.db?mode=ro' \
  "select datetime(create_time,'unixepoch','localtime') as time,
          local_type,
          substr(message_content,1,120) as content
   from \"$TBL\"
   order by create_time desc
   limit 20;"
```

> 以上 `md5sum` 示例适用于 Linux / macOS；Windows 可用 Git Bash / WSL，或用 Python 的 `hashlib.md5(用户名.encode()).hexdigest()` 计算表名。

交给 Agent 时建议明确说明：

- 只读打开：`sqlite3 'file:/path/to/decrypted-ro/xxx.db?mode=ro'`
- 不要修改、上传或外发任何数据
- 需要跨库关联时，先看 `contact.db` 的 `contact` 表、`message_0.db` 的 `Name2Id` 表

## 导出聊天记录

### 推荐：chatlog-web

[chatlog-web](https://github.com/sinyu1012/chatlog-web) 是微信聊天记录的 Web 阅读、搜索与导出工具，**原生支持导入本工具生成的解密数据库**，浏览器本地解析，不需要额外后端。

```bash
git clone https://github.com/sinyu1012/chatlog-web
cd chatlog-web
npm ci          # 需要 Node.js 22
npm run serve   # 打开 http://localhost:8080
```

打开后在侧栏进入「数据来源」，选择 `decrypted/` 目录或其中多个 `.db` 文件即可。

- 支持按会话查看、关键词搜索、统计、媒体浏览
- 支持导出文本 / CSV / JSON（单次最多 5000 条）
- 导入前请确认是同一账号、已退出微信后生成的快照（WAL 已合并）

### 直接导出 CSV

```bash
TBL="Msg_$(printf '%s' "$WXID" | md5sum | cut -d' ' -f1)"
sqlite3 -header -csv 'file:decrypted/message/message_0.db?mode=ro' \
  "select datetime(create_time,'unixepoch','localtime') as time,
          local_type,
          message_content
   from \"$TBL\"
   order by create_time;" > messages.csv
```

也可以直接写 SQL 导出联系人、群列表、会话统计等任意数据。Windows 下建议在 Git Bash / WSL 中执行上面的命令，或直接用 Python 的 `sqlite3` 模块导出。

## 常见问题

**等待超时 / 断点没触发**

- Linux / macOS 按「完全退出微信 → 启动到登录界面 → 运行工具 → 登录」的顺序操作
- Windows 主路径是内存扫描，不需要退出登录；只有 `capture-experimental` 才会等待断点
- 加大 `--timeout`
- 失败信息里的诊断段会显示断点是否设置、是否命中：Linux `--- GDB 诊断 ---`、macOS `--- LLDB 诊断 ---`、Windows `--- cdb 诊断 ---`

**调试器无法附加（Linux / macOS）**

- 用 `sudo` 运行；Linux 也可以临时放开 ptrace：

```bash
echo 0 | sudo tee /proc/sys/kernel/yama/ptrace_scope
```

**解密时全部 HMAC 校验失败**

- `all_keys.json` 已过期，按对应平台重新执行 `extract --decrypt`

**输出文件属于 root（Linux / macOS）**

- 需要普通用户读写时：

```bash
# Linux
sudo chown -R "$USER:$USER" all_keys.json decrypted

# macOS
sudo chown -R "$USER" all_keys.json decrypted
```

**只有部分最近消息**

- 微信还在运行时 `-wal` 中有未合并数据；完全退出微信后重新执行 `decrypt`
- Windows 虽然可以在登录状态下解密，但要拿到 WAL 里的最新消息，同样建议先退出微信

## 安全说明

- `all_keys.json` 是全部数据库密钥，`decrypted/` 是聊天明文，二者都已在 `.gitignore` 中
- 不要提交、上传或分享这些文件
- passphrase 保存位置（权限 600）：
  - Linux / macOS 用 sudo 运行时：`/root/.wcdb-key-tool/wechat-passphrase.json`
  - Windows 或普通用户：用户目录下的 `.wcdb-key-tool/wechat-passphrase.json`
