# TG-FF VIP Patch

TG-FF Agent **5.1.3（Linux）** 的本地 VIP 功能校验补丁。

> 仅用于本地学习、研究与自有环境测试。补丁只绕过 TG-FF 自身的 VIP 功能门禁，不会绕过 Telegram 账号限速或服务端 Premium 限制。

## 原理

TG-FF Agent 把运行时应用放在加密的 patch bundle 里：

```
~/.local/share/com.tgff.agent/runtime/patch/f-*.bundle
```

补丁脚本会：

1. 读取当前启用的 patch bundle；
2. 使用内置的 TGFFKEY 1 AES-GCM 密钥解密；
3. 替换 `b/IIiiiiIiiIi.class` 中的 VIP 判断方法 `iIIIiiIiiII()Z`，使其恒返回 `true`；
4. 重新加密并原子替换原 bundle；
5. 原文件备份为 `*.orig`；
6. 可选：读取本地控制中心凭据并自动重启 TG-FF runtime。

修改前会校验目标类的 SHA-256，避免误改其他版本。

## 用法

```bash
# 打补丁并在成功后重启 TG-FF runtime
python3 tgff-vip-patch.py

# 只打补丁，不自动重启
python3 tgff-vip-patch.py --no-restart

# 从 *.bundle.orig 恢复原版并重启
python3 tgff-vip-patch.py --restore
```

如果已经打过补丁，重复运行会提示：

```text
already patched: ...
```

## 依赖

- Python 3
- `cryptography`
- 已安装的 TG-FF Agent 5.1.3（Linux）
- 需要自动重启时：本地控制中心已运行，且存在
  `~/.local/share/com.tgff.agent/login-credentials.txt`

## 验证

补丁后调用 TG-FF runtime 的 `getAuth`，应返回：

```json
{
  "code": 1,
  "exptime": 0,
  "diff": 0,
  "download_count": 3,
  "isVip": true
}
```

## 备份与恢复

运行脚本后会在 patch 目录留下：

```text
f-xxx.bundle       # 已打补丁
f-xxx.bundle.orig  # 原始文件
```

使用 `--restore` 可恢复原版。TG-FF 后续升级后 patch bundle 可能被替换，需要重新运行本补丁。

## 限制

- 只适配 TG-FF Agent 5.1.3 的类版本；遇到其他版本会提示 `unsupported TG-FF class version`。
- 只解锁 TG-FF 本地 VIP 功能，例如链接下载、评论下载、批量任务等。
- 不解除 Telegram 账号的下载限速。
- 实测仅适用于本机当前运行环境，升级后需重新适配。
