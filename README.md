# 声屿 · 音乐播放器

一个零依赖、单文件运行的网页音乐播放器，所有代码集中在 `music-player.html` 中，双击即可在浏览器打开使用。

## 功能特性

- **内置曲库**：8 首在线示例歌曲（来源 soundhelix.com，需联网），按专辑自动生成封面与配色
- **本地音乐**：支持点击上传或把音频文件拖进页面；文件保存在浏览器 IndexedDB（`shengyu.player.files`），单个文件上限 120MB，支持 mp3 / wav / ogg / opus / m4a / aac / flac / weba / webm / mp4 / mka
- **视图与筛选**：推荐歌单、我的收藏、最近播放、我的上传、自建歌单、流派筛选、关键字搜索（歌曲 / 歌手 / 专辑）
- **播放控制**：播放 / 暂停、上一首 / 下一首、进度与音量拖拽、静音、列表循环 / 单曲循环 / 随机播放
- **频谱可视化**：32 段频谱条；音频源带 CORS 时自动启用 Web Audio `AnalyserNode` 实时频谱，否则使用播放状态驱动的拟态频谱
- **深浅主题**：一键切换，首屏无闪烁
- **本地记忆**：上次播放歌曲与进度、音量、静音、播放模式、主题、收藏、最近播放、已知歌曲时长存入 `localStorage`（键 `shengyu.player.v1`）
- **响应式布局**：适配桌面与移动端

## 快速开始

直接双击打开 `music-player.html`（推荐 Chrome / Edge），或启动本地静态服务器：

```bash
python -m http.server 8000
# 浏览器访问 http://localhost:8000/music-player.html
```

## 快捷键

| 按键 | 功能 |
| --- | --- |
| `Space` | 播放 / 暂停（焦点不在输入框、按钮上时生效） |
| `←` / `→` | 快退 / 快进 5 秒 |
| `↑` / `↓` | 音量 +5% / -5% |
| `Esc` | 清空搜索框（焦点在搜索框时） |

## 项目结构

```
music/
├── music-player.html   # 全部样式、结构与逻辑（单文件应用）
├── .gitignore
└── README.md
```

`music-player.html` 内部分区（`<script>` 顶部有编号注释）：

1. 数据（内置歌曲、歌单、流派、播放模式）
2. 工具函数
3. 状态与 DOM 引用
4. 本地存储（`localStorage` 记忆状态）
5. 视图渲染
6. 播放内核
7. 音频事件
8. 进度条 / 音量拖拽
9. 频谱（`AnalyserNode` / 拟态频谱）
10. 异步补齐歌曲时长
11. 事件绑定
12. 启动

## 自定义提示

- **替换内置歌曲**：修改脚本中的 `SONGS` 数组（约第 631 行）。若音频源带 CORS 响应头，给对应歌曲加 `cors: true` 即可启用真实频谱。
- **修改主题色**：编辑 `<style>` 开头的 CSS 变量（`:root` 与 `:root[data-theme="light"]`）。
- **清空本地数据**：在浏览器开发者工具中清除该页面的 `localStorage` 与 IndexedDB（`shengyu.player.v1`、`shengyu.player.files`）。

## 版本管理

```bash
git add -A
git commit -m "feat: 描述本次改动"
git log --oneline      # 查看历史
```