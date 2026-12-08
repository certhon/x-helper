# X Helper

Chrome extension for X: analytics for your own posts, who replied to you and what you haven't answered, labels on the timeline that show relationships and post momentum, AI reply drafts, scheduled posts, and follow management that runs at a slow, steady pace.

X Helper does not collect your X data. All of it stays on your own device. X 助手不收集你的 X 数据，所有 X 数据都只保存在你的本机。

**Install:** [Chrome Web Store](https://chromewebstore.google.com/detail/x-helper/opbonpagadpebiphagglonjdgpfbnbli) · **Website:** [x.muyear.com](https://x.muyear.com/) · **Download zip:** [latest release](https://github.com/certhon/x-helper/releases/latest) · **Privacy policy:** [PRIVACY.md](PRIVACY.md) · **Author:** [@certhon520 on X](https://x.com/certhon520)

安装：[Chrome 应用商店](https://chromewebstore.google.com/detail/x-helper/opbonpagadpebiphagglonjdgpfbnbli) · 官网：[x.muyear.com](https://x.muyear.com/) · 手动安装包：[最新版本](https://github.com/certhon/x-helper/releases/latest) · 作者：[X 上的 @certhon520](https://x.com/certhon520)

## Features

- **Timeline labels:** next to each author on x.com, see whether you follow each other (↔ ← → –), their follower count, the post's views per minute and views relative to followers. 🔥 marks posts reaching beyond the author's followers; ⚡ marks fast, recent posts with few replies.
- **Post analytics:** views, posts, engagement rate, replies received and follower change, compared with the previous period. Views by day, by format and by posting hour, and your posts ranked by how many times the median each got.
- **Who replied** and **To reply:** everyone who replied to you, grouped by person, and the replies you haven't answered yet.
- **AI reply drafts:** an **AI** button under every post writes a draft in your tone; you edit and send it yourself. A post assistant in the composer polishes, expands or threads your own posts. 100 free drafts a day, plus 200 more you can claim each day on [the website](https://x.muyear.com/claim/), redeem codes, or your own OpenAI-compatible API.
- **Auto reply:** writes and posts replies in a Home timeline you choose, at 20–30 second gaps. Choose whether to reply to posts with images or video and to long posts, and reply to each person at most once a day. Read the risk warning first; X bans this kind of automation.
- **Viral search, Benchmarks, Inspiration, My circle:** find popular posts (including a minimum view count that X Helper applies on the results page), study accounts like yours, save posts worth learning from, and share an image of the people you talk with most.
- **Scheduled posts and Post drafts on a timer**, plus a **pre-post check** next to the composer for outside links, too many hashtags or mentions, and your own sensitive words.
- **People notes and Follower quality:** private notes on anyone, shown on their posts; see how many of your followers look fake or inactive.
- **Follow management:** see who doesn't follow you back; auto unfollow with a whitelist; auto follow from another account's lists, your own followers, or your followers' followers, filtered by bio keywords, follower count and verification.
- **Account cleanup:** delete your old posts or replies, or remove likes, in bulk.
- **Clean timeline:** hide promoted posts and "Who to follow", fold spam replies.
- Slow pacing with daily limits; tasks pause by themselves when X rate-limits or asks for verification. A floating panel on x.com shows progress with Pause, Resume and Stop.
- **Does not collect your X data.** Your posts, replies, following list, account details, marks and history stay on your device and are never uploaded. The only thing sent out is an anonymous usage count (random install ID, event name, version, language) with no X data in it. See [PRIVACY.md](PRIVACY.md).

Aggressive bulk following, unfollowing or replying is against X's rules and can get an account limited. The defaults are slow; use them responsibly.

## User guide

### 1. Install and open

1. Install X Helper from the [Chrome Web Store](https://chromewebstore.google.com/detail/x-helper/opbonpagadpebiphagglonjdgpfbnbli). To install by hand instead, download the zip from the [latest release](https://github.com/certhon/x-helper/releases/latest), unzip it, open `chrome://extensions`, turn on **Developer mode**, click **Load unpacked**, and choose the unzipped folder.
2. Open [x.com](https://x.com) and log in. The extension reads your handle from the page.
3. On any x.com page, an X Helper ball sits at the top right. Click it to expand the panel, and click **–** to fold it back. The link at the bottom of the panel (or **Open X Helper to see your data** in the toolbar popup) opens X Helper's own page, with every feature in the left menu. If that page is already open, X Helper switches to it.

The buttons in the top right switch between dark and light theme and between English and 中文.

### 2. Sync your posts and replies

Analytics, Who replied and To reply need a sync first. The sync box sits at the top of these pages.

1. Choose a range: the last 1, 3 or 7 days, or **Custom** (up to 30 days).
2. Click **Start sync**. An x.com tab opens your profile, your replies and a search for replies to you, and scrolls slowly. Keep the tab open while it runs.
3. Click the X Helper ball on x.com to see progress, with **Pause** and **Resume**.
4. If X stops returning data (rate limit), the sync pauses and keeps what it read. Wait 10 to 15 minutes, then click **Resume**.

Each sync adds to what you already have (up to 120 days).

### 3. Analytics and research

- **Analytics:** pick **Last 7 / 30 / 90 days**. Cards compare with the period before it. See views by posting day, average views by format and by posting hour, and sort your posts by views, engagement, likes or replies. The badge (for example `2.4×`) is the post's views divided by the median. **Export CSV** saves the list.
- **Viral search:** set keywords, minimum likes (100 by default) and a date range, then **Search on X** opens X's advanced search. The same tool is on [the website](https://x.muyear.com/tools/search/).
  - X search has no view filter, so **Minimum views (filtered by X Helper)** works differently: on the results page X Helper folds away posts below that many views. Posts without a view count stay. A bar at the bottom shows how many were folded, with **Show all** to switch back. It only applies to the search you opened from X Helper; you'll see fewer results, so scroll further.
- **Benchmarks:** **Add** accounts like yours, then **Read benchmark accounts** to see their recent posts and what performed well.
- **My circle:** the people you interact with most, as an image you can share with **Post on X**.

### 4. Who replied and To reply

- **Who replied:** filter by day, hide replies to your comments under other people's posts, and filter by relationship. Click a count to see what each person wrote.
- **To reply:** replies you haven't answered, newest first. **Reply** opens it on x.com so you answer it yourself; **Ignore** hides it.

### 5. People notes and Follower quality

- On x.com, click **+ Note** next to someone's name to add tags and a private note. It shows on their posts from then on. **People notes** lists them all, plus people who reply to you often and don't have a note yet.
- **Follower quality:** after scanning your followers, see the share of likely fake accounts, accounts you follow back, verified accounts and follower languages.

### 6. Find who doesn't follow you back

1. Click the toolbar icon, then **Start scan**. The extension opens your following and followers lists on x.com and scrolls through them slowly.
2. Open X Helper and go to **Not following me** or **I don't follow**. Search, sort, copy links or export CSV. Add people to the **Whitelist** to keep them out of auto unfollow.

The scan also makes the relationship marks on timeline labels and auto follow more accurate.

### 7. Auto unfollow and auto follow

- **Auto unfollow:** choose who (people who don't follow you back, or everyone you follow) and narrow it by follower count, days since their last post or verified status. The list updates as you change filters; whitelisted people are never touched. Then **Start unfollowing**.
- **Auto follow:** under **Who to follow**, pick **Another account's followers or following**, **Follow back my followers**, or **Follow my followers’ followers** (it rotates through your followers, checks up to 50 people each, and remembers who it already checked). Narrow it with **Only follow people whose bio contains** (any word matches), a follower range, and **Only follow verified accounts** (uses X's Verified Followers list and checks the badge on each profile before following). Then **Start auto follow**.
- Follow and unfollow share one cooldown, 30 seconds between actions by default. Auto follow stops after two failed follows in a row.
- Click the X Helper ball on x.com to see progress, with **Pause**, **Resume** and **Stop**. Tasks pause by themselves if X rate-limits or asks for verification.
- **History** records every follow and unfollow with the reason. **Pacing** sets the gap, batch size, rest and daily limit.

### 8. AI reply drafts and the post assistant

1. Under any post on x.com, click **AI**. A draft appears in your chosen tone, length and language. **Try another** writes a new one, **Copy** copies it, and **Put in reply box** fills it in. You always press Reply yourself.
2. In the post composer, the **AI** button polishes, expands or rewrites your own draft, or splits it into a thread.
3. In **AI reply drafts**, set the tone, length, language and your own voice ("short, casual, no exclamation marks").
4. Under **Which AI to use**:
   - Each X account gets 100 free drafts a day.
   - Click **Claim on website** (or open [x.muyear.com/claim](https://x.muyear.com/claim/)) once a day for 200 more. They last until 00:00 UTC and don't carry over.
   - **Redeem code** adds drafts that don't expire.
   - Or fill in your own OpenAI-compatible API address, key and model and click **Save API**, with no limit.

With the built-in AI, the post text needed for a draft is sent to the AI service, together with your X username and an install ID to count your uses. With your own API, requests go straight from your browser to the address you entered.

### 9. Auto reply

**Auto reply** writes and posts replies automatically in your X Home timeline, 20–30 seconds apart, 50 per round, up to 40 rounds, with up to 2000 a day. Optionally enter a **Home tab name** (one of your Home tabs) and **Post keywords** (space separated, any one matches), and your reply requirements. Tick **I understand the risk and accept responsibility if my account is limited or suspended**, then **Start auto reply**. X explicitly bans this kind of automation, and every reply is posted publicly from your account.

Under **Which posts to reply to**:
- **Reply to posts with images or video:** untick to skip them. AI only reads the text.
- **Reply to long posts that need "Show more":** untick to skip them. The timeline shows only the start of a long post, so AI may misread it.
- **Reply to each person at most once a day:** skips anyone you've already auto-replied to today (by your computer's date).

Your choices are remembered, and changes apply to a running task from the next reply.

### 10. Inspiration and scheduled posts

- **Inspiration:** click **Save** under a post on x.com to keep it, with tags and notes. Ask AI to write your own version of it.
- **Scheduled posts:** write a post, pick a time and click **Schedule**. At that time X Helper opens X and posts it. Chrome needs to be running and X logged in.
- **Post drafts on a timer:** **Turn on** and set **Post one every** N minutes to post the drafts in your X drafts folder one by one.

### 11. Page tweaks

- **Timeline labels:** ↔ mutual, ← follows you, → you follow, – neither; a "?" means the other half is unknown until you scan. The number is the author's followers. `216/m` is average views per minute since posting, `2.3×` is views divided by the author's followers. 🔥 means reaching beyond the author's followers or growing fast; ⚡ means growing fast, under 3 hours old and under 30 replies. Hover for details; click a label to open its settings. Turn **Follow relationship**, **Author followers** and **Post momentum** on or off separately.
- **Clean timeline:** **Hide promoted posts**, **Hide "Who to follow"**, **Fold spam replies** (with your own keywords).
- **Pre-post check:** ✓ or ⚠ next to the composer for outside links, too many hashtags or mentions, and your own sensitive words. It only warns.

Labels and checks use data already on the page and are calculated on your computer.

### 12. Account cleanup

Choose **Delete posts**, **Delete replies** or **Remove likes**, set **Only items older than**, a like limit, keywords and **Skip the pinned post**, and how many to handle this time. Confirm and start. Deleted posts can't be recovered.

### 13. Your data

Everything X Helper reads or records stays in your browser (`chrome.storage.local`) and is never uploaded. Posts and replies are kept for up to 120 days. Removing the extension deletes all of it. See [PRIVACY.md](PRIVACY.md).

<details>
<summary>中文使用手册</summary>

### 1. 安装和打开

1. 从 [Chrome 应用商店](https://chromewebstore.google.com/detail/x-helper/opbonpagadpebiphagglonjdgpfbnbli)安装。想手动安装的话，从[最新版本](https://github.com/certhon/x-helper/releases/latest)下载 zip 解压，打开 `chrome://extensions`，开启「开发者模式」，点「加载已解压的扩展程序」，选择解压后的文件夹。
2. 打开 [x.com](https://x.com) 并登录，插件会从页面上认出你的账号。
3. 任何 x.com 页面的右上角都有一个 X 助手悬浮球，点它展开面板，点「–」收起。面板底部的链接（工具栏弹窗里是「打开 X 助手，查看数据」）会打开 X 助手的独立页面，左侧是全部功能。这个页面已经开着的话会直接切过去。

右上角的按钮可以切换深色 / 浅色主题和中文 / English。

### 2. 同步帖子和回复

「数据分析」「回复我的人」「待回复」都要先同步，同步栏在这几页的最上面。

1. 选同步范围：最近 1、3、7 天，或选「自定义」（最长 30 天）。
2. 点「开始同步」。插件会在一个 x.com 标签页里依次打开你的主页、回复页和「回复你的」搜索结果，慢慢往下滚。同步时别关这个标签页。
3. 点 x.com 上的 X 助手悬浮球看进度，可以暂停、继续。
4. 如果 X 暂时不返回数据（限流），同步会自动停下，已读到的数据会保留。过 10~15 分钟再点「继续」。

每次同步的数据会和之前的合在一起，最多保留 120 天。

### 3. 数据分析和找灵感

- 「数据分析」：顶部选「近 7 / 30 / 90 天」，卡片和前一段时间比较。可以看每天发帖的浏览量、不同形式和发帖时段的平均浏览，帖子可以按浏览、互动率、点赞、回复排序。右边的倍数（比如 `2.4×`）是浏览量除以中位数。「导出 CSV」保存列表。
- 「爆款搜索」：填关键词、最少点赞数（默认 100）和时间范围，点「去 X 搜索」打开 X 的高级搜索。[官网](https://x.muyear.com/tools/search/)也有网页版。
  - X 的搜索没有浏览量条件，所以「最少浏览（插件筛选）」的做法不同：在搜索结果页上，插件把浏览量不够的帖子收起来，读不到浏览数的保留。底部提示条显示收起了几条，点「显示全部」可以切回。只对从插件打开的那次搜索生效；结果会变少，要往下多滚一些。
- 「对标账号」：「添加」和你同类的账号，点「读取对标账号」看他们最近的帖子哪些表现好。
- 「我的互动圈」：和你互动最多的人，可以做成图片，点「一键发帖」分享。

### 4. 回复我的人和待回复

- 「回复我的人」：按天筛选，可以只看回复你主贴的，可以按关系筛选。点次数看每个人回复了什么。
- 「待回复」：别人回复了你、你还没回的，最新的在前。「去回复」在 x.com 上打开那条，由你自己回复；不想回的点「忽略」。

### 5. 互动备注和粉丝质量

- 在 x.com 上点名字旁边的「＋ 备注」，给这个人加标签和备注，以后看到 TA 的帖子都会显示。只存在本机，对方看不到。「互动备注」页列出全部备注，还会推荐常回复你、还没备注的人。
- 「粉丝质量」：扫描粉丝后，看僵尸粉、你回关了的、认证用户各占多少，以及粉丝的语言分布。

### 6. 找出没回关你的人

1. 点工具栏图标，再点「开始扫描」。插件会打开你在 x.com 上的关注列表和粉丝列表，慢慢往下滚。
2. 打开 X 助手，进「未回关我」或「我未回关」。可以搜索、排序、复制链接、导出 CSV。加进「白名单」的人，自动取关不会动。

扫描后，时间线标签里的关注关系和自动关注也会更准。

### 7. 自动取关和自动关注

- 「自动取关」：选择取关对象（没回关你的人，或你关注的所有人），可以按粉丝数、多少天没发帖、是否认证筛选。改条件时名单实时更新，白名单里的人不会动。然后点「开始取关」。
- 「自动关注」：在「关注谁」里选「某个账号的粉丝或关注」「回关我的粉丝（我未回关的人）」或「关注我粉丝的粉丝」（从你的粉丝里轮流找，每位最多看 50 人，记住查过的人不重复）。可以用「只关注简介里有这些词的人」（任意一个词匹配就算）、粉丝数区间、「只关注认证账号」筛选（从 X 的「认证关注者」列表找人，关注前再核对对方主页的认证标记）。然后点「开始自动关注」。
- 关注和取关共用冷却时间，默认每 30 秒操作一个。自动关注连续两次失败会停下。
- 点 x.com 上的 X 助手悬浮球看进度，可以暂停、继续、停止。X 提示限流或要求验证时，任务会自动暂停。
- 「操作记录」记下每次关注和取关的原因；「节奏设置」可以改间隔、每批数量、休息时间和每天上限。

### 8. AI 草稿回复和发帖助手

1. 在 x.com 任意帖子下面点「AI」，按你设的语气、长度、语言生成一条草稿。「换一条」重新生成，「复制」复制，「填进回复框」填进去。发送永远由你自己点。
2. 发帖框工具栏里的「AI」可以润色、扩写、改写你自己的帖子，或拆成串推。
3. 在「AI 草稿回复」里设置语气、长度、语言和「我的说话风格（可选）」。
4. 「用哪个 AI」里：
   - 每个 X 账号每天自带 100 次。
   - 每天点「去官网领取」（或打开 [x.muyear.com/claim](https://x.muyear.com/claim/)）还能再领 200 次。当天有效、不累计，北京时间每天早上 8 点刷新。
   - 「兑换码」加的次数不过期。
   - 也可以填自己的 OpenAI 兼容接口地址、API Key 和模型，点「保存接口」，不限次数。

使用内置 AI 时，生成草稿需要的帖子文字会发送到 AI 服务；为了计算次数，还会发送你的 X 用户名和安装 ID。使用自己的接口时，请求直接从你的浏览器发到你填的地址。

### 9. 全自动回复

「全自动回复」在 X 首页时间线里自动生成并发出回复，每条间隔 20～30 秒，每轮 50 条，最多 40 轮，每天最多 2000 条。可以填「首页标签名称（可选）」（你首页的某个标签）、「帖子关键词（可选）」（空格分开，任意一个匹配就回）和回复要求。勾选「我已了解风险，账号被限流或封号的后果由我自己承担」，再点「开始全自动回复」。X 明确禁止这类自动化，所有回复都会以你的账号公开发出。

「回复哪些帖子」里：
- 「回复带图片或视频的帖子」：不勾选就跳过。AI 只读得到文字。
- 「回复需要「显示更多」才能看全的长帖」：不勾选就跳过。时间线里只显示长帖的前一段，AI 可能理解偏。
- 「同一个人的帖子，一天只回一条」：今天已经自动回复过的人就跳过，按电脑上的日期算。

勾选会记住，任务进行中改了，从下一条回复开始生效。

### 10. 灵感库和定时发布

- 「灵感库」：在 x.com 帖子下面点「收藏」存进来，可以加标签和备注，也可以让 AI 仿写成你自己的版本。
- 「定时发布」：写好帖子、选好时间，点「定时发布」，到点插件会打开 X 发出去。届时 Chrome 要开着，X 要保持登录。
- 「定时发草稿」：点「开启」，设置「每隔」几分钟，插件会把 X 草稿箱里的草稿一条条发出去。

### 11. 页面增强

- 「时间线标签」：↔ 互相关注，← 对方关注了你，→ 你关注了对方，– 互不关注；带「?」表示另一半没法确认，扫描一次就能补全。数字是作者粉丝数。`216/分` 是发出以来平均每分钟浏览，`2.3×` 是浏览量除以作者粉丝数。🔥 传播超出粉丝量或涨得很快；⚡ 涨得快、发出不到 3 小时、回复不到 30 条，适合早点去回复。鼠标停在标签上看详细说明，点标签打开设置。「关注关系」「作者粉丝数」「帖子热度」可以分别关掉。
- 「时间线净化」：「隐藏推广帖」「隐藏推荐关注」「折叠刷屏回复」（可以加自己的关键词）。
- 「发帖前检查」：发帖框旁边显示 ✓ 或 ⚠，提醒外部链接、话题标签和 @ 过多、自己加的敏感词。只是提醒，不拦着你发。

标签和检查只用页面上已经有的数据，在你的电脑上计算。

### 12. 账号清理

选「删帖」「删回复」或「取消点赞」，设置「只处理多少天以前的」、点赞数上限、关键词、「跳过置顶帖」和这次最多处理多少条，确认后开始。删掉的帖子无法恢复。

### 13. 你的数据

X 助手读到和记录的所有内容都只保存在你的浏览器里（`chrome.storage.local`），不会上传。帖子和回复最多保留 120 天。删除插件会删掉全部数据。详见 [PRIVACY.md](PRIVACY.md)。

</details>

## Screenshots

![Analytics](screenshots/1-analytics-en.png)
![Who replied](screenshots/2-repliers-en.png)
![To reply](screenshots/3-inbox-en.png)
![Not following me](screenshots/4-results-en.png)
![Auto unfollow](screenshots/5-autounfollow-en.png)
![Progress panel](screenshots/6-float-en.png)
![Popup](screenshots/7-popup-en.png)
![I don't follow](screenshots/8-fans-en.png)
![AI reply draft](screenshots/9-aidraft-en.png)

<details>
<summary>中文界面截图</summary>

![数据分析](screenshots/1-analytics-zh.png)
![回复我的人](screenshots/2-repliers-zh.png)
![待回复](screenshots/3-inbox-zh.png)
![未回关我](screenshots/4-results-zh.png)
![自动取关](screenshots/5-autounfollow-zh.png)
![进度面板](screenshots/6-float-zh.png)
![弹窗](screenshots/7-popup-zh.png)
![我未回关](screenshots/8-fans-zh.png)
![AI 回复草稿](screenshots/9-aidraft-zh.png)

</details>

Screenshots use made-up demo accounts. 截图中的账号均为虚构的演示数据。

X Helper is an independent extension and is not affiliated with X Corp.
