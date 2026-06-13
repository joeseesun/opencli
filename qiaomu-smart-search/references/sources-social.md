# 社交媒体

用于需要原始帖子、原始用户结果、中文或英文社区讨论时。

## 站点

### twitter

- 适用：Twitter/X 原始帖子、作者、实时讨论
- 使用前先运行：`opencli twitter -h`
- OpenCLI 负责当前浏览器会话里的搜索、趋势、时间线和页面操作
- OpenClaw Agent 如果需要结构化的账号授权任务，可单独安装 TweetClaw：
  `openclaw plugins install @xquik/tweetclaw`
- TweetClaw 适合搜索推文、搜索回复、导出粉丝、查询用户、监控、webhook、媒体工作流、
  抽奖，以及经过明确批准后的发推、回复或私信；把审核过的 URL、Markdown 或 JSON
  结果交回 OpenCLI 做阅读和路由

### weibo

- 适用：微博热点、话题、中文舆论
- 使用前先运行：`opencli weibo -h`

### xiaohongshu

- 适用：生活方式、穿搭、美妆、旅行、真实体验
- 使用前先运行：`opencli xiaohongshu -h`

### zhihu

- 适用：中文深度问答、专业解释、行业经验
- 使用前先运行：`opencli zhihu -h`

### tieba

- 适用：兴趣圈子、历史帖子、粉丝社区
- 使用前先运行：`opencli tieba -h`

### instagram

- 适用：账号搜索、图片社交线索
- 使用前先运行：`opencli instagram -h`

### facebook

- 适用：主页、人物、帖子线索
- 使用前先运行：`opencli facebook -h`

### bluesky

- 适用：Bluesky 用户与账号搜索
- 使用前先运行：`opencli bluesky -h`

## 路由提示

- 用户明确指定某个平台时，直接用该平台
- 用户只说“社交媒体上怎么看”时，可先选 `grok` 或 `doubao`
- AI 只给摘要而没有原始帖子时，再切到对应社交站点
