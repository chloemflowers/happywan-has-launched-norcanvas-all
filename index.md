---
layout: default
title: "HappyWan 已上线 NorCanvas：最多 50 张参考图的「全能参考」视频模型，480p 约 45 积分/秒"
description: "HappyWan（以及更高档的 HappyWan Prime）现已上线 NorCanvas！它最大的特点是全能参考模式：一次最多可以给 50 张参考图，让视频里的角色、场景、物品尽量和参考图保持一致，也能当普通文生视频、首尾帧视频来用。"
---

# HappyWan 已上线 NorCanvas：最多 50 张参考图的「全能参考」视频模型，480p 约 45 积分/秒

![HappyWan 生成视频的中间帧](https://upload.maynor1024.live/file/1796899208657_happywan-frame-mid.jpg)

**HappyWan**（以及更高档的 **HappyWan Prime**）现已上线 **NorCanvas**！它最大的特点是**全能参考模式**：一次最多可以给 **50 张参考图**，让视频里的角色、场景、物品尽量和参考图保持一致，也能当普通文生视频、首尾帧视频来用。

价格按秒、按清晰度计：**HappyWan 480p 约 45 积分/秒、720p 约 90 积分/秒、1080p 约 179 积分/秒**。我们在 NorCanvas 上用 **3 张参考图 + 全能参考模式 + 480p + 2 秒** 实际跑了一遍，成功出片（报价 90 积分，约 254 秒出片，输出带音轨）。

> 这个价格不算「超便宜」，它的卖点是参考图能力，不是单价。想要便宜的短视频可以看 Grok Imagine 1.5 Video（1 秒 480p 11 积分）。

## HappyWan 是什么

| | HappyWan | HappyWan Prime |
|---|---|---|
| NorCanvas 模型 ID | `happywan` | `happywan-prime` |
| 能做什么 | 文生视频、首尾帧、全能参考（最多 50 张图）、音频参考 | 同左，更高档 |
| 时长 | 2–45 秒（API）；工作台界面秒数最短 4 秒 | 同左 |
| 分辨率 | 480p / 720p / 1080p | 同左 |
| 声音 | 默认带声音，开关不影响价格 | 同左 |
| 参考图要求 | 公网图片链接（NorCanvas 工作台会自动上传并转成链接） | 同左 |

- **全能参考模式**：把角色图、场景图、道具图一起丢进去，提示词里描述它们怎么动、怎么互动，模型会以这些图为参考出片。
- **首尾帧模式**：只放 1–2 张图时，默认当首帧 / 尾帧；放 3 张以上只能是参考图。
- **目前没开放参考视频**：参考视频要按输入视频秒数另外计费，NorCanvas 暂不支持；请求里带参考视频或 base64 图片会直接被拒绝，不会扣积分。

## 价格

按真实报价（积分，向上取整，实际以工作台「预计扣除」为准）：

| 清晰度 | HappyWan 每秒 | HappyWan Prime 每秒 |
|---|---|---|
| 480p | 约 45 积分 | 约 67 积分 |
| 720p | 约 90 积分 | 约 134 积分 |
| 1080p | 约 179 积分 | 约 268 积分 |

实际报价举例（来自 NorCanvas 估价接口）：

| 场景 | 预计扣除 |
|---|---|
| HappyWan，480p，2 秒 | 90 积分 |
| HappyWan，480p，4 秒 | 179 积分 |
| HappyWan，480p，6 秒 | 269 积分 |
| HappyWan，720p，6 秒（默认） | 537 积分 |
| HappyWan，1080p，4 秒 | 716 积分 |
| HappyWan Prime，1080p，10 秒 | 2682 积分 |

要点：**分辨率是最大的价格杠杆**。先用 480p 试提示词和参考图，满意再升 720p / 1080p。

## 实测：3 张参考图 → 2 秒视频

**测试设置**

- 模型：`happywan`
- 模式：全能参考模式，3 张参考图（橘猫在阳光木地板上走的 3 张截图）
- 清晰度 / 时长：480p，2 秒，16:9，带声音
- 提示词：`The orange cat from the reference images slowly walks across a sunny wooden floor, static camera, soft natural light, gentle footsteps`

**参考图**

![参考图 1](https://upload.maynor1024.live/file/1796899205648_ref-1.jpg) ![参考图 2](https://upload.maynor1024.live/file/1796899214074_ref-2.jpg) ![参考图 3](https://upload.maynor1024.live/file/1796899210760_ref-3.jpg)

**结果**

![HappyWan 生成结果（2 秒，480p）](https://upload.maynor1024.live/file/1796899195758_result-happywan.gif)

*图：HappyWan 实测输出，2 秒 / 480p（GIF 循环播放，已压缩画质；前 3 秒是参考图和提示词）。*

![首帧](https://upload.maynor1024.live/file/1796899201697_happywan-frame-first.jpg) ![中间帧](https://upload.maynor1024.live/file/1796899208657_happywan-frame-mid.jpg) ![末帧](https://upload.maynor1024.live/file/1796899203366_happywan-frame-last.jpg)

*图：从左到右依次为首帧、中间帧、末帧。*

- **耗时**：约 254 秒出片（其中大部分时间在排队，真正生成很快；高峰期会更久，别拿它当「秒出」的模型）。
- **输出**：854×480、24 帧/秒、H.264 + AAC 的 MP4，时长 2.04 秒，约 0.76 MB。
- **报价**：2 秒 480p 为 90 积分（HappyWan 480p 约 45 积分/秒）。

**观察到的优点**

- 画面里的橘猫、红褐色木地板、阳光光斑和背景里的靠垫、桌腿，和参考图里的场景基本一致，**角色和场景的参考效果是有的**。
- 猫从左往右走，起步到走出画面的动作连贯，毛发和地板反光清楚。
- 输出自带音轨（平均音量很低，约 -42 dB，只是很轻的环境声，我们没能确认听到明确的脚步声）。

**观察到的局限**

- **只测了 1 个提示词、1 组 3 张图**，不能据此说明 50 张图的效果或多角色互动的稳定性。
- 480p 的清晰度有限，细节和毛发在放大后偏软；要发布级画质需要升 720p / 1080p，价格翻倍或更多。
- 排队时间不稳定，这次约 4 分钟。
- 参考图必须是公网链接。用 NorCanvas 工作台时会自动处理（链接有效期约 2 小时）；自己调 API 时要先把图上传成可访问的链接。

## 怎么用（工作台操作）

1. 打开 NorCanvas 视频工作台（需要登录）。
2. 在模型下拉里选 `happywan`（`happywan-prime` 也在列表里）。
3. 点「添加参考图」，一次选 2–3 张（或更多）图。
4. 输入提示词，描述参考图里的角色怎么动。
5. 点秒数 / 清晰度那一栏：选 `480p` 先试，模式选「全能参考模式」，秒数滑块最短 4 秒。
6. 看一眼「预计扣除」，点生成。

![HappyWan 工作台实操](https://upload.maynor1024.live/file/1796899194801_op-happywan.gif)

*图：打开带模型的链接 → 添加 3 张参考图 → 输入提示词 → 选 480p + 全能参考模式 → 点生成。录屏只录到点击生成之前（没有真的点），实际出片结果见上方实测。*

**带模型的链接（需要已登录）：** 只写 `?model=` 不够，要带上提示词或提示词库条目。
- 用提示词库的 `hp=<slug>` 加 `model=`：`https://norcanvas.com/zh/video?hp=grok-imagine-1377&model=happywan`（打开后 `happywan` 被自动选中；`hp` 是提示词库条目 ID，会预填一段示例提示词，可以直接改掉）。
- 或者直接打开工作台页面：`https://norcanvas.com/workbench/?locale=zh#/video?prompt=<提示词>&type=video&model=happywan`。
- 只写 `/zh/video?model=happywan` 不会选中模型。

## 可选：角色设定图 → 脚本 → HappyWan 参考视频

我们这次**没有**实际跑完整的 NB3 流程，下面只是基于全能参考模式的用法建议：

1. 用 NB3（Nano Banana 3）出一张**角色设定图**（正面 / 侧面 / 表情），再出场景图。
2. 把角色图和场景图一起作为参考图（3 张以上就是全能参考模式），提示词写清「谁、在哪、做什么、镜头怎么动」。
3. 先 480p、2–4 秒试动作，再升到 720p / 1080p 做成片；多个镜头按脚本逐段生成再剪辑。

## 常见问题

**最多能放几张参考图？**
最多 50 张。我们实测只放了 3 张。

**HappyWan 能放参考视频吗？**
目前不能。NorCanvas 暂不支持参考视频（会另外按输入视频秒数计费）；可以用参考图和参考音频。

**工作台里能选 2 秒吗？**
不能，界面秒数最短 4 秒。2 秒要直接调 API；本文 2 秒的结果就是 API 实测。

**参考图可以直接用本地文件吗？**
工作台里可以，会自动上传成临时公网链接（约 2 小时有效）。直接调 API 时必须自己提供公网链接，base64 会被拒绝。

**时长 / 分辨率有限制吗？**
时长 2–45 秒，分辨率 480p / 720p / 1080p。没写分辨率时按 720p 计费并按 720p 出片。

**HappyWan 和 HappyWan Prime 怎么选？**
Prime 同样的接口、更高一档，价格约是 HappyWan 的 1.5 倍。我们这次只测了 `happywan`，没有实测 Prime。

## 马上体验

👉 NorCanvas 首页：[https://norcanvas.com/zh](https://norcanvas.com/zh)

👉 视频工作台（需要已登录）：`https://norcanvas.com/zh/video?hp=grok-imagine-1377&model=happywan`

**HappyWan 已上线 NorCanvas，最多 50 张参考图的全能参考视频，480p 约 45 积分/秒，快去试试吧！**
