# NapCatQQ v4.18.42 社区存档

> **本仓库不是官方仓库**，是社区存档点。上游 `NapNeko/NapCatQQ` 已于 **2026-11-12** 删除全部 Release，这里保留一份 v4.18.42 的原始资产，供已部署的用户取用。

## 为什么有这个仓库

上游删掉 Release 之后，很多人的安装包还在用、重装时却找不到下载地址。这里把 v4.18.42 的原始文件**原样存下来**并附上 SHA-256，方便核对与取用。

- 上游仓库：https://github.com/NapNeko/NapCatQQ （2026-11-12 移除全部 Release）
- 本份来源：https://github.com/XingYunStar/NapCatQQ/releases/tag/v4.18.42

## 国内镜像（GitCode）

大陆网络访问 GitHub 较慢时，可从 GitCode 镜像取用同一份文件（内容与哈希完全一致）：

- 仓库：https://gitcode.com/kongdaokeji/NapCatQQ
- 下载：https://gitcode.com/kongdaokeji/NapCatQQ/releases/tag/v4.18.42

## 下载与校验

两个文件均来自原发布，**用前请务必核对 SHA-256**：

| 文件 | 大小（字节） | SHA-256 |
|---|---|---|
| `NapCat.Shell.Windows.Node.zip` | 124162399 | `77397ac38d66f46383e48f08f35d5f9d37ec575c22069f62d6c600e73b4521ed` |
| `NapCat.Shell.zip` | 35967555 | `02e5ff0f79916c1e04c81c1b4590056406fb4293f1f1300c955e71fd08b2829d` |

Windows（PowerShell）校验：

```text
Get-FileHash NapCat.Shell.zip -Algorithm SHA256
```

Linux / macOS：

```bash
sha256sum NapCat.Shell.zip
```

## 说明

1. 与 NapNeko 官方**无任何关系**，不代表原作者立场
2. 所有文件版权归原作者，此处仅作历史版本留存
3. **不提供**修改版 / 破解版 / 去限制版，只有原样备份
4. 原作者如要求下架，会立即处理
5. 使用、部署、配置问题请前往上游社区，**本仓库不提供技术支持**

讨论与存档请求：[Discussions](../../discussions) · 下载问题：[Issues](../../issues)

---

# NapCatQQ v4.18.42 Archive (English)

Backup of the NapCatQQ v4.18.42 release assets.

- Upstream: https://github.com/NapNeko/NapCatQQ (all releases removed by upstream on 2026-11-12)
- Source of this copy: https://github.com/XingYunStar/NapCatQQ/releases/tag/v4.18.42

## China Mirror (GitCode)

If GitHub is slow from mainland China, the same files (identical SHA-256) are mirrored at
https://gitcode.com/kongdaokeji/NapCatQQ/releases/tag/v4.18.42

## Assets

| File | Size (bytes) | SHA-256 |
|---|---|---|
| NapCat.Shell.Windows.Node.zip | 124162399 | `77397ac38d66f46383e48f08f35d5f9d37ec575c22069f62d6c600e73b4521ed` |
| NapCat.Shell.zip | 35967555 | `02e5ff0f79916c1e04c81c1b4590056406fb4293f1f1300c955e71fd08b2829d` |

Verify before use:

```text
Get-FileHash <file> -Algorithm SHA256
```

This is a community archive, not an official repository. No modified or repackaged builds are provided. Contact the upstream community for usage support.
