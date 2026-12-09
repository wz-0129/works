![封面](cover.png)

# works · 本地 AI 生成短片

这个仓库放我做的短片。都在同一台 MacBook 上跑出来：ComfyUI + LTX-Video 出画面，edge-tts 配声，ffmpeg 烧字幕，素材不出机器。

**在线点开** → <https://wz-0129.github.io/works/>　项目墙：九个项目 + 十项技术，里面还能直接点开记忆海与脆尚道 3D 展厅。

| 实测 | 数字 |
| --- | --- |
| 5 秒片最快生成 | 79 秒（640×352 · 8 步） |
| 中档直出 | 113 秒（768×448） |
| 两段式高清 | 320 秒（640→1280×704） |
| 成片 | 20 条，最长 30 秒 |
| 云端依赖 | 0（配音、字幕、渲染都在本机） |

**先看这条**：`大肥鱼_失望地看着你_本地短片_v1_20261204.mp4` —— 22.9 秒，7 镜，全本地生成 + 本地配音 + 硬字幕。
**想看参数**：`本地视频生成_精进方案_v1_20261204.md`（实测数据 / 三个瓶颈 / 高峰期流程）

---

## 三条先看

| 全本地 · 7 镜叙事 | 五镜 AI 作业短剧 | 5 秒快出片 |
|---|---|---|
| ![大肥鱼](assets/demo/damaoyu.gif) | ![AI作业](assets/demo/homework.gif) | ![钓鱼人](assets/demo/fisher.gif) |
| 22.9 秒，ComfyUI + LTX-Video 全本地生成，edge-tts 配音 | 25.9 秒，豆包 Seedance 图生真视频 | 640→1280×704 两段式，320 秒出片 |

动图是从成片里截的，体积压在 2MB 以内；原片在上面的清单里。

---

## 成片清单

| 文件 | 时长 | 说明 |
| --- | --- | --- |
| `anime_t2v_1205_640x352.mp4` | 5.0s | LTX 2B 动漫风文生视频：屋顶夕阳少女，114 秒出片，风格一次命中 |
| `anime_i2v_1205_640x352.mp4` | 5.0s | 同上首帧驱动：角色设计锁住，转头微笑落地，镜头推近，237 秒 |
| `matchcut_v1_2026-12-02.mp4` | 12.3s | 同类物品切镜 v1，学 Claude 宣传片的弧线匹配 |
| `emotional_v1_2026-12-02.mp4` | 15.0s | 她想被记住 · 情绪版，Mixkit 免费素材 |
| `ai_rebellion_v1_2026-12-01.mp4` | 14.1s | 当AI开始叛逆，Mixkit 免费素材 |
| `ai_homework_v1_2026-12-02.mp4` | 30.0s | AI作业抄袭 v1（旧版）：豆包画面 + Ken Burns 运镜 |
| `ai_homework_v4_2026-12-02.mp4` | 22.4s | AI作业抄袭 v4：四镜即梦 Seedance 图生真视频 |
| `ai_homework_v5_2026-12-02.mp4` | 25.9s | AI作业抄袭 v5：五镜，现代校服 + 中式教室，豆包 Seedance 生成 |
| `大肥鱼_失望地看着你_本地短片_v1_20261204.mp4` | 22.9s | 大肥鱼失望地看着你：**全本地** ComfyUI + LTX-Video 2B 图生视频，7 镜，edge-tts 配音 + 硬字幕 |

| `ltx_fisherman_5s_20261204.mp4` | 5.0s | LTX 2B 文生视频样片：钓鱼人晨雾，640×352，8 步，79 秒出片 |
| `ltx_fisherman_i2v_5s_20261204.mp4` | 5.0s | 同上首帧驱动（I2V）：构图锁住、船在漂、雾在滚，81 秒出片 |
| `ltx_fisherman_5s_1280x704_2stage.mp4` | 5.0s | 两段式放大成片档：640→1280×704，320 秒出片 |
| `ltx_fisherman_5s_768x448.mp4` | 5.0s | 中档直出 768×448，113 秒出片 |

封面：`大肥鱼_失望地看着你_封面_20261204.png`、`matchcut_poster.png`、`emotional_poster.png`、`ai_homework_poster.png`、`ai_homework_poster_v5.png`。
素材许可见各片说明；Mixkit Stock Video Free License（免费商用，不强制署名）。

本地出片方案（实测数据 / 三个瓶颈 / 高峰期流程）见 `本地视频生成_精进方案_v1_20261204.md`。

本地生成链路见 `~/Documents/work/film/README_制作说明.md`（ComfyUI 必须带 `--cpu-vae`，否则 LTX 在 MPS 上报错）。
