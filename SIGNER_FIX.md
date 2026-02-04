# 解决方案: "not enough signers" 错误

## 问题分析

从日志可以看到:

```
🔐 Signer 检查: 总账户=73, 需要签名=4 (应为1)
      ❌ 错误：发现 4 个 signer，列出所有:
         [0] CsjuX7oiUZf3sRp2kt6jUPCW3PcPpEyXAKvjnyipQjPC ✅ 用户
         [14] 7RFbiikw7nrUBoysuWLf66Fgw1aU6g23rKQgmorxqMwa ❌ 非用户!!!
         [34] 7RFbiikw7nrUBoysuWLf66Fgw1aU6g23rKQgmorxqMwa ❌ 非用户!!!
         [51] CsjuX7oiUZf3sRp2kt6jUPCW3PcPpEyXAKvjnyipQjPC ✅ 用户
```

**问题根本原因**: 当从 Titan 和 Jupiter 的 swap 指令中提取 `remaining_accounts` 时，某些账户的 `is_signer` 标志被错误地设置为 `True`。

特别是账户 `7RFbiikw7nrUBoysuWLf66Fgw1aU6g23rKQgmorxqMwa` 在位置 [14] 和 [34] 被标记为需要签名，但这些账户不是用户钱包，无法提供签名。

## 解决方案

在 `add_full_instruction` 函数（或类似的账户提取函数）中，需要**强制将所有非用户钱包账户的 `is_signer` 设置为 `False`**。

### 修复代码示例

在 `bot.py` 中找到提取 remaining_accounts 的代码，添加以下逻辑:

```python
def add_full_instruction(ix, remaining_accounts, user_pubkey):
    """
    从指令中提取账户并添加到 remaining_accounts
    关键: 只有用户钱包才能是 signer
    """
    for account_meta in ix.accounts:
        # 关键修复: 只有用户钱包才能设置 is_signer=True
        # 其他所有账户必须设置为 is_signer=False
        is_signer = (account_meta.pubkey == user_pubkey)
        
        remaining_accounts.append(
            AccountMeta(
                pubkey=account_meta.pubkey,
                is_signer=is_signer,  # 强制只允许用户钱包签名
                is_writable=account_meta.is_writable
            )
        )
```

### 另一种方式 - 在构建交易前清理

```python
def sanitize_remaining_accounts(remaining_accounts, user_pubkey):
    """
    清理 remaining_accounts，确保只有用户钱包是 signer
    """
    sanitized = []
    for account in remaining_accounts:
        # 只有用户钱包可以是 signer
        is_signer = (account.pubkey == user_pubkey)
        
        sanitized.append(
            AccountMeta(
                pubkey=account.pubkey,
                is_signer=is_signer,
                is_writable=account.is_writable
            )
        )
    return sanitized

# 在构建交易前调用
remaining_accounts = sanitize_remaining_accounts(remaining_accounts, WALLET_KEYPAIR.pubkey())
```

## 为什么会出现这个问题?

1. **原始指令的 signer 标志**: Titan 和 Jupiter 返回的 swap 指令中，某些账户被标记为 `is_signer=True`，这是因为在原始 DEX 程序中这些账户可能需要签名（比如流动性提供者或者协议拥有的账户）。

2. **CPI 调用场景不同**: 当你通过自己的程序 CPI 调用这些 DEX 时，只有你的用户钱包需要签名。其他账户的签名由 DEX 程序内部处理。

3. **账户 `7RFbiikw7nrUBoysuWLf66Fgw1aU6g23rKQgmorxqMwa`**: 这可能是 Titan 协议的一个权限账户或者流动性池的管理账户，在原始指令中被标记为 signer，但在 CPI 调用中不需要（也无法）提供其签名。

## 验证修复

修复后，signer 检查应该显示:

```
🔐 Signer 检查: 总账户=73, 需要签名=1 (应为1) ✅
```

只有用户钱包 `CsjuX7oiUZf3sRp2kt6jUPCW3PcPpEyXAKvjnyipQjPC` 应该被标记为 signer。
