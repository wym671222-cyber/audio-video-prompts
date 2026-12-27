# [![声音与影像 · Audio and Video Prompt Library · 挑选影音提示词](ross-guide/cover.svg)](https://aiross.wang/apps/prompt-wiki/?view=av)

**[挑选影音提示词 ↗](https://aiross.wang/apps/prompt-wiki/?view=av)** · [个人主页](https://aiross.wang/projects/prompt-wiki-av) · [GitHub 版](https://wym671222-cyber.github.io/audio-video-prompts/)

画面里的铜钟越来越大。是摄影机沿着长廊走近了，还是把一张照片放大了？看一遍五秒钟的预览，第二遍把目光移到两侧的门框上。答案就藏在那里。

[![声音与影像界面全览](ross-guide/overview.png)](https://aiross.wang/apps/prompt-wiki/?view=av)

从左往右看，温室里的机位不动，长廊里的镜头缓慢向前，录音机的红灯则被迅速推近。把三段预览和下方的第一帧描述对照着读。

## 把「慢慢靠近」写成一个能拍出来的镜头

1. 搜索「缓慢推镜」，打开「02 · 缓慢推镜」。 [直接打开示例 ↗](https://aiross.wang/apps/prompt-wiki/?view=av&entry=zhouluobo-shot-02)
2. 播放五秒钟的预览，观察近处的门框如何移出画面、远处的铜钟如何逐渐变大。
3. 复制提示词，先读「首帧生图」中的主体和空间关系，再读「图生视频」中的焦距、机位和结束构图。
4. 把示例主体换成自己的拍摄对象，保留前景参照物，再用所选创作工具试做并对照预览。

[![声音与影像 · 把「慢慢靠近」写成一个能拍出来的镜头](ross-guide/detail.png)](https://aiross.wang/apps/prompt-wiki/?view=av&entry=zhouluobo-shot-02)

约一秒时，最近的门框已经向两侧移开，远处的铜钟还只占画面的一小块。下面的提示词把初始构图和镜头运动分开写。

> 换个场景试试。把铜钟换成书桌上的咖啡杯，把门框换成一排书脊。先写杯子在画面里的位置，再写最近的书脊从哪一侧移出画面。

## 还能怎样用

| 想解决的问题 | 可以从这里开始 |
| --- | --- |
| 把镜头语言写进提示词 | 按基础运镜、景别或开场与转场筛选，比较镜头从哪里开始、怎样移动、在哪里结束。 |
| 为商品设计展示镜头 | 从产品展示示例中提取主体、机位和运动方向，再替换为自己的物件。 |
| 给画面寻找声音设计思路 | 从音效设计和影视配乐条目中阅读声音描述，有样例时可在详情页试听。 |

### 为什么有些条目能播放，有些只有文字？

附带视频或音频样例的条目可以直接播放。文字条目提供创作思路与提示词，实际生成需在相应的创作工具中完成。

## 使用范围

预览用于解释创作效果，部分动画由本站制作。并非所有条目都有媒体样例，实际生成效果受所选工具和输入素材影响。使用素材前请核对各条目的来源与许可。

## 本地预览

在 macOS 或 Linux 上准备 Git 和 Python 3，复制下面整段命令，即可预览仓库里的静态页面。启动后打开 [本地预览](http://127.0.0.1:8080/audio-video-prompts/)，按 `Ctrl+C` 停止。

```sh
git clone --depth 1 https://github.com/wym671222-cyber/audio-video-prompts.git
cd audio-video-prompts
site=$(mktemp -d)
ln -s "$PWD/." "$site/audio-video-prompts"
python3 -m http.server 8080 --bind 127.0.0.1 --directory "$site"
```

## 给 AI Agent 的检索入口

从 catalog.json 的 category、scenarios、tags 和 summary 筛选镜头或声音，按 id 读取对应 Markdown。仅当 preview 存在时才引用 preview.path 和 preview.type。检查 zhouluobo-shot-02 时，应同时找到「首帧生图」「图生视频」和本地预览文件，返回两段各自的用途并保留来源。

- [index.html](./index.html)　影音提示词浏览与搜索入口
- [catalog.json](./catalog.json)　按条目记录分类、场景、提示词和可选预览信息
- [assets/entries/zhouluobo-shot-02.md](./assets/entries/zhouluobo-shot-02.md)　缓慢推镜示例的首帧、运动和来源说明
- [media/zhouluobo-shot-02/demo.mp4](./media/zhouluobo-shot-02/demo.mp4)　长廊推镜的五秒预览

可检索的任务包括「图生视频 运镜提示词 首帧与分镜」、「音效设计 影视配乐 AI 提示词」。

image to video prompts with camera movement previews · storyboard and sound design prompt examples

[结构化项目说明](project.json)　·　[Agent 操作与验收](AGENTS.md)

## 来源与许可

AI战略小咨询（Ross Wang）改编与整理。缓慢推镜示例参考萝卜哥（@zhouluobo）的分镜运镜资料，原帖与改编说明见对应条目。

**[打开「声音与影像」↗](https://aiross.wang/apps/prompt-wiki/?view=av)**　·　[个人主页](https://aiross.wang/projects/prompt-wiki-av)　·　[全部探索](https://wym671222-cyber.github.io/ross-explorations/)
