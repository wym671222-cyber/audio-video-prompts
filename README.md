[![声音与影像 · Audio and Video Prompt Library](ross-guide/cover.svg)](https://wym671222-cyber.github.io/audio-video-prompts/)

# 声音与影像 · Audio and Video Prompt Library

**[在线体验 ↗](https://wym671222-cyber.github.io/audio-video-prompts/)**　·　[使用示例](#使用示例)　·　[Agent 指南](AGENTS.md)　·　[全部探索](https://wym671222-cyber.github.io/ross-explorations/)

同样是让主体变大，怎样让人看出镜头正在靠近？创作者可以先看运镜示例，再对照首帧构图和动作提示。做声音设计时，也可以按音效或影视配乐查找提示词，试听带样例的条目。

[![声音与影像界面全览](ross-guide/overview.png)](https://wym671222-cyber.github.io/audio-video-prompts/)

同一排展示固定机位、缓慢推镜和快速推镜。先看画面，再读每条下方的动作描述，比较三种拍法的差异。

## 适合做什么

| 如果你想 | 可以这样用 |
| --- | --- |
| 把镜头语言写进提示词 | 按基础运镜、景别或开场与转场筛选，比较镜头从哪里开始、怎样移动、在哪里结束。 |
| 为商品设计展示镜头 | 从产品展示示例中提取主体、机位和运动方向，再替换为自己的物件。 |
| 给画面寻找声音设计思路 | 从音效设计和影视配乐条目中阅读声音描述，有样例时可在详情页试听。 |

## 使用示例

1. 搜索「缓慢推镜」，打开「02 · 缓慢推镜」。
2. 播放五秒钟的预览，观察近处的门框如何移出画面、远处的铜钟如何逐渐变大。
3. 复制提示词，先读「首帧生图」中的主体和空间关系，再读「图生视频」中的焦距、机位和结束构图。
4. 把示例主体换成自己的拍摄对象，保留前景参照物，再用所选创作工具试做并对照预览。

![声音与影像操作示例](ross-guide/detail.png)

播放到约一秒时，长廊提供了观察视差的参照。预览下方把首帧构图和连续运动分开描述，便于单独修改。

## 使用范围

预览用于解释创作效果，部分动画由本站制作。并非所有条目都有媒体样例，实际生成效果受所选工具和输入素材影响。使用素材前请核对各条目的来源与许可。

## 本地预览

下载本仓库并在仓库根目录执行以下命令，用浏览器打开 [本地预览](http://127.0.0.1:8080/audio-video-prompts/)。

```sh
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

可检索的任务包括 「图生视频 运镜提示词 首帧与分镜」、「音效设计 影视配乐 AI 提示词」。

image to video prompts with camera movement previews · storyboard and sound design prompt examples

[结构化项目说明](project.json)　·　[Agent 操作与验收](AGENTS.md)

## 来源与许可

AI战略小咨询（Ross Wang）改编与整理。缓慢推镜示例参考萝卜哥（@zhouluobo）的分镜运镜资料，原帖与改编说明见对应条目。
