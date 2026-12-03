# @waiyubaodian/explain-video

把大模型生成的讲解稿，变成浏览器里一堂**可以拖进度条、可以改稿**的课。

结构化的 **Div 分镜** 随音频时间轴播放，支持 **seek / 倍速 / 字幕跟随**；逐字稿每一句都可编辑，并实时反映到画面。核心零运行时依赖，框架无关；React 绑定为可选 peer 依赖。

> **许可：非商业使用（Non-Commercial）。** 个人学习、教学、非营利项目可自由使用、修改与分发；**任何商业用途须取得单独商业授权**。
> 详见 [LICENSE.md](./LICENSE.md)。著作权人自身及其关联产品不受非商业限制（见许可第 4.2 条）。

---

## 它解决什么问题

| 常见做法 | 代价 |
| --- | --- |
| 服务端渲染 mp4 | 需要 ffmpeg，改一句稿就要重新编码，seek 卡 |
| 前端播放预录视频 | 无法跳转到「第 3 题第 2 句」，无法高亮原文 |
| 直接朗读文本 + 滚动 | 没有分镜结构，没有题干/选项/语法/考点的画面组织 |

本 SDK 的取舍是：**音频是时钟，Div 是画面，协议是接口。**

- 音频：一镜一段 mp3，原生 `<audio>` 播放，`currentTime` 就是时间轴；
- 画面：题干、选项、原文句、语法结构、考点标签全部 DOM 渲染，可选中、可主题化、可高亮；
- 协议：一份 JSON（`ExplainVideo`）描述全部内容，纯函数推导时间轴，Node 里就能单测。

## 安装

```bash
npm install @waiyubaodian/explain-video
```

要求：`react` / `react-dom` >= 17（仅当使用 `/react` 入口时需要）。构建与类型检查需要 Node >= 18。

## 快速开始

```tsx
import { ExplainVideoPlayer } from '@waiyubaodian/explain-video/react';
import '@waiyubaodian/explain-video/styles.css';

<ExplainVideoPlayer
  video={video}                                  // ExplainVideo 协议对象
  context={{ body, translation, questions }}     // 可选：passage 镜精确高亮原句
  theme={{ accent: '#4f7cff' }}                  // 可选：CSS 变量换肤
  editable                                       // 逐字稿可编辑
  audioUrlResolver={(url) => toPlayableUrl(url)}  // 可选：鉴权音频转 blob URL
  onRequestPlay={() => stopOtherPlayers()}        // 可选：与宿主其他播放器互斥
  onTranscriptChange={(e) => save(e.video)}       // 编辑即回调，宿主持久化
  initialCaptionMode="both"                       // 可选：both | target | native，默认双语
  initialTrack="target"                           // 可选：target | native，默认目标语讲师
  onCaptionModeChange={(m) => savePref(m)}        // 可选：用户切字幕时回调，便于记忆偏好
  onTrackChange={(t) => savePref(t)}              // 可选：用户切讲师时回调
/>
```

### 双语字幕与双语讲师

`shot.audio.native` 存在时，播放器会自动出现两个切换控件：

- **字幕**（`CC 双语 / CC 原文 / CC 中文`）：`cue.narration` 是目标语句，`cue.text` 是中文句，双语模式两行同时显示。
- **讲师**（`原文讲 / 中文讲`）：切换 `shot.audio.url` 与 `shot.audio.native.url` 两条音轨。

两条轨时长不同，**时间轴不重排**：母语轨按「本镜两轨时长比例」映射回主轨时间轴，
所以切轨时画面、字幕、进度条位置都不变，只是语速略有缩放。缺失母语轨的个别分镜会自动回落主轨。

需要程序化控制时用 ref：

```ts
playerRef.current?.seek(35_000);   // 跳到 35 秒
playerRef.current?.seekShot(6);    // 跳到第 6 镜
playerRef.current?.setRate(1.5);
playerRef.current?.getCurrentMs();
```

只用协议与时间轴（不需要 UI，可在 Node / 其他框架中使用）：

```ts
import { computeTimeline, cueAt, shotIndexAt, validateVideo } from '@waiyubaodian/explain-video';

const { ranges, totalMs, cues } = computeTimeline(video.shots, video.language);
```

## 协议

```
ExplainVideo
├─ shots[]   分镜：cover / question / passage / grammar / eliminate / answer / point / takeaway
│            每镜含 narration（旁白）、caption（字幕）、audio{url,durationMs}、highlight、grammar、point
└─ cues[]    逐字稿：{ id, shotIndex, text, narration, startMs, endMs, edited? }
```

设计要点：

- **`totalMs` 是推导值**，等于各镜 `audio.durationMs` 之和，不手工维护。
- **题干与选项是快照**，分镜自带 `prompt` / `options`，渲染不依赖宿主查表。
- **`highlight` 是指令**（高亮第几项），不承担判定职责；答案对错由业务侧权威给出。
- **编辑只改文本**（`applyTranscriptEdit`），时间戳不动 —— 保证改稿时画面不跳。

## 核心 API

| 导出 | 作用 |
| --- | --- |
| `computeTimeline(shots, lang?, boundaries?)` | 推导分镜区间、整片时长、逐句 cue |
| `cueAt(cues, ms)` / `shotIndexAt(ranges, ms)` | 二分定位当前句 / 当前镜 |
| `applyTranscriptEdit(video, cueId, field, value)` | 生成编辑后的新 video（不可变，时间轴不变） |
| `validateVideo(video)` | 校验时长自洽、答案索引越界、cue 边界 |
| `normalizeShots(shots)` | 补齐 id、清洗 `durationMs` |
| `buildExportManifest(video)` | 输出帧与音频清单，交给宿主自行合成视频 |
| `formatTime(ms)` / `estimateDurationSec(shots)` | 展示与预估 |
| `claimPlayback` / `registerPlayer` | 同屏多播放器互斥（`/react` 入口） |

完整类型见 `dist/index.d.ts`。

## 主题

样式通过 CSS 变量注入，不写死颜色：

```css
.ev-root {
  --ev-accent: #4f7cff;
  --ev-ink: #1f2430;
  --ev-surface: #ffffff;
}
```

也可通过 `theme={{ accent, accentSoft, ink, inkSoft, surface, surfaceAlt, line, font, fontSerif }}` 传入。

## 边界：它刻意不做什么

| 不做 | 原因 |
| --- | --- |
| 不发网络请求 | 鉴权、重试、缓存属于宿主；音频 URL 由 `audioUrlResolver` 提供 |
| 不判断答案对错 | 渲染层不承担业务判定 |
| 不落盘任何状态 | 编辑通过 `onTranscriptChange` 交宿主持久化 |
| 不做视频编码 | 编码非播放的必要条件；`buildExportManifest` 只出清单 |

因此它可以在没有任何后端的情况下独立运行（仓库内 `demo/` 用 WebAudio 合成音轨，零资源即可验证 seek、字幕与编辑）。

## 目录

| 路径 | 说明 |
| --- | --- |
| `src/types.ts` | 协议类型（框架无关） |
| `src/timeline.ts` | 时间轴纯函数 |
| `src/react/ExplainVideoPlayer.tsx` | 播放器主组件 |
| `src/react/useTimeline.ts` | 音频时间轴驱动（rAF + 分段音频） |
| `src/react/TranscriptEditor.tsx` | 逐字稿逐句编辑 |
| `src/react/shots/` | 8 类 Div 分镜渲染器 |
| `src/react/Coordinator.ts` | 播放权互斥 |
| `src/styles.css` | 自包含样式 |
| `demo/` | 独立可运行 demo |
| `test/` | 时间轴与协议单测 |

> 仓库内另有 `RUNBOOK.md`（本地运行与排障）、`WALKTHROUGH.md`（架构与对接讲解稿）、`PUBLISH.md`（npm 发布引导），属开发文档，不随 npm 包发布。

## 许可

本项目采用**非商业使用许可（NCL-1.0）**：

- 允许：个人学习、研究、非营利教学、非营利开源项目使用与修改；
- 需授权：任何商业用途（收费产品、订阅服务、付费课程、客户交付、广告变现、企业内部生产系统等）；
- 商业授权联系：见 [LICENSE.md](./LICENSE.md) 第 4.1 条。

Copyright (c) 2026 waiyu. All rights reserved except as expressly granted.
