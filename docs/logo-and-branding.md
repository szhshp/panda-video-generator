# 品牌 Logo 与标题指南

[← README](../README.md) · [索引](./README.md)

自定义视频时，最常被问到的两件事：**logo 在哪**、**能不能删**。本文给出位置清单，以及一个更推荐的方案。

## 为什么建议保留（传播学视角）

视频开头的 logo 与标题不是装饰，它们同时完成三件事：

1. **首因效应（primacy effect）**：观众对前 3 秒的信息权重最高。logo 与标题一起构成第一印象，决定他继续看还是划走。
2. **来源可信度（source credibility）**：稳定的品牌标识会让人默认内容更专业、更可追溯；角落水印则提供二次归属确认。
3. **品牌记忆与重复曝光（mere-exposure）**：片头、正文角标、片尾三次出现同一标识，比只出现一次更容易形成记忆锚点。

标题负责「这条视频讲什么」，logo 负责「这条视频是谁做的」。两者缺一，画面的信息结构都会塌一半。

**结论：不建议直接删除，建议替换成你自己的 logo 与品牌名。**

## Logo / 品牌出现位置

> 行号基于当前版本（v1.5.1），后续改动可能偏移，以搜索关键词为准。

### 横版视频（`Video`）

| 位置 | 文件 | 行号 |
| --- | --- | --- |
| 片头封面小 logo + 项目名 | `src/remotion/compositions/Cover.tsx` | `87-119`（图片 `96-105`，品牌名 `107-118`） |
| 片尾大 logo 引用 | `src/remotion/compositions/Intro.tsx` | `114` |
| 片尾居中水印引用 | `src/remotion/compositions/Intro.tsx` | `137` |
| 正文左下角水印 | `src/remotion/compositions/WatermarkText.tsx` | `108-119`（图标 `10-25`，文字 `111` / `115`） |
| 正文水印挂载点 | `src/remotion/compositions/Content.tsx` | `405-406` |

### 竖版视频（`Video-Vertical`）

| 位置 | 文件 | 行号 |
| --- | --- | --- |
| 片头封面小 logo（与横版共用） | `src/remotion/compositions/Cover.tsx` | `87-119` |
| 片尾大 logo 引用 | `src/remotion/compositions/IntroVertical.tsx` | `132` |
| 竖版水印定义 | `src/remotion/compositions/IntroVertical.tsx` | `34-54` |
| 竖版水印挂载点 | `src/remotion/compositions/IntroVertical.tsx` | `156` |
| 正文水印挂载点 | `src/remotion/compositions/ContentVertical.tsx` | `386-387` |

### 共用组件与资源

| 位置 | 文件 | 行号 |
| --- | --- | --- |
| 大 logo 图片组件 | `src/remotion/compositions/Logo.tsx` | `24-30`（`staticFile` 在 `26`） |
| 水印尺寸 / 位置配置 | `src/remotion/compositions/WatermarkText.tsx` | `47-75` |
| logo 图片资产 | `public/logo/logo.png` | —（`promo/logo.png` 为同文件副本） |
| 默认品牌名「熊猫智研社」 | `types/constants.ts` | `9` |

## 推荐做法：换成自己的品牌

### 方案 A：只换图片（最省事）

保持文件名和路径不变，直接覆盖 `public/logo/logo.png`。所有引用点会自动生效。

- 建议使用正方形 PNG，透明背景，短边 ≥ 512px。
- `promo/logo.png` 是副本，需要的话一起替换。

### 方案 B：图片 + 品牌名一起换

1. 替换 `public/logo/logo.png`。
2. 修改品牌文案：
   - `src/remotion/compositions/WatermarkText.tsx:111`（英文名）
   - `src/remotion/compositions/WatermarkText.tsx:115`（中文名）
   - `src/remotion/compositions/IntroVertical.tsx:50-51`（竖版水印）
   - `types/constants.ts:9`（默认标题旁的品牌名）
3. 如需调整大小或位置：
   - `src/remotion/compositions/WatermarkText.tsx:47-75`
   - `src/remotion/compositions/Cover.tsx:63`（封面 logo 尺寸）

### 如果确实要隐藏

删除 JSX 节点，不要删除组件文件，否则 import 会报错：

- `Cover.tsx` 里的 logo `<Img>` 块
- `WatermarkText.tsx` 的整行水印
- `IntroVertical.tsx` 的 `WatermarkTextVertical`
- `Logo.tsx` 的 `<Img>`，以及 `Intro.tsx:114`、`IntroVertical.tsx:132` 的引用

## 验证

```bash
# 片头 / 片尾 logo 序列
pnpm render:composition -- Intro

# 完整横版成片
pnpm render:video

# 竖版请改跑 Video-Vertical
pnpm render:composition -- Video-Vertical
```
