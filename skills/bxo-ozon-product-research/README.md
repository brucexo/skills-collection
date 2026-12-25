# bxo-ozon-product-research

Ozon 俄区选品调研的人机协同 Skill。给定一款雨衣、鞋套或手套，按流程完成：

- 产品资料采集（ego-browser 打开天猫页 + 货源 ERP 页，一次性交人工确认）
- 命名机制预检（公开页面判断标题是否被系统锁死）
- 起手词与第一波搜索词（清历史、方向校验、P1/P2/P3 标源，AI 出稿后停下等人工确认）
- 每词 ≥60 卡采集 + 联系表看 S/A/B/C 分档（同款只认图片，人工拍板）
- 精准词验证（整段 + 每 16 卡分段命中率，跨词重复各词都算）
- 毛子 ERP 竞品池筛选（月销、广告占比、跟卖价、上架时间、退货率等；缺字段先判断插件异常）
- 价格锚（促销价/划线价双口径，n、离群剔除、中位数）
- 进场判断（三条尺 + 算式）
- 前期 / 长期定价与广告占比测算（含 10% 广告下利润、采购价上限、重量优化）

## 安装

用 Skills Manager（支持从 Git URL 安装）：

```bash
skills-manager-cli skills install https://github.com/brucexo/skills-collection/tree/main/skills/bxo-ozon-product-research
```

安装后启用：

```bash
skills-manager-cli skills deploy bxo-ozon-product-research
```

也可以手动把整个文件夹放进你的 agent 技能目录，例如 `~/.agents/skills/bxo-ozon-product-research`。

## 使用

对支持 Skill 的 Agent 说：

> 按 bxo-ozon-product-research 帮我做一轮 Ozon 选品调研。

Skill 会按阶段停下来等你确认：第一波搜索词、外观同款/同形态确认、拿不准的词复看、毛子 ERP 插件异常交还浏览器。插件字段空白但商品有评价时，会先判“插件异常”并交人工深度查询，不会直接记成“无数据”。

## 配套指南

`references/小白上手指南.html` 是给人工操作者看的分步指南；直接用浏览器打开即可，包含可复制给 AI 的开场话术。

## 注意

- 汇率用俄罗斯央行每日牌价。
- 采购价、克重等客观数据由 AI 采集后交使用者确认；是否进场、定价、广告上限由使用者拍板。
- 所有阈值（月销、上架时间、退货率、评价分层等）都是默认值，可按类目调整。