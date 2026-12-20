# dd-young-mods

这是个人《暗黑地牢》（Darkest Dungeon）MOD 仓库。

`.git` 仅位于仓库根目录。仓库的 `mods/` 与游戏的 `mods/` 目录结构一致，每个子目录都是一个可独立安装的 MOD，不含 `.git`。

## MOD 列表

| MOD | 简介 |
| --- | --- |
| [Party Names Compatibility](mods/Party-Names-Compatibility/README.md) | 保留仅含本体职业的官方队伍名称，移除需要 DLC 职业的队伍名称。 |
| [Scars of Defeat](mods/Scars-of-Defeat/README.md) | 任务成功时不获得任何怪癖，失败或撤退时仅按原版概率获得负面怪癖。 |

## 使用方法

1. 使用 `git clone` 克隆仓库，安装前先退出游戏。
2. 将仓库 `mods/` 下所需的 MOD 目录整体复制到游戏的 `mods/` 目录下，或在游戏的 `mods/` 下创建指向该 MOD 目录的符号链接。
3. 在模组管理器中扫描并启用该 MOD。

仓库根目录下的文件无需安装。
