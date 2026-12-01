# 玉桂狗 · Codex 桌面宠物

选中 **Cinnamoroll** 后，一只白色长耳小狗就能陪你待在桌面上。它站着时会轻轻眨眼，跑起来时两只耳朵向后飘，起跳时则会先趴低，再把耳朵扬起来。

| 待机 · 眨眨眼 | 小跑 · 往右跑 | 起跳 · 耳朵飞起来 |
| :---: | :---: | :---: |
| ![正面站着的玉桂狗慢慢闭眼又睁开](preview/idle.gif) | ![玉桂狗侧身向右小跑，长耳朵随步子摆动](preview/run.gif) | ![玉桂狗压低身体，跃起后落地](preview/jump.gif) |

三段动图都取自安装包里的原始动作图，浅色底方便看清白色轮廓。安装后的宠物使用透明背景。这里的循环用于展示动作，实际大小、出现时机和播放节奏由客户端控制。

## 安装到桌面端

适用于设置里有宠物选择器、支持读取本机自定义宠物的 Codex 桌面客户端。

1. 在 GitHub 仓库首页点 **Code → Download ZIP**，解压后找到与这份 README 并列的 [cinnamoroll 文件夹](cinnamoroll/)。里面应有 `pet.json` 和 `spritesheet.webp`。
2. 打开客户端设置，找到 **自定义宠物（Custom pets）→ 打开文件夹（Open folder）**。把整个 `cinnamoroll` 文件夹复制进去。手动打开默认位置也可以，Windows 在文件资源管理器地址栏输入 `%USERPROFILE%\.codex\pets`，macOS 在访达按 **⌘⇧G** 后输入 `~/.codex/pets`。如果已有同名文件夹，先备份已有版本。
3. 回到宠物设置，点 **刷新（Refresh）**，在 **选择宠物（Pick a pet）** 中点 **Cinnamoroll**。想让它一直陪在桌面上，可在 **可见性（Visibility）** 里选 **始终显示（Always visible）**，再用 **宠物大小（Pet size）** 调整显示尺寸。

### 如果列表里没看到它

从 **打开文件夹** 进去，核对层级是否如下。常见原因是把整个 GitHub 解压目录也复制了进去，导致客户端要多进一层才能找到配置。

```text
pets/
└── cinnamoroll/
    ├── pet.json           ← 列表中的名字 Cinnamoroll 来自这里
    └── spritesheet.webp   ← 上面三段动图都来自这张图集
```

调整后再点一次 **刷新**。如果列表里已经选中了它，桌面上却看不见，检查 **可见性** 是否设成了 **按需显示（On demand）**。

## 素材来源与分享

本项目整理了安装步骤和动作预览。随包的 [pet.json](cinnamoroll/pet.json) 将素材来源标为 **codex-pets.net**，条目标识为 `cinnamoroll`。可在来源站按英文名 **Cinnamoroll** 查找。[Codex Pets 素材站](https://codex-pets.net/)

现有文件未附角色图或动作图的再分发许可。分享安装方法时可以直接提供来源站链接；如要把图集和预览动图上传到公开仓库，请先确认相应素材的授权范围。
