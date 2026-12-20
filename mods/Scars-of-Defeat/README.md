# 唯败留痕

模组名称：`Scars of Defeat`。

本模组只调整任务结算时获得怪癖的概率。任务成功时，英雄不会获得正面或负面怪癖。任务失败或撤退时，英雄不会获得正面怪癖，获得负面怪癖的概率与原版一致。奇物互动、减压活动、英雄初始怪癖、疾病等其他来源和机制均保持不变。

`shared/scars_of_defeat.rules.json` 仅覆盖以下 6 个概率参数。

| 任务结果 | 怪癖类型 | 压力 | 参数 | 概率 |
| --- | --- | ---: | --- | ---: |
| 成功 | 负面 | 0 | `negStress0Success` | `0.0` |
| 成功 | 负面 | 100 | `negStress100Success` | `0.0` |
| 成功 | 正面 | 0 | `posStress0Success` | `0.0` |
| 成功 | 正面 | 100 | `posStress100Success` | `0.0` |
| 失败或撤退 | 正面 | 0 | `posStress0Failure` | `0.0` |
| 失败或撤退 | 正面 | 100 | `posStress100Failure` | `0.0` |

为沿用失败或撤退时获得负面怪癖的原版概率，模组不覆盖 `negStress0Failure` 和 `negStress100Failure`。

## 兼容性

模组通过独立的 `shared/scars_of_defeat.rules.json` 增量覆盖本体及各难度模式 `rules.json` 中的上述参数，无需替换完整规则文件。

本模组可替代 Steam 创意工坊模组 `1277262669`（*No Negative Quirk On Quest Success*）。如果已启用该模组，请先将其停用。

## 预览图标

`preview_icon.png` 为 512×512 PNG，通过 `project.xml` 的 `PreviewIconFile` 引用并列入 `modfiles.txt`。图标由内置 `image_gen` 生成，采用木刻风格。炭黑底色上，一道深红色伤痕斜贯象牙白的鸢形盾。[完整生成提示词](preview_icon.prompt.txt)随模组保存。

## 安装与回滚

退出游戏后，将整个 `Scars-of-Defeat/` 目录复制到游戏的 `mods/` 目录下，或在该目录下创建指向 `Scars-of-Defeat/` 的符号链接。在模组管理器中扫描模组，确认已停用工坊模组 `1277262669` 后，启用 `Scars of Defeat`。

停用 `Scars of Defeat` 即可恢复原版任务结算规则。
