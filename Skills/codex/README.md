# Codex 技能概览

用于管理可复用的 Codex 技能，每个技能一个子目录并包含 `SKILL.md` 说明。按需复制到本地 `.codex/skills` 目录即可生效。

## 技能列表

| 技能 | 用途简述 |
| --- | --- |
| ps-utf8-io | 教程：在 Windows PowerShell 中强制使用 UTF-8 编码进行文本读写，避免乱码 |

## 安装路径

1. 选择需要的技能文件夹（如 `ps-utf8-io`）。
2. 将其复制到当前用户的 `.codex/skills` 目录：
	- Windows: `C:\Users\Administrator\.codex\skills`
	- macOS/Linux: `~/.codex/skills`
3. 如无该目录，可手动创建后再放入。

## `ps-utf8-io` 快速使用

PowerShell 读取或写入文本时，显式指定 UTF-8 避免默认编码导致的中文乱码：

```powershell
# 读取整文件内容
Get-Content -Path <path> -Raw -Encoding utf8

# 覆盖写入或输出
Set-Content -Path <path> -Encoding utf8
Out-File -FilePath <path> -Encoding utf8

# 追加写入
Add-Content -Path <path> -Encoding utf8
```

如果源文件并非 UTF-8，先确认或转换编码后再操作。更多背景可在 `ps-utf8-io/SKILL.md` 中查看。
