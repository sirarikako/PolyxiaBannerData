# 公告识别与卡池数据状态一览

本报告由独立只读程序根据仓库已保存的结构化 JSON 自动生成，不抓取公告、不执行 OCR、不修改候选或 V1。

✅ 表示当前仓库有对应解析结果；— 表示未见保存的结构化记录（不等于官方未发布公告）。
数字可以点击查看对应 JSON 或目录；候选是组装结果，V1 是正式数据。

同版本按期展示，尚未匹配期数的公告标记为待归期；历史版本缺少阶段记录不自动报错。

## V1 数据完整性检查

仅检查当前正式 V1 的待补字段，不代表发布失败；候选及公告的中间空值不计入。统计按欠缺项出现次数计，同一物品在不同卡池缺失时分别记录。

| 游戏 | 检查卡池数 | 欠缺卡池数 | 欠缺项数 |
| --- | ---: | ---: | ---: |
| 原神 | 313 | 0 | 0 |
| 星铁 | 308 | 6 | 10 |

| 欠缺字段 | 原神 | 星铁 |
| --- | ---: | ---: |
| `itemId` | 0 | 4 |
| `gachaTypes.raw` | 0 | 0 |
| `gachaTypes.uigf` | 0 | 0 |
| `gachaIds` | 不适用 | 6 |
| `featured.fiveStar` | 0 | 0 |
| `featured.fourStar` | 0 | 0 |
| `gameVersion` | 0 | 0 |
| `phase` | 0 | 0 |
| `regions` | 0 | 0 |
| `regions.startAt` | 0 | 0 |
| `regions.endAt` | 0 | 0 |
| `variant` | 0 | 不适用 |
| `fatePointLimit` | 0 | 不适用 |

### 欠缺明细

| 游戏 | 版本 | 期 | 卡池 ID | 卡池名称 | 欠缺字段及详情 |
| --- | --- | --- | --- | --- | --- |
| 星铁 | 4.8 | 1 | [hsr-000293](../public/v1/starrail.json) | 晴音和鸣 | `gachaIds`：未取得完整官方卡池 ID |
| 星铁 | 4.8 | 1 | [hsr-000294](../public/v1/starrail.json) | 深海勿扰 | `gachaIds`：未取得完整官方卡池 ID；`itemId`：五星：艾莲 |
| 星铁 | 4.8 | 1 | [hsr-000295](../public/v1/starrail.json) | 芳华绝耀 | `gachaIds`：未取得完整官方卡池 ID；`itemId`：五星：耀嘉音 |
| 星铁 | 4.8 | 1 | [hsr-000296](../public/v1/starrail.json) | 流光定影•闪亮如她 | `gachaIds`：未取得完整官方卡池 ID；`itemId`：五星：闪亮如她 |
| 星铁 | 4.8 | 1 | [hsr-000297](../public/v1/starrail.json) | 流光定影•雨天请勿排班 | `gachaIds`：未取得完整官方卡池 ID；`itemId`：五星：雨天请勿排班 |
| 星铁 | 4.8 | 1 | [hsr-000298](../public/v1/starrail.json) | 溯回忆象•你将起身歌唱 | `gachaIds`：未取得完整官方卡池 ID |

常驻、新手池不检查版本和期数；常驻、新手及长期联动池允许结束时间为空；无固定 UP 的空数组、命定值 0、可选图片与未核实翻译不视为欠缺。

## 原神

| 版本 | 期 | 版本更新公告 | 卡池预告 | 角色池公告 | 武器/光锥公告 | 候选 | V1 | 提示 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 7.3 | 1 | ✅ [已解析](../data/derived/genshin/version-updates/version-update_zh-CN_7.3.json) | ✅ [1篇](../data/derived/genshin/wish-previews/wish-preview_zh-CN_7.3-phase-1.json) · 角2/武2 | ✅ [2篇](../data/derived/genshin/wish-notices) · 安娜丝塔夏、达妮卡 | ✅ [1篇](../data/derived/genshin/wish-notices/wish-notice_zh-CN_80247768.json) · 春潮、银昼 | ✅ [3池](../data/derived/genshin/v1-candidates) | ✅ [3池](../public/v1/genshin.json) | — |
| 7.2 | 2 | ✅ [已解析](../data/derived/genshin/version-updates/version-update_zh-CN_7.2.json) | ✅ [1篇](../data/derived/genshin/wish-previews/wish-preview_zh-CN_7.2-phase-2.json) · 角2/武2 | ✅ [2篇](../data/derived/genshin/wish-notices) · 兹白、莉奈娅 | ✅ [1篇](../data/derived/genshin/wish-notices/wish-notice_zh-CN_79660853.json) · 朏魄含光、霜结的誓金枝 | ✅ [4池](../data/derived/genshin/v1-candidates) | ✅ [4池](../public/v1/genshin.json) | — |
| 7.2 | 1 | ✅ [已解析](../data/derived/genshin/version-updates/version-update_zh-CN_7.2.json) | ✅ [1篇](../data/derived/genshin/wish-previews/wish-preview_zh-CN_7.2-phase-1.json) · 角2/武2 | ✅ [2篇](../data/derived/genshin/wish-notices) · 米提亚、芙宁娜 | ✅ [1篇](../data/derived/genshin/wish-notices/wish-notice_zh-CN_79287289.json) · 秘星典谕、静水流涌之辉 | ✅ [3池](../data/derived/genshin/v1-candidates) | ✅ [3池](../public/v1/genshin.json) | — |
| 7.1 | 2 | ✅ [已解析](../data/derived/genshin/version-updates/version-update_zh-CN_7.1.json) | ✅ [1篇](../data/derived/genshin/wish-previews/wish-preview_zh-CN_7.1-phase-2.json) · 角2/武2 | ✅ [2篇](../data/derived/genshin/wish-notices) · 丝柯克、爱可菲 | ✅ [1篇](../data/derived/genshin/wish-notices/wish-notice_zh-CN_78782593.json) · 苍耀、香韵奏者 | ✅ [3池](../data/derived/genshin/v1-candidates) | ✅ [3池](../public/v1/genshin.json) | — |
| 7.1 | 1 | ✅ [已解析](../data/derived/genshin/version-updates/version-update_zh-CN_7.1.json) | ✅ [1篇](../data/derived/genshin/wish-previews/wish-preview_zh-CN_7.1-phase-1.json) · 角2/武2 | ✅ [2篇](../data/derived/genshin/wish-notices) · 沃雅妮莎、薇斯纳 | ✅ [1篇](../data/derived/genshin/wish-notices/wish-notice_zh-CN_78299708.json) · 漩流颂歌、蝶变 | ✅ [3池](../data/derived/genshin/v1-candidates) | ✅ [3池](../public/v1/genshin.json) | — |
| 7.0 | 2 | ✅ [已解析](../data/derived/genshin/version-updates/version-update_zh-CN_7.0.json) | ✅ [1篇](../data/derived/genshin/wish-previews/wish-preview_zh-CN_7.0-phase-2.json) · 角2/武2 | ✅ [2篇](../data/derived/genshin/wish-notices) · 伊涅芙、菲林斯 | ✅ [1篇](../data/derived/genshin/wish-notices/wish-notice_zh-CN_77797178.json) · 支离轮光、血染荒城 | ✅ [3池](../data/derived/genshin/v1-candidates) | ✅ [3池](../public/v1/genshin.json) | — |
| 7.0 | 1 | ✅ [已解析](../data/derived/genshin/version-updates/version-update_zh-CN_7.0.json) | ✅ [1篇](../data/derived/genshin/wish-previews/wish-preview_zh-CN_7.0-phase-1.json) · 角2/武2 | ✅ [2篇](../data/derived/genshin/wish-notices) · 奥黛塔、阿蕾奇诺 | ✅ [1篇](../data/derived/genshin/wish-notices/wish-notice_zh-CN_77322275.json) · 白湖冬羽、赤月之形 | ✅ [3池](../data/derived/genshin/v1-candidates) | ✅ [3池](../public/v1/genshin.json) | — |
| 月之八 | 2 | ✅ [已解析](../data/derived/genshin/version-updates/version-update_zh-CN_%E6%9C%88%E4%B9%8B%E5%85%AB.json) | ✅ [1篇](../data/derived/genshin/wish-previews/wish-preview_zh-CN_%E6%9C%88%E4%B9%8B%E5%85%AB-phase-2.json) · 角2/武2 | ✅ [2篇](../data/derived/genshin/wish-notices) · 哥伦比娅、雷电将军 | ✅ [1篇](../data/derived/genshin/wish-notices/wish-notice_zh-CN_76723985.json) · 帷间夜曲、薙草之稻光 | ✅ [3池](../data/derived/genshin/v1-candidates) | ✅ [3池](../public/v1/genshin.json) | — |
| 月之八 | 1 | ✅ [已解析](../data/derived/genshin/version-updates/version-update_zh-CN_%E6%9C%88%E4%B9%8B%E5%85%AB.json) | ✅ [1篇](../data/derived/genshin/wish-previews/wish-preview_zh-CN_%E6%9C%88%E4%B9%8B%E5%85%AB-phase-1.json) · 角2/武2 | ✅ [2篇](../data/derived/genshin/wish-notices) · 桑多涅、茜特菈莉 | ✅ [1篇](../data/derived/genshin/wish-notices/wish-notice_zh-CN_76308874.json) · 祭星者之望、超越之匙 | ✅ [4池](../data/derived/genshin/v1-candidates) | ✅ [4池](../public/v1/genshin.json) | — |
| 月之七 | 2 | ✅ [已解析](../data/derived/genshin/version-updates/version-update_zh-CN_%E6%9C%88%E4%B9%8B%E4%B8%83.json) | ✅ [1篇](../data/derived/genshin/wish-previews/wish-preview_zh-CN_%E6%9C%88%E4%B9%8B%E4%B8%83-phase-2.json) · 角2/武2 | ✅ [2篇](../data/derived/genshin/wish-notices) · 洛恩、玛薇卡 | ✅ [1篇](../data/derived/genshin/wish-notices/wish-notice_zh-CN_75781477.json) · 灾悔、焚曜千阳 | ✅ [3池](../data/derived/genshin/v1-candidates) | ✅ [3池](../public/v1/genshin.json) | — |
| 月之七 | 1 | ✅ [已解析](../data/derived/genshin/version-updates/version-update_zh-CN_%E6%9C%88%E4%B9%8B%E4%B8%83.json) | ✅ [1篇](../data/derived/genshin/wish-previews/wish-preview_zh-CN_%E6%9C%88%E4%B9%8B%E4%B8%83-phase-1.json) · 角2/武2 | ✅ [2篇](../data/derived/genshin/wish-notices) · 尼可、杜林 | ✅ [1篇](../data/derived/genshin/wish-notices/wish-notice_zh-CN_75443624.json) · 尘光七谕、黑蚀 | ✅ [3池](../data/derived/genshin/v1-candidates) | ✅ [3池](../public/v1/genshin.json) | — |
| 月之六 | 2 | ✅ [已解析](../data/derived/genshin/version-updates/version-update_zh-CN_%E6%9C%88%E4%B9%8B%E5%85%AD.json) | ✅ [1篇](../data/derived/genshin/wish-previews/wish-preview_zh-CN_%E6%9C%88%E4%B9%8B%E5%85%AD-phase-2.json) · 角2/武2 | — | — | — | ✅ [4池](../public/v1/genshin.json) | — |
| 月之六 | 1 | ✅ [已解析](../data/derived/genshin/version-updates/version-update_zh-CN_%E6%9C%88%E4%B9%8B%E5%85%AD.json) | ✅ [1篇](../data/derived/genshin/wish-previews/wish-preview_zh-CN_%E6%9C%88%E4%B9%8B%E5%85%AD-phase-1.json) · 角2/武2 | ✅ [2篇](../data/derived/genshin/wish-notices) · 恰斯卡、莉奈娅 | ✅ [1篇](../data/derived/genshin/wish-notices/wish-notice_zh-CN_74412299.json) · 星鹫赤羽、霜结的誓金枝 | ✅ [3池](../data/derived/genshin/v1-candidates) | ✅ [3池](../public/v1/genshin.json) | — |
| 月之五 | 2 | ✅ [已解析](../data/derived/genshin/version-updates/version-update_zh-CN_%E6%9C%88%E4%B9%8B%E4%BA%94.json) | ✅ [1篇](../data/derived/genshin/wish-previews/wish-preview_zh-CN_%E6%9C%88%E4%B9%8B%E4%BA%94-phase-2.json) · 角2/武2 | ✅ [2篇](../data/derived/genshin/wish-notices) · 丝柯克、爱可菲 | ✅ [1篇](../data/derived/genshin/wish-notices/wish-notice_zh-CN_73885911.json) · 苍耀、香韵奏者 | ✅ [3池](../data/derived/genshin/v1-candidates) | ✅ [3池](../public/v1/genshin.json) | — |
| 月之五 | 1 | ✅ [已解析](../data/derived/genshin/version-updates/version-update_zh-CN_%E6%9C%88%E4%B9%8B%E4%BA%94.json) | ✅ [1篇](../data/derived/genshin/wish-previews/wish-preview_zh-CN_%E6%9C%88%E4%B9%8B%E4%BA%94-phase-1.json) · 角2/武2 | ✅ [2篇](../data/derived/genshin/wish-notices) · 法尔伽、菲林斯 | ✅ [1篇](../data/derived/genshin/wish-notices/wish-notice_zh-CN_73475918.json) · 狼的武功歌、血染荒城 | ✅ [4池](../data/derived/genshin/v1-candidates) | ✅ [4池](../public/v1/genshin.json) | — |
| 月之四 | 2 | ✅ [已解析](../data/derived/genshin/version-updates/version-update_zh-CN_%E6%9C%88%E4%B9%8B%E5%9B%9B.json) | ✅ [1篇](../data/derived/genshin/wish-previews/wish-preview_zh-CN_%E6%9C%88%E4%B9%8B%E5%9B%9B-phase-2.json) · 角2/武2 | ✅ [2篇](../data/derived/genshin/wish-notices) · 兹白、那维莱特 | ✅ [1篇](../data/derived/genshin/wish-notices/wish-notice_zh-CN_72261667.json) · 万世流涌大典、朏魄含光 | ✅ [3池](../data/derived/genshin/v1-candidates) | ✅ [3池](../public/v1/genshin.json) | — |
| 月之四 | 1 | ✅ [已解析](../data/derived/genshin/version-updates/version-update_zh-CN_%E6%9C%88%E4%B9%8B%E5%9B%9B.json) | ✅ [1篇](../data/derived/genshin/wish-previews/wish-preview_zh-CN_%E6%9C%88%E4%B9%8B%E5%9B%9B-phase-1.json) · 角2/武2 | ✅ [2篇](../data/derived/genshin/wish-notices) · 伊涅芙、哥伦比娅 | ✅ [1篇](../data/derived/genshin/wish-notices/wish-notice_zh-CN_72261670.json) · 帷间夜曲、支离轮光 | ✅ [3池](../data/derived/genshin/v1-candidates) | ✅ [3池](../public/v1/genshin.json) | — |
| 月之三 | 2 | ✅ [已解析](../data/derived/genshin/version-updates/version-update_zh-CN_%E6%9C%88%E4%B9%8B%E4%B8%89.json) | ✅ [1篇](../data/derived/genshin/wish-previews/wish-preview_zh-CN_%E6%9C%88%E4%B9%8B%E4%B8%89-phase-2.json) · 角2/武2 | ✅ [2篇](../data/derived/genshin/wish-notices) · 希诺宁、瓦雷莎 | ✅ [1篇](../data/derived/genshin/wish-notices/wish-notice_zh-CN_71557457.json) · 岩峰巡歌、溢彩心念 | ✅ [3池](../data/derived/genshin/v1-candidates) | ✅ [3池](../public/v1/genshin.json) | — |
| 月之三 | 1 | ✅ [已解析](../data/derived/genshin/version-updates/version-update_zh-CN_%E6%9C%88%E4%B9%8B%E4%B8%89.json) | ✅ [1篇](../data/derived/genshin/wish-previews/wish-preview_zh-CN_%E6%9C%88%E4%B9%8B%E4%B8%89-phase-1.json) · 角2/武2 | ✅ [2篇](../data/derived/genshin/wish-notices) · 杜林、温迪 | ✅ [1篇](../data/derived/genshin/wish-notices/wish-notice_zh-CN_71075615.json) · 黎明破晓之史、黑蚀 | ✅ [3池](../data/derived/genshin/v1-candidates) | ✅ [3池](../public/v1/genshin.json) | — |

<details><summary>展开历史版本（另 45 个版本）</summary>

| 版本 | 期 | 版本更新公告 | 卡池预告 | 角色池公告 | 武器/光锥公告 | 候选 | V1 | 提示 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 月之二 | 2 | ✅ [已解析](../data/derived/genshin/version-updates/version-update_zh-CN_%E6%9C%88%E4%B9%8B%E4%BA%8C.json) | ✅ [1篇](../data/derived/genshin/wish-previews/wish-preview_zh-CN_%E6%9C%88%E4%B9%8B%E4%BA%8C-phase-2.json) · 角2/武2 | ✅ [2篇](../data/derived/genshin/wish-notices) · 钟离、阿蕾奇诺 | ✅ [1篇](../data/derived/genshin/wish-notices/wish-notice_zh-CN_70352228.json) · 贯虹之槊、赤月之形 | ✅ [3池](../data/derived/genshin/v1-candidates) | ✅ [3池](../public/v1/genshin.json) | — |
| 月之二 | 1 | ✅ [已解析](../data/derived/genshin/version-updates/version-update_zh-CN_%E6%9C%88%E4%B9%8B%E4%BA%8C.json) | ✅ [1篇](../data/derived/genshin/wish-previews/wish-preview_zh-CN_%E6%9C%88%E4%B9%8B%E4%BA%8C-phase-1.json) · 角2/武2 | ✅ [2篇](../data/derived/genshin/wish-notices) · 奈芙尔、芙宁娜 | ✅ [1篇](../data/derived/genshin/wish-notices/wish-notice_zh-CN_69786055.json) · 真语秘匣、静水流涌之辉 | ✅ [3池](../data/derived/genshin/v1-candidates) | ✅ [3池](../public/v1/genshin.json) | — |
| 月之一 | 2 | ✅ [已解析](../data/derived/genshin/version-updates/version-update_zh-CN_%E6%9C%88%E4%B9%8B%E4%B8%80.json) | — | ✅ [2篇](../data/derived/genshin/wish-notices) · 夜兰、菲林斯 | ✅ [1篇](../data/derived/genshin/wish-notices/wish-notice_zh-CN_68917812.json) · 若水、血染荒城 | — | ✅ [3池](../public/v1/genshin.json) | — |
| 月之一 | 1 | ✅ [已解析](../data/derived/genshin/version-updates/version-update_zh-CN_%E6%9C%88%E4%B9%8B%E4%B8%80.json) | — | ✅ [2篇](../data/derived/genshin/wish-notices) · 纳西妲、菈乌玛 | ✅ [1篇](../data/derived/genshin/wish-notices/wish-notice_zh-CN_68312651.json) · 千夜浮梦、纺夜天镜 | — | ✅ [4池](../public/v1/genshin.json) | — |
| 5.8 | 2 | — | — | — | — | — | ✅ [3池](../public/v1/genshin.json) | — |
| 5.8 | 1 | — | — | — | — | — | ✅ [3池](../public/v1/genshin.json) | — |
| 5.7 | 2 | — | — | — | — | — | ✅ [3池](../public/v1/genshin.json) | — |
| 5.7 | 1 | — | — | — | — | — | ✅ [3池](../public/v1/genshin.json) | — |
| 5.6 | 2 | — | — | — | — | — | ✅ [4池](../public/v1/genshin.json) | — |
| 5.6 | 1 | — | — | — | — | — | ✅ [3池](../public/v1/genshin.json) | — |
| 5.5 | 2 | — | — | — | — | — | ✅ [3池](../public/v1/genshin.json) | — |
| 5.5 | 1 | — | — | — | — | — | ✅ [3池](../public/v1/genshin.json) | — |
| 5.4 | 2 | — | — | — | — | — | ✅ [3池](../public/v1/genshin.json) | — |
| 5.4 | 1 | — | — | — | — | — | ✅ [3池](../public/v1/genshin.json) | — |
| 5.3 | 2 | — | — | — | — | — | ✅ [4池](../public/v1/genshin.json) | — |
| 5.3 | 1 | — | — | — | — | — | ✅ [3池](../public/v1/genshin.json) | — |
| 5.2 | 2 | — | — | — | — | — | ✅ [3池](../public/v1/genshin.json) | — |
| 5.2 | 1 | — | — | — | — | — | ✅ [3池](../public/v1/genshin.json) | — |
| 5.1 | 2 | — | — | — | — | — | ✅ [3池](../public/v1/genshin.json) | — |
| 5.1 | 1 | — | — | — | — | — | ✅ [3池](../public/v1/genshin.json) | — |
| 5.0 | 2 | — | — | — | — | — | ✅ [3池](../public/v1/genshin.json) | — |
| 5.0 | 1 | — | — | — | — | — | ✅ [3池](../public/v1/genshin.json) | — |
| 4.8 | 2 | — | — | — | — | — | ✅ [3池](../public/v1/genshin.json) | — |
| 4.8 | 1 | — | — | — | — | — | ✅ [3池](../public/v1/genshin.json) | — |
| 4.7 | 2 | — | — | — | — | — | ✅ [3池](../public/v1/genshin.json) | — |
| 4.7 | 1 | — | — | — | — | — | ✅ [3池](../public/v1/genshin.json) | — |
| 4.6 | 2 | — | — | — | — | — | ✅ [3池](../public/v1/genshin.json) | — |
| 4.6 | 1 | — | — | — | — | — | ✅ [3池](../public/v1/genshin.json) | — |
| 4.5 | 2 | — | — | — | — | — | ✅ [3池](../public/v1/genshin.json) | — |
| 4.5 | 1 | — | — | — | — | — | ✅ [4池](../public/v1/genshin.json) | — |
| 4.4 | 2 | — | — | — | — | — | ✅ [3池](../public/v1/genshin.json) | — |
| 4.4 | 1 | — | — | — | — | — | ✅ [3池](../public/v1/genshin.json) | — |
| 4.3 | 2 | — | — | — | — | — | ✅ [3池](../public/v1/genshin.json) | — |
| 4.3 | 1 | — | — | — | — | — | ✅ [3池](../public/v1/genshin.json) | — |
| 4.2 | 2 | — | — | — | — | — | ✅ [3池](../public/v1/genshin.json) | — |
| 4.2 | 1 | — | — | — | — | — | ✅ [3池](../public/v1/genshin.json) | — |
| 4.1 | 2 | — | — | — | — | — | ✅ [3池](../public/v1/genshin.json) | — |
| 4.1 | 1 | — | — | — | — | — | ✅ [3池](../public/v1/genshin.json) | — |
| 4.0 | 2 | — | — | — | — | — | ✅ [3池](../public/v1/genshin.json) | — |
| 4.0 | 1 | — | — | — | — | — | ✅ [3池](../public/v1/genshin.json) | — |
| 3.8 | 2 | — | — | — | — | — | ✅ [3池](../public/v1/genshin.json) | — |
| 3.8 | 1 | — | — | — | — | — | ✅ [3池](../public/v1/genshin.json) | — |
| 3.7 | 2 | — | — | — | — | — | ✅ [3池](../public/v1/genshin.json) | — |
| 3.7 | 1 | — | — | — | — | — | ✅ [3池](../public/v1/genshin.json) | — |
| 3.6 | 2 | — | — | — | — | — | ✅ [3池](../public/v1/genshin.json) | — |
| 3.6 | 1 | — | — | — | — | — | ✅ [3池](../public/v1/genshin.json) | — |
| 3.5 | 2 | — | — | — | — | — | ✅ [3池](../public/v1/genshin.json) | — |
| 3.5 | 1 | — | — | — | — | — | ✅ [3池](../public/v1/genshin.json) | — |
| 3.4 | 2 | — | — | — | — | — | ✅ [3池](../public/v1/genshin.json) | — |
| 3.4 | 1 | — | — | — | — | — | ✅ [3池](../public/v1/genshin.json) | — |
| 3.3 | 2 | — | — | — | — | — | ✅ [3池](../public/v1/genshin.json) | — |
| 3.3 | 1 | — | — | — | — | — | ✅ [3池](../public/v1/genshin.json) | — |
| 3.2 | 2 | — | — | — | — | — | ✅ [3池](../public/v1/genshin.json) | — |
| 3.2 | 1 | — | — | — | — | — | ✅ [3池](../public/v1/genshin.json) | — |
| 3.1 | 2 | — | — | — | — | — | ✅ [3池](../public/v1/genshin.json) | — |
| 3.1 | 1 | — | — | — | — | — | ✅ [3池](../public/v1/genshin.json) | — |
| 3.0 | 2 | — | — | — | — | — | ✅ [3池](../public/v1/genshin.json) | — |
| 3.0 | 1 | — | — | — | — | — | ✅ [3池](../public/v1/genshin.json) | — |
| 2.8 | 2 | — | — | — | — | — | ✅ [2池](../public/v1/genshin.json) | — |
| 2.8 | 1 | — | — | — | — | — | ✅ [3池](../public/v1/genshin.json) | — |
| 2.7 | 2 | — | — | — | — | — | ✅ [2池](../public/v1/genshin.json) | — |
| 2.7 | 1 | — | — | — | — | — | ✅ [3池](../public/v1/genshin.json) | — |
| 2.6 | 2 | — | — | — | — | — | ✅ [2池](../public/v1/genshin.json) | — |
| 2.6 | 1 | — | — | — | — | — | ✅ [3池](../public/v1/genshin.json) | — |
| 2.5 | 2 | — | — | — | — | — | ✅ [3池](../public/v1/genshin.json) | — |
| 2.5 | 1 | — | — | — | — | — | ✅ [2池](../public/v1/genshin.json) | — |
| 2.4 | 2 | — | — | — | — | — | ✅ [3池](../public/v1/genshin.json) | — |
| 2.4 | 1 | — | — | — | — | — | ✅ [3池](../public/v1/genshin.json) | — |
| 2.3 | 2 | — | — | — | — | — | ✅ [2池](../public/v1/genshin.json) | — |
| 2.3 | 1 | — | — | — | — | — | ✅ [3池](../public/v1/genshin.json) | — |
| 2.2 | 2 | — | — | — | — | — | ✅ [2池](../public/v1/genshin.json) | — |
| 2.2 | 1 | — | — | — | — | — | ✅ [2池](../public/v1/genshin.json) | — |
| 2.1 | 2 | — | — | — | — | — | ✅ [2池](../public/v1/genshin.json) | — |
| 2.1 | 1 | — | — | — | — | — | ✅ [2池](../public/v1/genshin.json) | — |
| 2.0 | 2 | — | — | — | — | — | ✅ [2池](../public/v1/genshin.json) | — |
| 2.0 | 1 | — | — | — | — | — | ✅ [2池](../public/v1/genshin.json) | — |
| 1.6 | 2 | — | — | — | — | — | ✅ [2池](../public/v1/genshin.json) | — |
| 1.6 | 1 | — | — | — | — | — | ✅ [2池](../public/v1/genshin.json) | — |
| 1.5 | 2 | — | — | — | — | — | ✅ [2池](../public/v1/genshin.json) | — |
| 1.5 | 1 | — | — | — | — | — | ✅ [2池](../public/v1/genshin.json) | — |
| 1.4 | 2 | — | — | — | — | — | ✅ [2池](../public/v1/genshin.json) | — |
| 1.4 | 1 | — | — | — | — | — | ✅ [2池](../public/v1/genshin.json) | — |
| 1.3 | 3 | — | — | — | — | — | ✅ [1池](../public/v1/genshin.json) | — |
| 1.3 | 2 | — | — | — | — | — | ✅ [2池](../public/v1/genshin.json) | — |
| 1.3 | 1 | — | — | — | — | — | ✅ [2池](../public/v1/genshin.json) | — |
| 1.2 | 2 | — | — | — | — | — | ✅ [2池](../public/v1/genshin.json) | — |
| 1.2 | 1 | — | — | — | — | — | ✅ [2池](../public/v1/genshin.json) | — |
| 1.1 | 2 | — | — | — | — | — | ✅ [2池](../public/v1/genshin.json) | — |
| 1.1 | 1 | — | — | — | — | — | ✅ [2池](../public/v1/genshin.json) | — |
| 1.0 | 2 | — | — | — | — | — | ✅ [2池](../public/v1/genshin.json) | — |
| 1.0 | 1 | — | — | — | — | — | ✅ [2池](../public/v1/genshin.json) | — |
| 1.0 | 待归期 | — | — | — | — | — | ✅ [2池](../public/v1/genshin.json) | — |

</details>

## 星铁

| 版本 | 期 | 版本更新公告 | 卡池预告 | 角色池公告 | 武器/光锥公告 | 候选 | V1 | 提示 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 4.8 | 1 | — | 不适用 | ✅ [1篇](../data/derived/starrail/warp-notices/warp-notice_zh-CN_80452264.json) · 知更鸟•晴歌、耀嘉音、艾莲 · 3池 | ✅ [1篇](../data/derived/starrail/warp-notices/warp-notice_zh-CN_80452264.json) · 你将起身歌唱、闪亮如她、雨天请勿排班 · 3池 | ✅ [6池](../data/derived/starrail/v1-readiness/v1-readiness_zh-CN.json) | ✅ [6池](../public/v1/starrail.json) | — |
| 4.7 | 2 | — | 不适用 | ✅ [1篇](../data/derived/starrail/warp-notices/warp-notice_zh-CN_79878794.json) · 丹恒•饮月、景元、黄泉 · 3池 | ✅ [1篇](../data/derived/starrail/warp-notices/warp-notice_zh-CN_79878794.json) · 拂晓之前、比阳光更明亮的、行于流逝的岸 · 3池 | ✅ [6池](../data/derived/starrail/v1-readiness/v1-readiness_zh-CN.json) | ✅ [6池](../public/v1/starrail.json) | — |
| 4.7 | 1 | — | 不适用 | ✅ [2篇](../data/derived/starrail/warp-notices) · 星神★阿哈、火花、爻光 等4个 · 5池 | ✅ [2篇](../data/derived/starrail/warp-notices) · 当她决定看见、当第一声『阿哈』响起、欢迎来到银河城 等4个 · 5池 | ✅ [10池](../data/derived/starrail/v1-readiness/v1-readiness_zh-CN.json) | ✅ [8池](../public/v1/starrail.json) | — |
| 4.6 | 2 | — | 不适用 | ✅ [1篇](../data/derived/starrail/warp-notices/warp-notice_zh-CN_79023863.json) · 千冶•刃 · 1池 | ✅ [1篇](../data/derived/starrail/warp-notices/warp-notice_zh-CN_79023863.json) · 灼尽炼狱的新骸 · 1池 | ✅ [2池](../data/derived/starrail/v1-readiness/v1-readiness_zh-CN.json) | ✅ [2池](../public/v1/starrail.json) | — |
| 4.6 | 1 | — | 不适用 | ✅ [1篇](../data/derived/starrail/warp-notices/warp-notice_zh-CN_79023863.json) · 真珠 · 1池 | ✅ [1篇](../data/derived/starrail/warp-notices/warp-notice_zh-CN_79023863.json) · 献给明日的色彩 · 1池 | ✅ [2池](../data/derived/starrail/v1-readiness/v1-readiness_zh-CN.json) | ✅ [4池](../public/v1/starrail.json) | — |
| 4.5 | 2 | — | 不适用 | — | — | — | ✅ [4池](../public/v1/starrail.json) | — |
| 4.5 | 1 | — | 不适用 | — | — | — | ✅ [4池](../public/v1/starrail.json) | — |
| 4.4 | 2 | — | 不适用 | — | — | — | ✅ [6池](../public/v1/starrail.json) | — |
| 4.4 | 1 | — | 不适用 | — | — | — | ✅ [12池](../public/v1/starrail.json) | — |
| 4.3 | 2 | — | 不适用 | — | — | — | ✅ [4池](../public/v1/starrail.json) | — |
| 4.3 | 1 | — | 不适用 | — | — | — | ✅ [4池](../public/v1/starrail.json) | — |
| 4.2 | 2 | — | 不适用 | — | — | — | ✅ [8池](../public/v1/starrail.json) | — |
| 4.2 | 1 | — | 不适用 | — | — | — | ✅ [8池](../public/v1/starrail.json) | — |
| 4.1 | 2 | — | 不适用 | — | — | — | ✅ [2池](../public/v1/starrail.json) | — |
| 4.1 | 1 | — | 不适用 | — | — | — | ✅ [4池](../public/v1/starrail.json) | — |
| 4.0 | 2 | — | 不适用 | — | — | — | ✅ [8池](../public/v1/starrail.json) | — |
| 4.0 | 1 | — | 不适用 | — | — | — | ✅ [8池](../public/v1/starrail.json) | — |
| 3.8 | 3 | — | 不适用 | — | — | — | ✅ [4池](../public/v1/starrail.json) | — |
| 3.8 | 2 | — | 不适用 | — | — | — | ✅ [4池](../public/v1/starrail.json) | — |
| 3.8 | 1 | — | 不适用 | — | — | — | ✅ [4池](../public/v1/starrail.json) | — |

<details><summary>展开历史版本（另 23 个版本）</summary>

| 版本 | 期 | 版本更新公告 | 卡池预告 | 角色池公告 | 武器/光锥公告 | 候选 | V1 | 提示 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 3.7 | 2 | — | 不适用 | — | — | — | ✅ [6池](../public/v1/starrail.json) | — |
| 3.7 | 1 | — | 不适用 | — | — | — | ✅ [8池](../public/v1/starrail.json) | — |
| 3.6 | 2 | — | 不适用 | — | — | — | ✅ [4池](../public/v1/starrail.json) | — |
| 3.6 | 1 | — | 不适用 | — | — | — | ✅ [4池](../public/v1/starrail.json) | — |
| 3.5 | 2 | — | 不适用 | — | — | — | ✅ [4池](../public/v1/starrail.json) | — |
| 3.5 | 1 | — | 不适用 | — | — | — | ✅ [4池](../public/v1/starrail.json) | — |
| 3.4 | 2 | — | 不适用 | — | — | — | ✅ [6池](../public/v1/starrail.json) | — |
| 3.4 | 1 | — | 不适用 | — | — | — | ✅ [12池](../public/v1/starrail.json) | — |
| 3.3 | 2 | — | 不适用 | — | — | — | ✅ [4池](../public/v1/starrail.json) | — |
| 3.3 | 1 | — | 不适用 | — | — | — | ✅ [4池](../public/v1/starrail.json) | — |
| 3.2 | 2 | — | 不适用 | — | — | — | ✅ [4池](../public/v1/starrail.json) | — |
| 3.2 | 1 | — | 不适用 | — | — | — | ✅ [8池](../public/v1/starrail.json) | — |
| 3.1 | 2 | — | 不适用 | — | — | — | ✅ [4池](../public/v1/starrail.json) | — |
| 3.1 | 1 | — | 不适用 | — | — | — | ✅ [4池](../public/v1/starrail.json) | — |
| 3.0 | 2 | — | 不适用 | — | — | — | ✅ [8池](../public/v1/starrail.json) | — |
| 3.0 | 1 | — | 不适用 | — | — | — | ✅ [8池](../public/v1/starrail.json) | — |
| 2.7 | 2 | — | 不适用 | — | — | — | ✅ [4池](../public/v1/starrail.json) | — |
| 2.7 | 1 | — | 不适用 | — | — | — | ✅ [4池](../public/v1/starrail.json) | — |
| 2.6 | 2 | — | 不适用 | — | — | — | ✅ [4池](../public/v1/starrail.json) | — |
| 2.6 | 1 | — | 不适用 | — | — | — | ✅ [4池](../public/v1/starrail.json) | — |
| 2.5 | 2 | — | 不适用 | — | — | — | ✅ [4池](../public/v1/starrail.json) | — |
| 2.5 | 1 | — | 不适用 | — | — | — | ✅ [8池](../public/v1/starrail.json) | — |
| 2.4 | 2 | — | 不适用 | — | — | — | ✅ [4池](../public/v1/starrail.json) | — |
| 2.4 | 1 | — | 不适用 | — | — | — | ✅ [4池](../public/v1/starrail.json) | — |
| 2.3 | 2 | — | 不适用 | — | — | — | ✅ [4池](../public/v1/starrail.json) | — |
| 2.3 | 1 | — | 不适用 | — | — | — | ✅ [4池](../public/v1/starrail.json) | — |
| 2.2 | 2 | — | 不适用 | — | — | — | ✅ [4池](../public/v1/starrail.json) | — |
| 2.2 | 1 | — | 不适用 | — | — | — | ✅ [4池](../public/v1/starrail.json) | — |
| 2.1 | 2 | — | 不适用 | — | — | — | ✅ [4池](../public/v1/starrail.json) | — |
| 2.1 | 1 | — | 不适用 | — | — | — | ✅ [4池](../public/v1/starrail.json) | — |
| 2.0 | 2 | — | 不适用 | — | — | — | ✅ [4池](../public/v1/starrail.json) | — |
| 2.0 | 1 | — | 不适用 | — | — | — | ✅ [4池](../public/v1/starrail.json) | — |
| 1.6 | 2 | — | 不适用 | — | — | — | ✅ [4池](../public/v1/starrail.json) | — |
| 1.6 | 1 | — | 不适用 | — | — | — | ✅ [4池](../public/v1/starrail.json) | — |
| 1.5 | 2 | — | 不适用 | — | — | — | ✅ [4池](../public/v1/starrail.json) | — |
| 1.5 | 1 | — | 不适用 | — | — | — | ✅ [2池](../public/v1/starrail.json) | — |
| 1.4 | 2 | — | 不适用 | — | — | — | ✅ [4池](../public/v1/starrail.json) | — |
| 1.4 | 1 | — | 不适用 | — | — | — | ✅ [2池](../public/v1/starrail.json) | — |
| 1.3 | 2 | — | 不适用 | — | — | — | ✅ [2池](../public/v1/starrail.json) | — |
| 1.3 | 1 | — | 不适用 | — | — | — | ✅ [2池](../public/v1/starrail.json) | — |
| 1.2 | 2 | — | 不适用 | — | — | — | ✅ [2池](../public/v1/starrail.json) | — |
| 1.2 | 1 | — | 不适用 | — | — | — | ✅ [2池](../public/v1/starrail.json) | — |
| 1.1 | 2 | — | 不适用 | — | — | — | ✅ [2池](../public/v1/starrail.json) | — |
| 1.1 | 1 | — | 不适用 | — | — | — | ✅ [2池](../public/v1/starrail.json) | — |
| 1.0 | 2 | — | 不适用 | — | — | — | ✅ [2池](../public/v1/starrail.json) | — |
| 1.0 | 1 | — | 不适用 | — | — | — | ✅ [2池](../public/v1/starrail.json) | — |

</details>

---

说明：原神有版本更新、卡池预告和卡池公告三个独立来源；星铁不使用卡池预告。
当前星铁没有单独持久化的版本更新公告结构化文件，因此此列不会臆写已解析。
星铁跃迁公告可能同时包含持续开放的上一期卡池；报告以已发布 V1 的精确池身份核对实际期数。
角色和武器公告不对称仅提示核查，不代表官方必须同时存在两类池；常驻、新手池不按版本列出。
