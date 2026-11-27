[English](README.md) | [简体中文](README.zh-CN.md)

# AI 做视频技能包

二十五个纯文字技能,给 Claude Code 和 Codex 用,覆盖用 AI 做视频的完整流程:写剧本和审剧本、分镜和视频模型提示词、表演和后期、标题和封面、发布到多个平台、发完复盘,以及拆别人的爆款。它们是 Agent Skills 格式:每个文件夹里有一份带名字和描述的 `SKILL.md`,任务匹配时由你的 AI 自动读取。全部是能直接阅读的文字,没有要运行的脚本,也不会往外发任何数据。我们会配一个视频系列,每期讲一个技能。

注意:`SKILL.md` 本身是英文,方便 AI 读取;每个技能文件夹另有中文简介。

## 技能总表(按流程排序)

| 阶段 | 技能 | 作用 |
|---|---|---|
| 0. 规划整条制作 | [ai-drama-production](ai-drama-production/) | AI 剧集或短片从剧本到发布的整条流水线:步骤先后、花钱前的关卡、逐镜台账,以及成片的盲审。 |
| 0. 规划整条制作 | [faceless-tech-explainer](faceless-tech-explainer/) | 2 到 5 分钟无真人出镜的科技教程、工具实测和产品片的做法:选题、用真实素材和真录屏代替生成界面、锁定视觉风格、节奏、配音与字幕。 |
| 1. 写剧本 | [script-writing](script-writing/) | 连续剧、短剧、AI 电影的剧本方法:总纲加跨集账本、分集剧本、口语对白、约 8 分钟一集的节奏,以及写前写后自检清单。 |
| 2. 盲审剧本 | [script-blind-review](script-blind-review/) | 分层人工审稿流程:盲读者、专业角色、全新重读,以及任何改动都会作废的签封。 |
| 3. 分镜和视频提示词 | [shot-prompts](shot-prompts/) | 把一场戏拆成镜头,并为参考图驱动的 AI 视频模型写提示词:先给赌注的结构、分段模板、机位与参考图用法。 |
| 3. 分镜和视频提示词 | [veo-prompts](veo-prompts/) | 给 Google Veo 写提示词:结构、对白和声音写法、参考图、时长与续写、竖屏、安全过滤行为,以及提交前检查表。 |
| 3. 分镜和视频提示词 | [character-reference-sheets](character-reference-sheets/) | 给 AI 视频喂的参考图怎么出才前后一致:中性光人物卡、孤立道具图、固定灯光句的场景母版、反打、首尾帧对图,以及质检清单。 |
| 3. 分镜和视频提示词 | [blockout-previs](blockout-previs/) | 给多人、有走位、要接前后镜头的镜头做 Blender 灰模预演:先摆机位和走位,渲一条小参考片,并说清它管得住和管不住什么。 |
| 3. 分镜和视频提示词 | [fix-with-evidence](fix-with-evidence/) | AI 视频拍坏了怎么改:先记事实,再查别人怎么改,每处改动写出处,没出处的不照做。 |
| 4. 表演 | [acting-for-ai-video](acting-for-ai-video/) | 把表情、视线、眼泪、台词语气和肢体动作写进 AI 视频提示词,让人物像真人而不是面具。 |
| 5. 后期剪辑与英文版 | [post-production](post-production/) | 素材拍好或生成之后的步骤顺序:拼集、调色、人声与音效混音、烧录字幕、字卡、导出和发布物料,含 ffmpeg 级做法。 |
| 5. 后期剪辑与英文版 | [english-localization](english-localization/) | 把非英语视频做成英文版:翻译、英文配音、变声、字幕、多语言音轨、对口型、披露标签,先试免费方案。 |
| 6. 标题、封面、发布文案 | [video-packaging](video-packaging/) | 视频的标题、封面、头几秒怎么包装,以及发布后看哪些数。基于小样本观察,并标明官方、个人经验和未核实。 |
| 6. 标题、封面、发布文案 | [cover-specs](cover-specs/) | 各平台封面和缩略图的尺寸、比例、文件大小、安全区与平台怪癖,以及一条视频该出哪几张图。 |
| 6. 标题、封面、发布文案 | [series-release-copy](series-release-copy/) | 给连续剧、短剧、预告、分集写发布文案:抖音、YouTube、TikTok 的标题、简介、话题和置顶评论,依据有数的小样本。 |
| 7. 发布到各平台 | [multi-platform-release](multi-platform-release/) | 一条视频发到多个海外平台:主力平台、各自版本、长片怎么设计成可拆三四段又能拼回去、各平台长度线、水印坑、横竖版怎么定。 |
| 7. 发布到各平台 | [tiktok-account-setup](tiktok-account-setup/) | 开一个面向美国的 TikTok 号并设对关键开关:个人或商业号、AI 生成标签、商业内容披露、功能门槛、网页上传与定时、自动化规则。 |
| 7. 发布到各平台 | [youtube-small-channel](youtube-small-channel/) | 新频道或小频道几乎没有曝光时怎么办:YouTube 公开说过的分发规则、别的小频道的真实数字、怎么规划发什么。 |
| 7. 发布到各平台 | [posting-schedule](posting-schedule/) | 什么时间发、隔多久发:YouTube 和 TikTok 官方说了什么、为什么多数最佳时间图表不可靠,以及怎么用自己的数据验证排期。 |
| 7. 发布到各平台 | [promotion-link-rules](promotion-link-rules/) | 提自家产品或放链接之前:抖音公约明文禁了什么、YouTube 和 TikTok 链接能放哪、AI 内容披露,以及两头都没证据的灰区。 |
| 8. 发完复盘 | [video-performance-review](video-performance-review/) | 发布后复盘:各数在哪读、买来的和自己涨的怎么分、按什么顺序看数、评论怎么归类、怎么写可验证的假设。 |
| 8. 发完复盘 | [comment-demand-mining](comment-demand-mining/) | 把评论变成需求信号:分类记账、各平台自带的评论工具、平台对回评论怎么说,以及验证有人真肯付钱的梯子。 |
| 8. 发完复盘 | [audience-fit-and-paid-promotion](audience-fit-and-paid-promotion/) | 判断视频引来的人对不对、付费推广之前先看什么:每条记 6 个数、选题从哪来、买来的播放换不来什么、验证办法。 |
| 9. 拆别人的爆款 | [distill-video](distill-video/) | 把别人的视频拆成可复现的做法:先拆时机和结构,再拆配色、字体、字幕、特效、转场、节奏和声音,并找现成的开源实现。 |
| 9. 拆别人的爆款 | [watch-video](watch-video/) | 不开播放器理解一段视频:先字幕,再按时长抽帧加本地转写,必要时才云端兜底,输出形状固定。 |

技能之间交接时会按名字互相提到(例如 `video-packaging` 会指向 `cover-specs`),所以建议全部装上。

## 安装

Claude Code:

```
for d in ai-video-skills/*/; do [ -f "$d/SKILL.md" ] && cp -r "$d" ~/.claude/skills/; done
```

Codex:同样的命令,目的地换成 `~/.codex/skills/`。Windows 上把每个技能文件夹复制到用户目录下的 `.claude\skills` 或 `.codex\skills`。装完重开会话,然后用平常的话提需求,例如「帮我拆一下这条视频」「复盘我最近三条视频」。

## 使用须知

- 各平台的事实(尺寸、门槛、规则)核于 2026 年 11 月,并标明了可靠程度:官方、二手或我们自己的观察。平台会变,用某个数字之前请先重新核实。
- 小样本得出的数写明是小样本。没法核实的地方技能会直说,不会瞎猜。
- 每个技能文件夹有一份简短说明,留了效果示例和视频的位置。

## 在手机上使用这些技能:YAAH

YAAH 是一款 iPhone App,让你用语音或打字指挥自己 Mac 或 Windows 电脑上已经在跑的 Claude Code 和 Codex。AI 需要权限时,请求会出现在手机上,你点允许或拒绝即可。只要电脑开着、在线,人不在桌前也能一步步看它在做什么。

- App Store:https://apps.apple.com/us/app/yaah-ai-agents/id6780028804
- 官网:https://yaah.ai

<p>
<img src="assets/yaah-01-home.jpg" alt="YAAH 主界面" width="220">
<img src="assets/yaah-02-assistant-chat.jpg" alt="与助手对话" width="220">
<img src="assets/yaah-04-agent-task.jpg" alt="AI 正在执行任务" width="220">
</p>

## 许可证

MIT,见 [LICENSE](LICENSE)。可以修改并商用这些技能;名字不在授权范围内,见 [TRADEMARK.md](TRADEMARK.md)。
